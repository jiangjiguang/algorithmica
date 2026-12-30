---
title: 二分查找
weight: 1
published: true
---

<!-- mention interpolation search and radix trees? -->

尽管提升面向用户的应用程序的速度是性能工程的最终目标，但人们对某个数据库 5-10% 的性能改进并不会真的感到兴奋。是的，软件工程师的报酬正是为此而付，但这类优化往往过于复杂且依赖具体系统，难以直接推广到其他软件中。

相反，性能工程中最引人入胜的展示，是对教科书算法的多重优化：那些人人皆知、被认为简单到根本不会想到要去优化的算法。这类优化简单而有启发性，完全可以应用到其他地方。而且它们出人意料地并不像你想象的那么罕见。

<!-- Yet, with remarkable periodicity, these can be optimized to ridiculous levels of performance. -->

在本节中，我们聚焦于这样一个基础算法——*二分查找*——并实现它的两个变体；根据问题规模的不同，它们比 `std::lower_bound` 最多快 4 倍，而代码量不到 15 行。

第一个算法通过消除[分支](/hpc/pipelining/branching)达到这一效果，第二个还优化了内存布局，以获得更好的[缓存系统](/hpc/cpu-cache)性能。严格来说，这使它不能作为 `std::lower_bound` 的直接替代品，因为它需要先对数组元素进行置换才能开始回答查询——但我回想不起有多少场景是：你拿到一个有序数组，却承担不起线性时间的预处理。

<!--

- *Branchless binary search* that is up to 3x faster on *small* arrays and can act as a drop-in replacement to `std::lower_bound`.
- *Eytzinger binary search* that rearranges the elements of a sorted array in a cache-friendly way of is also 3x faster on small arrays and 2x faster on large arrays.

-->

一如既往的免责声明：CPU 是 [Zen 2](https://www.7-cpu.com/cpu/Zen2.html)，内存是 [DDR4-2666](/hpc/cpu-cache/)，我们默认使用的编译器是 Clang 10。你的机器上的性能可能不同，因此我强烈建议你[亲自去测试](https://godbolt.org/z/14rd5Pnve)。

<!--

It performs slightly worse on array sizes that fit lower layers of cache, but in low-bandwidth environments it can be up to 3x faster (or 7x faster than `std::lower_bound`). GCC sucked on all benchmarks, so we will mostly be using Clang (10.0). The CPU is a Zen 2, although the results should be transferrable to other platforms, including most Arm-based chips.

The CPU is a Zen 2, and as always, the results are a bit architecture dependant, although the results should be transferrable to other platforms, including most Arm-based chips.

This is a large article, which will turn into a multi-hour read. If you feel comfortable reading [intrinsic](/hpc/simd/intrinsics)-heavy code without any context whatsoever, you can skim through the first four implementation and jump straight to the last section.

Build up understanding gradually, but you can skip them.

-->

## 二分查找 {#binary-search}

<!--

For our benchmark, we create an array of random integers of size `n` and sort it. Then, each implementations can do some preprocessing:

```c++
void prepare(int *a, int n);
int lower_bound(int x);
```

Already sorted array `t` of size `n`.

We are going ot create an array named `a` into array named `t`.

-->

下面是在一个由 `n` 个整数组成的有序数组 `t` 中，查找第一个不小于 `x` 的元素的标准方法，你可以在任何计算机科学入门教材中找到它：

```c++
int lower_bound(int x) {
    int l = 0, r = n - 1;
    while (l < r) {
        int m = (l + r) / 2;
        if (t[m] >= x)
            r = m;
        else
            l = m + 1;
    }
    return t[l];
}
```

<!-- We maintain the indices of first and the last element that may be the answer, compare the element the middle to the key `x`, and then shrink the search interval by half depending how the comparison went. Beautiful in its simplicity. -->

找到搜索区间的中间元素，将其与 `x` 比较，把区间缩小一半。简洁得美。

`std::lower_bound` 采用了类似的方法，但它需要更通用，以支持具有非随机访问迭代器的容器，因此它使用第一个元素和搜索区间的大小，而不是区间的两端。为此，来自 [Clang](https://github.com/llvm-mirror/libcxx/blob/78d6a7767ed57b50122a161b91f59f19c9bd0d19/include/algorithm#L4169) 和 [GCC](https://github.com/gcc-mirror/gcc/blob/d9375e490072d1aae73a93949aa158fcd2a27018/libstdc%2B%2B-v3/include/bits/stl_algobase.h#L1023) 的实现都使用了这种元编程怪物：

```c++
template <class _Compare, class _ForwardIterator, class _Tp>
_LIBCPP_CONSTEXPR_AFTER_CXX17 _ForwardIterator
__lower_bound(_ForwardIterator __first, _ForwardIterator __last, const _Tp& __value_, _Compare __comp)
{
    typedef typename iterator_traits<_ForwardIterator>::difference_type difference_type;
    difference_type __len = _VSTD::distance(__first, __last);
    while (__len != 0)
    {
        difference_type __l2 = _VSTD::__half_positive(__len);
        _ForwardIterator __m = __first;
        _VSTD::advance(__m, __l2);
        if (__comp(*__m, __value_))
        {
            __first = ++__m;
            __len -= __l2 + 1;
        }
        else
            __len = __l2;
    }
    return __first;
}
```

如果编译器成功消除了这些抽象，它编译出的机器码大致相同，平均延迟也大致相同，并且如[所料](/hpc/cpu-cache/latency)，延迟随数组大小增长：

![](../img/search-std.svg)

由于大多数人不会手写二分查找，我们将使用 Clang 的 `std::lower_bound` 作为基准。

### 瓶颈 {#the-bottleneck}

在进入优化实现之前，先简要讨论一下二分查找为什么一开始就很慢。

如果用 [perf](/hpc/profiling/events) 运行 `std::lower_bound`，你会看到它大部分时间都花在一条[条件跳转](/hpc/architecture/loops)指令上：

```nasm
       │35:   mov    %rax,%rdx
  0.52 │      sar    %rdx
  0.33 │      lea    (%rsi,%rdx,4),%rcx
  4.30 │      cmp    (%rcx),%edi
 65.39 │    ↓ jle    b0
  0.07 │      sub    %rdx,%rax
  9.32 │      lea    0x4(%rcx),%rsi
  0.06 │      dec    %rax
  1.37 │      test   %rax,%rax
  1.11 │    ↑ jg     35
```

这个[流水线停顿](/hpc/)阻止了搜索继续推进，它主要由两个[因素](/hpc/pipelining/hazards)造成：

- 我们遭遇了*控制冒险*，因为我们有一个[分支](/hpc/pipelining/branching)无法预测（查询和键都是独立随机抽取的），处理器在每次分支预测失败时必须停顿 10-15 个周期，以冲刷流水线并重新填充它。
- 我们遭遇了*数据冒险*，因为必须等待前一次比较完成，而前一次比较又要等待它的某个操作数从内存中取回——这[可能需要](/hpc/cpu-cache/latency) 0 到 300 个周期不等，取决于它位于何处。

现在，让我们尝试逐个消除这些障碍。

## 消除分支 {#removing-branches}

我们可以通过[谓词化执行（predication）](/hpc/pipelining/branchless)来替代分支。为了让任务更容易，我们可以采用 STL 的做法，用第一个元素和搜索区间的大小（而不是区间的首尾元素）重写循环：

```c++
int lower_bound(int x) {
    int *base = t, len = n;
    while (len > 1) {
        int half = len / 2;
        if (base[half - 1] < x) {
            base += half;
            len = len - half;
        } else {
            len = half;
        }
    }
    return *base;
}
```

注意，在每次迭代中，`len` 实际上只是被减半，然后根据比较结果向下取整或向上取整。这种条件更新看起来是不必要的；为了避免它，我们可以简单地规定它总是向上取整：

```c++
int lower_bound(int x) {
    int *base = t, len = n;
    while (len > 1) {
        int half = len / 2;
        if (base[half - 1] < x)
            base += half;
        len -= half; // = ceil(len / 2)
    }
    return *base;
}
```

这样，我们只需要用一次[条件传送](/hpc/pipelining/branchless/)来更新搜索区间的第一个元素，并在每次迭代时将其大小减半：

```c++
int lower_bound(int x) {
    int *base = t, len = n;
    while (len > 1) {
        int half = len / 2;
        base += (base[half - 1] < x) * half; // will be replaced with a "cmov"
        len -= half;
    }
    return *base;
}
```

<!-- pre-compute base pointer for next iteration? -->

注意，这个循环并不总是等价于标准的二分查找。因为它总是将搜索区间的大小*向上*取整，它会访问略有不同的元素，并且可能比需要的多做一次比较。除了简化每次迭代的计算之外，它还在数组大小固定时使迭代次数保持恒定，从而完全消除了分支预测失败。

正如谓词化执行的典型情况，这个技巧对编译器优化非常脆弱——取决于编译器以及函数的调用方式，它可能仍然留下一个分支或生成次优代码。在 Clang 10 上它工作正常，在小数组上带来 2.5-3 倍的提升：

<!-- todo: update numbers -->

![](../img/search-branchless.svg)

一个有趣的细节是，它在大数组上表现更差。这看起来很奇怪：总延迟由内存延迟主导，而它执行的内存访问与标准二分查找大致相同，因此应该大致相同甚至略好。

你真正需要问的问题不是为什么无分支实现更差，而是为什么有分支版本更好。这是因为当存在分支时，CPU 可以对其中一个分支进行[推测执行](/hpc/pipelining/branching/)，并在甚至确认左键或右键是否正确之前就开始取数据——这实际上起到了隐式[预取](/hpc/cpu-cache/prefetching)的作用。

对于无分支实现，这种情况不会发生，因为 `cmov` 被当作其他任何指令一样对待，分支预测器不会试图窥探它的操作数来预测未来。为了弥补这一点，我们可以在软件中显式地请求左右子节点的键来预取数据：

```c++
int lower_bound(int x) {
    int *base = t, len = n;
    while (len > 1) {
        int half = len / 2;
        len -= half;
        __builtin_prefetch(&base[len / 2 - 1]);
        __builtin_prefetch(&base[half + len / 2 - 1]);
        base += (base[half - 1] < x) * half;
    }
    return *base;
}
```

<!-- todo: rerun this too -->

有了预取之后，大数组上的性能变得大致相同：

![](../img/search-branchless-prefetch.svg)

图中曲线仍然增长得更快，因为有分支版本还会预取“孙子”、“曾孙”等等——尽管每一次新的推测性读取的有用性会随着预测正确的可能性降低而呈指数级递减。

在无分支版本中，我们也可以向前预取超过一层，但需要的取数次数也会呈指数级增长。因此，我们将尝试另一种方法来优化内存操作。

## 优化布局 {#optimizing-the-layout}

二分查找期间执行的内存请求形成了一种非常特定的访问模式：

![](../img/binary-search.png)

每次请求的元素被缓存的概率有多大？它们的[数据局部性](/hpc/external-memory/locality/)有多好？

- *空间局部性*对于最后 3 到 4 次请求似乎还可以，这些请求很可能位于同一条[缓存行](/hpc/cpu-cache/cache-lines)上——但之前的所有请求都需要巨大的内存跳跃。
- *时间局部性*对于前十几次左右的请求似乎还可以——这么长的比较序列并没有那么多，所以我们会反复与相同的中间元素进行比较，它们很可能已被缓存。

为了说明第二种缓存共享有多重要，让我们尝试在每次迭代时，从搜索区间的元素中随机挑选要比较的元素，而不是取中间元素：

```c++
int lower_bound(int x) {
    int l = 0, r = n - 1;
    while (l < r) {
        int m = l + rand() % (r - l);
        if (t[m] >= x)
            r = m;
        else
            l = m + 1;
    }
    return t[l];
}
```

[理论上](#appendix-random-binary-search)，这种随机化二分查找预计会比普通的二分查找多做 30-40% 的比较，但在真实的计算机上，大数组的运行时间会增加到约 6 倍：

![](../img/search-random.svg)

这不仅仅是 `rand()` 调用慢造成的。你可以清楚地看到 L2-L3 边界上的那个点，在那里内存延迟超过了随机数生成和[取模](/hpc/arithmetic/division)的开销。性能下降是因为所有取回的元素都不太可能被缓存，而不仅仅是其中的某一小部分后缀。

另一个潜在的负面影响是[缓存相联度](/hpc/cpu-cache/associativity)。如果数组大小是某个大 2 的幂的倍数，那么这些“热”元素的索引也会被某些大的 2 的幂整除，从而映射到同一条缓存行，互相把对方挤出去。例如，在大小为 $2^{20}$ 的数组上进行二分查找，每次查询约需 360ns，而在大小为 $(2^{20} + 123)$ 的数组上查找约需 300ns——相差 20%。有[办法](https://en.wikipedia.org/wiki/Fibonacci_search_technique)可以解决这个问题，但为了不被更紧迫的事情分心，我们干脆忽略它：我们使用的所有数组大小都采用 $\lfloor 1.17^k \rfloor$ 的形式（$k$ 为整数），因此不太可能出现任何缓存副作用。

我们内存布局的真正问题在于，它把热元素和冷元素分在同一组，从而没有最有效地利用时间局部性。例如，我们很可能把元素 $\lfloor n/2 \rfloor$（每次查询时最先请求的元素）与 $\lfloor n/2 \rfloor + 1$（我们几乎从不请求）存储在同一个缓存行中。

<!--  (sometimes literally never — if it is the first element in a search range of three, and it is indeed the lower bound, we just compare against the middle and deduce it has to be the first element without ever even fetching it) — this is not true -->

下面是可视化 31 元素数组预期比较频率的热力图：

![](../img/binary-heat.png)

因此，理想情况下，我们希望有一种内存布局，把热元素与热元素分组，冷元素与冷元素分组。我们可以通过对数组重新编号、以更缓存友好的方式置换它们来实现这一点。我们将要使用的编号方式实际上已有半个千年的历史，而且你很可能已经知道它。

### Eytzinger 布局 {#eytzinger-layout}

**Michaël Eytzinger** 是 16 世纪的一位奥地利贵族，以谱系学方面的工作闻名，尤其是他发明的一种用于给祖先编号的系统，称为 *ahnentafel*（德语“祖先表”）。

在那个时代，血统非常重要，但把那些数据写下来很昂贵。*Ahnentafel* 能够紧凑地展示一个人的谱系，而无需通过绘制图表浪费额外空间。

它按照一个固定的上升序列列出一个人直系祖先。首先，本人被列为 1 号；然后递归地，对于编号为 $k$ 的每个人，其父亲被列为 $2k$，母亲被列为 $(2k+1)$。

下面是以 [保罗一世](https://en.wikipedia.org/wiki/Paul_I_of_Russia)（[彼得大帝](https://en.wikipedia.org/wiki/Peter_the_Great)的曾孙）为例：

1. 保罗一世
2. 彼得三世（保罗一世的父亲）
3. [叶卡捷琳娜二世](https://en.wikipedia.org/wiki/Catherine_the_Great)（保罗一世的母亲）
4. 查尔斯·腓特烈（彼得三世的父亲，保罗一世的祖父）
5. 安娜·彼得罗夫娜（彼得三世的母亲，保罗一世的祖母）
6. 克里斯蒂安·奥古斯特（叶卡捷琳娜二世的父亲，保罗一世的外祖父）
7. 约翰娜·伊丽莎白（叶卡捷琳娜二世的母亲，保罗一世的外祖母）

除了紧凑之外，它还有一些不错的性质，比如所有偶数编号的人都是男性，所有奇数编号（可能除了 1）的人都是女性。你甚至只需知道后代的性别，就能找到某个特定祖先的编号。例如，彼得大帝的血统是 保罗一世 → 彼得三世 → 安娜·彼得罗夫娜 → 彼得大帝，所以他的编号应该是 $((1 \times 2) \times 2 + 1) \times 2 = 10$。

**在计算机科学中**，这种枚举方式被广泛用于堆、线段树和其他二叉树结构的隐式（无指针）实现——其中存储的不是名字，而是底层数组的元素。

下面是这种布局应用于二分查找时的样子：

![注意这棵树略微不平衡（因为最后一层是连续的）](../img/eytzinger.png)

在这种布局中搜索时，我们只需要从数组的第一个元素开始，然后在每次迭代时根据比较结果跳到 $2 k$ 或 $(2k + 1)$：

![](../img/eytzinger-search.png)

你可以立刻看出它的时间局部性有多好（而且实际上，在理论上是*最优的*），因为越靠近根的元素越靠近数组开头，因此更可能从缓存中取出。

![](../img/eytzinger-heat.png)

另一种看待它的方式是：我们把每个偶数索引的元素写到新数组的末尾，然后把剩余元素中每个偶数索引的元素紧贴着它们之前写入，依此类推，直到把根放在第一个元素的位置。

### 构建 {#construction}

要构建 Eytzinger 数组，我们可以做 $O(\log n)$ 次这种奇偶[过滤](/hpc/simd/shuffling/#permutations-and-lookup-tables)——这或许是最快的方法——但为了简洁，我们改为通过遍历原始搜索树来构建它：

```c++
int a[n], t[n + 1]; // the original sorted array and the eytzinger array we build
//              ^ we need one element more because of one-based indexing

void eytzinger(int k = 1) {
    static int i = 0; // <- careful running it on multiple arrays
    if (k <= n) {
        eytzinger(2 * k);
        t[k] = a[i++];
        eytzinger(2 * k + 1);
    }
}
```

这个函数接收当前节点编号 `k`，递归地写出搜索区间中点左侧的所有元素，写出我们要比较的当前元素，然后递归写出右侧的所有元素。它看起来有点复杂，但要让自己相信它确实有效，你只需要三点观察：

- 它恰好写入 `n` 个元素，因为我们会对从 `1` 到 `n` 的每个 `k` 各进入一次 `if` 的函数体。
- 它按顺序写出原始数组中的元素，因为每次都会递增 `i` 指针。
- 当我们写出节点 `k` 处的元素时，它左侧的所有元素（恰好 `i` 个）都已经写好了。

尽管是递归的，它实际上相当快，因为所有内存读取都是顺序的，而内存写入一次只发生在 $O(\log n)$ 个不同的内存块中。不过这种置换的维护在逻辑上和计算上都更难：向有序数组添加一个元素只需把它的一个后缀元素向右移动一位，而 Eytzinger 数组几乎需要从头重建。

注意，这种遍历以及由此产生的置换并不完全等同于普通二分查找的“树”：例如，左子树可能比右子树大——最多大两倍——但这影响不大，因为两种方法得到的树深度都是 $\lceil \log_2 n \rceil$。

还要注意，Eytzinger 数组是从 1 开始索引的——这对之后的性能很重要。你可以把第零个元素设为当下界不存在时希望返回的值（类似于 `std::lower_bound` 的 `a.end()`）。

### 搜索实现 {#search-implementation}

现在我们可以只用索引来遍历这个数组：从 $k=1$ 开始，如果需要向左走就执行 $k := 2k$，需要向右走就执行 $k := 2k + 1$。我们甚至不再需要存储和重新计算搜索边界。这种简洁性还让我们避免了分支：

```c++
int k = 1;
while (k <= n)
    k = 2 * k + (t[k] < x);
```

唯一的问题出现在我们需要恢复结果元素的索引时，因为 $k$ 并不直接指向它。考虑这个例子（其对应的树列在上面）：

<!--
    array:  0 1 2 3 4 5 6 7 8 9                           
eytzinger:  6 3 7 1 5 8 9 0 2 4                           
1st range:  -------------------  k := 1                    
2nd range:  -------------        k := 2*k     = 2   (6 ≥ 3)
3rd range:  -------              k := 2*k     = 4   (3 ≥ 3)
4th range:      ---              k := 2*k + 1 = 9   (1 < 3)
5th range:        -              k := 2*k + 1 = 19  (2 < 3)
-->

<pre class='center-pre'>
    array:  0 1 2 3 4 5 6 7 8 9                            
eytzinger:  <u>6</u> <u>3</u> 7 <u>1</u> 5 8 9 0 <u>2</u> 4                            
1st range:  ------------?------  k := 2*k     = 2   (6 ≥ 3)
2nd range:  ------?------        k := 2*k     = 4   (3 ≥ 3)
3rd range:  --?----              k := 2*k + 1 = 9   (1 < 3)
4th range:      ?--              k := 2*k + 1 = 19  (2 < 3)
5th range:        !                                        
</pre>

<!-- do we need the last comparison? -->

这里我们在数组 $[0, …, 9]$ 中查询 $x=3$ 的下界。我们将它与 $6$、$3$、$1$、$2$ 比较，向左-向左-向右-向右走，最终得到 $k = 19$，这甚至不是有效的数组索引。

诀窍在于注意到，除非答案是数组的最后一个元素，否则我们会在某个时刻将 $x$ 与它比较，在得知它不小于 $x$ 之后，我们恰好向左走一次，然后一直向右走直到叶子（因为我们只会将 $x$ 与更小的元素比较）。因此，要恢复答案，我们只需要“抵消”若干次右转，然后再多抵消一次。

这可以用一种优雅的方式做到：观察到右转在 $k$ 的二进制表示中记录为 1 位，因此我们只需要找出其二进制表示中末尾连续 1 的个数，并将 $k$ 右移恰好这么多位再加一。为此，我们可以对数值取反（`~k`），然后调用“查找第一个置位”指令：

```c++
int lower_bound(int x) {
    int k = 1;
    while (k <= n)
        k = 2 * k + (t[k] < x);
    k >>= __builtin_ffs(~k);
    return t[k];
}
```

我们运行它，结果……嗯，看起来没那么好：

![](../img/search-eytzinger.svg)

较小数组上的延迟与无分支二分查找实现相当——这并不奇怪，因为它只有两行代码——但它开始变差的时间要早得多。原因是 Eytzinger 二分查找没有获得空间局部性的好处：我们最后比较的 3-4 个元素不再位于同一条缓存行中，必须分别取回它们。

如果你更深入地思考，可能会反驳说，改善后的时间局部性应该能弥补这一点。以前，我们只用缓存行的大约 $\frac{1}{16}$ 来存储一个热元素，而现在我们使用了整条缓存行，所以有效缓存大小增大了 16 倍，这让我们能够多覆盖 $\log_2 16 = 4$ 次起始请求。

但再深入想想，你会发现这还不够补偿。缓存其他 15 个元素并非完全无用，而且硬件预取器可以取回我们请求的相邻缓存行。如果这是我们最后的某次请求，那么接下来要读取的剩余内容很可能是已缓存的元素。所以实际上，最后 6-7 次访问很可能被缓存，而不是 3-4 次。

看起来我们切换到这种布局整体上做了一件蠢事，但有一种方法能让它变得值得。

### 预取 {#prefetching}

为了隐藏内存延迟，我们可以使用软件预取，类似于无分支二分查找中的做法。但不是为左右子节点分别发出两条预取指令，我们可以注意到它们在 Eytzinger 数组中是邻居：一个索引为 $2 k$，另一个为 $(2k + 1)$，所以它们很可能位于同一条缓存行中，我们只需要一条指令。

这个观察可以推广到节点 $k$ 的孙子节点——它们也是顺序存储的：

```
2 * 2 * k           = 4 * k
2 * 2 * k + 1       = 4 * k + 1
2 * (2 * k + 1)     = 4 * k + 2
2 * (2 * k + 1) + 1 = 4 * k + 3
```

<!--
\begin{aligned}
   2 \cdot 2 \cdot k       &= 4 \cdot k
\\ 2 \cdot 2 \cdot k + 1   &= 4 \cdot k + 1
\\ 2 \cdot (2 \cdot k) + 1 &= 4 \cdot k + 2
\\ 2 \cdot (2 \cdot k + 1) + 1 &= 4 \cdot k + 3
\end{aligned}
-->

它们的缓存行也可以用一条指令取回。有趣……如果我们继续这样做，不去取直接子节点，而是尽可能向前预取能塞进一条缓存行的尽可能多的后代呢？那将是 $\frac{64}{4} = 16$ 个元素，即第 4 代后代（great-great-grandchildren），其索引从 $16k$ 到 $(16k + 15)$。

现在，如果我们只预取这 16 个元素中的一个，我们可能只会得到其中一部分而不是全部，因为它们可能跨越缓存行边界。我们可以预取第一个*和*最后一个元素，但为了只用一次内存请求，我们需要注意到第一个元素的索引 $16k$ 能被 16 整除，所以它的内存地址将是数组基地址加上某个能被 $16 \cdot 4 = 64$（缓存行大小）整除的量。如果数组起始地址与缓存行对齐，那么这 16 个曾曾孙元素将保证位于同一条缓存行上，而这正是我们需要的。

因此，我们只需要[对齐](/hpc/cpu-cache/alignment)数组：

```c++
t = (int*) std::aligned_alloc(64, 4 * (n + 1));
```

然后在每次迭代时预取索引为 $16 k$ 的元素：

```c++
int lower_bound(int x) {
    int k = 1;
    while (k <= n) {
        __builtin_prefetch(t + k * 16);
        k = 2 * k + (t[k] < x);
    }
    k >>= __builtin_ffs(~k);
    return t[k];
}
```

与上一版本相比，大数组上的性能提高了 3-4 倍，与 `std::lower_bound` 相比约为 2 倍。只多了两行代码，还不错：

![](../img/search-eytzinger-prefetch.svg)

本质上，我们在这里做的事情是通过提前四步预取并重叠内存请求来隐藏延迟。理论上，如果计算不重要，我们期望得到约 4 倍的加速，但实际上我们得到的加速要温和一些。

我们还可以尝试比提前四步预取得更远，而且甚至不需要为此使用超过一条预取指令：我们可以只请求第一条缓存行，并依赖硬件预取其邻居。这个技巧可能提高也可能不会提高实际性能——取决于硬件：

```c++
__builtin_prefetch(t + k * 32);
```

另外注意，最后几次预取请求实际上并不需要，而且事实上它们甚至可能落在为程序分配的内存区域之外。在大多数现代 CPU 上，无效的预取指令会被转换为空操作，所以这不是问题，但在某些平台上，这可能导致变慢，因此，例如把最后约 4 次迭代从循环中拆出来、尝试移除这些预取，可能是有意义的。

这种预取技术让我们最多可以提前读取四个元素，但它并不是真正免费的——我们实际上是在用多余的[内存带宽](/hpc/cpu-cache/bandwidth)换取更低的[延迟](/hpc/cpu-cache/latency)。如果你同时在多个硬件线程上运行多个实例，或者后台有任何其他内存密集型计算，都会显著[影响](/hpc/cpu-cache/sharing)基准测试性能。

但我们可以做得更好。与其一次取四条缓存行，我们可以取*少四倍*的缓存行。在[下一节](../s-tree)中，我们将探讨这种方法。

<!--

But that was a small detour. Let's get back to optimizing for *large* arrays.

[Part 2](https://algorithmica.org/en/b-tree) explores efficient implementation of implicit static B-trees in bandwidth-constrained environment.

-->

### 消除最后一个分支 {#removing-the-last-branch}

最后一点润色：你注意到 Eytzinger 搜索的抖动了吗？这不是随机噪声——让我们放大看看：

![](../img/search-eytzinger-small.svg)

对于形式为 $1.5 \cdot 2^k$ 的数组大小，延迟会高出约 10ns。这些是来自循环本身的分支预测失败——准确地说，是最后一条分支。当数组大小远离 2 的幂时，很难预测循环会执行 $\lfloor \log_2 n \rfloor$ 次还是 $\lfloor \log_2 n \rfloor + 1$ 次迭代，所以我们有 50% 的概率恰好遭遇一次分支预测失败。

一种解决方法是用无穷大把数组填充到最接近的 2 的幂，但这会浪费内存。相反，我们通过总是执行一个恒定的最小迭代次数来摆脱最后这条分支，然后使用谓词化，选择性地对某个虚拟元素进行最后一次比较——该元素保证小于 $x$，这样它的比较就会被抵消：

```c++
t[0] = -1; // an element that is less than x
iters = std::__lg(n + 1);

int lower_bound(int x) {
    int k = 1;

    for (int i = 0; i < iters; i++)
        k = 2 * k + (t[k] < x);

    int *loc = (k <= n ? t + k : t);
    k = 2 * k + (*loc < x);

    k >>= __builtin_ffs(~k);

    return t[k];
}
```

现在的曲线是平滑的，在小数组上只比无分支二分查找慢几个周期：

![](../img/search-eytzinger-branchless.svg)

有趣的是，现在 GCC 未能把分支替换为 `cmov`，而 Clang 可以。1-1 平。

### 附录：随机二分查找 {#appendix-random-binary-search}

顺便说一句，为随机二分查找求精确的期望比较次数，本身就是一个相当有趣的数学问题。先试着自己解决吧！

*算法上*的计算方法是通过动态规划。如果我们用 $f_n$ 表示在大小为 $n$ 的搜索区间上查找随机下界的期望比较次数，那么可以通过考虑所有 $(n - 1)$ 种可能的分割，由之前的 $f_n$ 计算得出：

$$
f_n = \sum_{l = 1}^{n - 1} \frac{1}{n-1} \cdot \left( f_l \cdot \frac{l}{n} + f_{n - l} \cdot \frac{n - l}{n} \right) + 1
$$

直接应用这个公式会得到一个 $O(n^2)$ 算法，但我们可以通过这样重排求和来优化它：

$$
\begin{aligned}
f_n &= \sum_{i = 1}^{n - 1} \frac{ f_i \cdot i + f_{n - i} \cdot (n - i) }{ n \cdot (n - 1) } + 1
\\  &= \frac{2}{n \cdot (n - 1)} \cdot \sum_{i = 1}^{n - 1} f_i \cdot i + 1
\end{aligned}
$$

为了更新 $f_n$，我们只需要计算所有 $i < n$ 的 $f_i \cdot i$ 之和。为此，我们引入两个新变量：

$$
g_n = f_n \cdot n,
\;\;
s_n = \sum_{i=1}^{n} g_n
$$

现在它们可以依次计算：

$$
\begin{aligned}
g_n &= f_n \cdot n
     = \frac{2}{n-1} \cdot \sum_{i = 1}^{n - 1} g_i + n
     = \frac{2}{n - 1} \cdot s_{n - 1} + n
\\ s_n &= s_{n - 1} + g_n
\end{aligned}
$$

这样我们得到了一个 $O(n)$ 算法，但我们还能做得更好。把 $g_n$ 代入 $s_n$ 的更新公式：

$$
\begin{aligned}
s_n &= s_{n - 1} + \frac{2}{n - 1} \cdot s_{n - 1} + n
\\  &= (1 + \frac{2}{n - 1}) \cdot s_{n - 1} + n
\\  &= \frac{n + 1}{n - 1} \cdot s_{n - 1} + n
\end{aligned}
$$

<!-- todo: can we simplify the proof and get rid of r? -->

下一个技巧更复杂。我们这样定义 $r_n$：

$$
\begin{aligned}
r_n &= \frac{s_n}{n}
\\  &= \frac{1}{n} \cdot \left(\frac{n + 1}{n - 1} \cdot s_{n - 1} + n\right)
\\  &= \frac{n + 1}{n} \cdot \frac{s_{n - 1}}{n - 1} + 1
\\  &= \left(1 + \frac{1}{n}\right) \cdot r_{n - 1} + 1
\end{aligned}
$$

我们可以把它代入之前得到的 $g_n$ 公式：

$$
g_n = \frac{2}{n - 1} \cdot s_{n - 1} + n = 2 \cdot r_{n - 1} + n
$$

回想 $g_n = f_n \cdot n$，我们可以用 $f_n$ 表示 $r_{n - 1}$：

$$
f_n \cdot n = 2 \cdot r_{n - 1} + n
\implies
r_{n - 1} = \frac{(f_n - 1) \cdot n}{2}
$$

最后一步。我们刚刚用 $r_{n - 1}$ 表示了 $r_n$，用 $f_n$ 表示了 $r_{n - 1}$。这让我们可以用 $f_n$ 表示 $f_{n + 1}$：

$$
\begin{aligned}
&&\quad r_n &= \left(1 + \frac{1}{n}\right) \cdot r_{n - 1} + 1
\\ &\Rightarrow & \frac{(f_{n + 1} - 1) \cdot (n + 1)}{2} &= \left(1 + \frac{1}{n}\right) \cdot \frac{(f_n - 1) \cdot n}{2} + 1
\\ &&&= \frac{n + 1}{2} \cdot (f_n - 1) + 1
\\ &\Rightarrow & (f_{n + 1} - 1) &= (f_{n} - 1) + \frac{2}{n + 1}
\\ &\Rightarrow &f_{n + 1} &= f_{n} + \frac{2}{n + 1}
\\ &\Rightarrow &f_{n} &= f_{n - 1} + \frac{2}{n}
\\ &\Rightarrow &f_{n} &= \sum_{k = 2}^{n} \frac{2}{k}
\end{aligned}
$$

最后一个表达式是[调和级数](https://en.wikipedia.org/wiki/Harmonic_series_(mathematics))的两倍，众所周知，当 $n \to \infty$ 时它近似于 $\ln n$。因此，随机二分查找会比普通二分查找多做 $\frac{2 \ln n}{\log_2 n} = 2 \ln 2 \approx 1.386$ 倍比较。

### 致谢 {#acknowledgements}

本文大致基于 Paul-Virak Khuong 和 Pat Morin 的“[Array Layouts for Comparison-Based Searching](https://arxiv.org/pdf/1509.05053.pdf)”。该文长达 46 页，更详细地讨论了这些方法以及许多其他（不太成功的）方法。我强烈建议你也去看看——这是我最喜欢的性能工程论文之一。

感谢 Marshall Lochbaum [提供](https://github.com/algorithmica-org/algorithmica/issues/57)了随机二分查找的证明。我自己无论如何都推不出来。

我还很久以前从某个博客偷来了这些漂亮的布局可视化图，但我不记得那个博客的名字以及它们的许可证，反向图片搜索也找不到了。如果你不起诉我，谢谢你，不管你是谁！
