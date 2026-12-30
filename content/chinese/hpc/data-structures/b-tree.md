---
title: 搜索树
weight: 3
---

在[上一篇文章](../s-tree)中，我们设计并实现了*静态* B 树，以加速有序数组中的二分查找。在其[最后一节](../s-tree/#as-a-dynamic-tree)中，我们简要讨论了如何让它们重新变得*动态*，同时保留来自 [SIMD](/hpc/simd) 的性能收益，并通过在 S+ 树的内部节点中添加和跟随显式指针验证了我们的预测。

在本文中，我们接着上述提议，为整数键设计一棵功能最小化的搜索树，[实现了](#evaluation)相较 `std::set` 最高 18x/8x、相较 [`absl::btree`](https://abseil.io/blog/20190812-btree) 最高 7x/2x 的加速（分别针对 `lower_bound` 和 `insert` 查询）——而且仍有充足的改进空间。

对于 32 位整数，该结构的内存开销约为 30%，最终实现[不到 150 行 C++](https://github.com/sslotin/amh-code/blob/main/b-tree/btree-final.cc)。它可以轻松推广到其他算术类型以及短小/定长的字符串，例如哈希、国家代码和股票代码。

<!--

7-18x/3-8x speedup over `std::set` and 3-7x/1.5-2x

that we call *B− tree*

-->

## B− 树 {#b-tree}

与我们在其他案例研究中通常所做的小幅增量改进不同，在本文中，我们将只实现一个数据结构，我们将其命名为 *B− 树*，它基于 [B+ 树](../s-tree/#b-tree-layout-1)，但有几处细微差别：

- B− 树的节点除了指向内部节点子节点的指针之外，不存储任何指针或元数据（而 B+ 树的叶子节点存储指向下一个叶子节点的指针）。这让我们能够把叶子节点中的键完美地放置在缓存行上。
- 我们将键 $i$ 定义为子节点 $i$ 的子树中的*最大*键，而不是子节点 $(i + 1)$ 的子树中的*最小*键。这样，到达叶子之后就不必再获取任何其他节点（在 B+ 树中，叶子节点中的所有键都可能小于搜索键，因此我们需要前往下一个叶子节点去获取它的第一个元素）。

我们还使用了 $B=32$ 的节点大小，这比通常的要小。之所以不取 $16$（这对 S+ 树是[最优的](../s-tree/#modifications-and-further-optimizations)），是因为我们有获取指针带来的额外开销，而将树高降低约 20% 的收益超过了每个节点处理两倍元素数量的代价；此外，它还能改善 `insert` 查询的运行时间，因为该查询平均每 $\frac{B}{2}$ 次插入就需要执行一次代价高昂的节点分裂。

<!--

We will discuss other node sizes later.

This is needed simd to be efficient (we will discuss other node sizes later).

There is some overhead, so it makes sense to use more than one cache line.

Analogous to the B+ tree,

-->

### 内存布局 {#memory-layout}

虽然从软件工程的角度看这大概不是最好的做法，我们将直接把这棵完整的树存储在一个预先分配的大数组中，不区分叶子节点和内部节点：

```c++
const int R = 1e8;
alignas(64) int tree[R];
```

我们还用无穷大预先填充这个数组以简化实现：

```c++
for (int i = 0; i < R; i++)
    tree[i] = INT_MAX;
```

（一般而言，与 `std::set` 或在底层使用 `new` 的其他结构进行比较在技术上有作弊之嫌，但内存分配和初始化在这里并不是瓶颈，所以这不会显著影响评估。）

两种节点类型都按有序顺序连续存储其键，并通过其第一个键在数组中的索引来标识：

- 叶子节点最多有 $(B - 1)$ 个键，但会用无穷大填充至 $B$ 个元素。
- 内部节点最多有 $(B - 2)$ 个键（填充至 $B$ 个元素），以及最多 $(B - 1)$ 个子节点索引（同样填充至 $B$ 个元素）。

这些设计决策并非随意为之：

- 这种填充确保叶子节点恰好占用 2 个缓存行，内部节点恰好占用 4 个缓存行。
- 我们特意使用[索引而不是指针](/hpc/cpu-cache/pointers/)，以节省缓存空间并让通过 SIMD 移动它们变得更快。  
  （从现在起，我们将不加区分地使用“指针”和“索引”这两个词。）
- 尽管索引存储在不同的缓存行中，我们还是把索引紧跟在键之后存放，因为[我们有理由这样做](/hpc/cpu-cache/aos-soa/)。
- 我们有意在叶子节点中“浪费”一个数组单元、在内部节点中“浪费” $2+1=3$ 个单元，因为在节点分裂期间我们需要用它们来存储临时结果。

最初，我们只有一个空的叶子节点作为根：

```c++
const int B = 32;

int root = 0;   // where the keys of the root start
int n_tree = B; // number of allocated array cells
int H = 1;      // current tree height
```

要“分配”一个新节点，如果它是叶子节点，我们只需将 `n_tree` 增加 $B$；如果它是内部节点，则增加 $2 B$。

由于新节点只能通过分裂已满的节点来创建，除根节点外，每个节点至少是半满的。这意味着每整数元素需要 4 到 8 个字节（内部节点对此数字的贡献约为 $\frac{1}{16}$），前者对应插入是顺序进行的情况，后者对应输入是恶意构造的情况。当查询均匀分布时，节点平均约 75% 满，折算下来每个元素约 5.2 个字节。

与基于指针的二叉树相比，B 树在内存上非常高效。例如，`std::set` 至少需要三个指针（左子节点、右子节点和父节点），仅这一项就花费 $3 \times 8 = 24$ 字节，再加上由于[结构填充](/hpc/cpu-cache/alignment/)至少还需要另外 $8$ 字节来存储键和元信息。

### 搜索 {#searching}

超过 90% 的操作是查找，这是非常常见的情形；即使并非如此，其他每个树操作通常也都要先定位一个键，所以我们将从实现和优化搜索开始。

在我们实现 [S 树](../s-tree/#optimization)时，由于混合/打包指令工作方式的复杂性，我们最终以置换后的顺序存储键。对于*动态树*问题，以置换顺序存储键会让插入的实现困难得多，所以我们改为改变这种做法。

考虑如何找到元素 `x` 在有序数组中的应有位置，还有一种替代视角：不是“第一个不小于 `x` 的元素的索引”，而是“小于 `x` 的元素个数”。这一观察引出如下思路：将键与 `x` 进行比较，把向量掩码聚合为一个 32 位掩码（只要映射是双射，每一位可以对应任意元素），然后对它调用 `popcnt`，返回小于 `x` 的元素个数。

这个技巧让我们能够高效地执行局部搜索，而且无需任何洗牌操作：

```c++
typedef __m256i reg;

reg cmp(reg x, int *node) {
    reg y = _mm256_load_si256((reg*) node);
    return _mm256_cmpgt_epi32(x, y);
}

// returns how many keys are less than x
unsigned rank32(reg x, int *node) {
    reg m1 = cmp(x, node);
    reg m2 = cmp(x, node + 8);
    reg m3 = cmp(x, node + 16);
    reg m4 = cmp(x, node + 24);

    // take lower 16 bits from m1/m3 and higher 16 bits from m2/m4
    m1 = _mm256_blend_epi16(m1, m2, 0b01010101);
    m3 = _mm256_blend_epi16(m3, m4, 0b01010101);
    m1 = _mm256_packs_epi16(m1, m3); // can also use blendv here, but packs is simpler

    unsigned mask = _mm256_movemask_epi8(m1);
    return __builtin_popcount(mask);    
}
```

注意，由于这一过程，我们必须用无穷大填充“键区域”，这使我们无法在空出的单元中存储元数据（除非我们也愿意在加载 SIMD 通道时多花几个周期把它屏蔽掉）。

现在，要实现 `lower_bound`，我们可以像在 S+ 树中那样沿树下降，但在计算出子节点编号之后再获取指针：

```c++
int lower_bound(int _x) {
    unsigned k = root;
    reg x = _mm256_set1_epi32(_x);
    
    for (int h = 0; h < H - 1; h++) {
        unsigned i = rank32(x, &tree[k]);
        k = tree[k + B + i];
    }

    unsigned i = rank32(x, &tree[k]);

    return tree[k + i];
}
```

实现搜索很容易，而且不会引入太多开销。困难的部分是实现插入。

### 插入 {#insertion}

一方面，正确地实现插入需要大量代码；但另一方面，这些代码中的大部分都极少执行，所以我们不必太在意它的性能。大多数时候，我们只需到达叶子节点（这一点我们已经知道怎么做了），然后向其插入一个新键，把某个后缀的键向右移动一位。偶尔我们还需要分裂节点和/或更新一些祖先，但这相对罕见，所以让我们先关注最常见的执行路径。

要向一个含有 $(B - 1)$ 个有序元素的数组插入一个键，我们可以把它们加载到向量寄存器中，然后[mask-store](/hpc/simd/masking)到向右一位的位置，使用的掩码是[预先计算好的](/hpc/compilation/precalc/)（它指出对于给定的 `i` 需要写入哪些元素）：

```c++
struct Precalc {
    alignas(64) int mask[B][B];

    constexpr Precalc() : mask{} {
        for (int i = 0; i < B; i++)
            for (int j = i; j < B - 1; j++)
                // everything from i to B - 2 inclusive needs to be moved
                mask[i][j] = -1;
    }
};

constexpr Precalc P;

void insert(int *node, int i, int x) {
    // need to iterate right-to-left to not overwrite the first element of the next lane
    for (int j = B - 8; j >= 0; j -= 8) {
        // load the keys
        reg t = _mm256_load_si256((reg*) &node[j]);
        // load the corresponding mask
        reg mask = _mm256_load_si256((reg*) &P.mask[i][j]);
        // mask-write them one position to the right
        _mm256_maskstore_epi32(&node[j + 1], mask, t);
    }
    node[i] = x; // finally, write the element itself
}
```

这个 [constexpr 魔法](/hpc/compilation/precalc/)是我们用到的唯一一项 C++ 特性。

还有其他做法，其中一些可能更高效，但我们暂时就停在这里。

当我们分裂一个节点时，需要把一半的键移到另一个节点，所以我们再写一个原语来完成这件事：

```c++
// move the second half of a node and fill it with infinities
void move(int *from, int *to) {
    const reg infs = _mm256_set1_epi32(INT_MAX);
    for (int i = 0; i < B / 2; i += 8) {
        reg t = _mm256_load_si256((reg*) &from[B / 2 + i]);
        _mm256_store_si256((reg*) &to[i], t);
        _mm256_store_si256((reg*) &from[B / 2 + i], infs);
    }
}
```

有了这两个向量函数，我们现在可以非常小心地实现插入：

```c++
void insert(int _x) {
    // the beginning of the procedure is the same as in lower_bound,
    // except that we save the path in case we need to update some of our ancestors
    unsigned sk[10], si[10]; // k and i on each iteration
    //           ^------^ We assume that the tree height does not exceed 10
    //                    (which would require at least 16^10 elements)
    
    unsigned k = root;
    reg x = _mm256_set1_epi32(_x);

    for (int h = 0; h < H - 1; h++) {
        unsigned i = rank32(x, &tree[k]);

        // optionally update the key i right away
        tree[k + i] = (_x > tree[k + i] ? _x : tree[k + i]);
        sk[h] = k, si[h] = i; // and save the path
        
        k = tree[k + B + i];
    }

    unsigned i = rank32(x, &tree[k]);

    // we can start computing the is-full check before insertion completes
    bool filled  = (tree[k + B - 2] != INT_MAX);

    insert(tree + k, i, _x);

    if (filled) {
        // the node needs to be split, so we create a new leaf node
        move(tree + k, tree + n_tree);
        
        int v = tree[k + B / 2 - 1]; // new key to be inserted
        int p = n_tree;              // pointer to the newly created node
        
        n_tree += B;

        for (int h = H - 2; h >= 0; h--) {
            // ascend and repeat until we reach the root or find a the node is not split
            k = sk[h], i = si[h];

            filled = (tree[k + B - 3] != INT_MAX);

            // the node already has a correct key (the right one)
            //                  and a correct pointer (the left one)
            insert(tree + k,     i,     v);
            insert(tree + k + B, i + 1, p);
            
            if (!filled)
                return; // we're done

            // create a new internal node
            move(tree + k,     tree + n_tree);     // move keys
            move(tree + k + B, tree + n_tree + B); // move pointers

            v = tree[k + B / 2 - 1];
            tree[k + B / 2 - 1] = INT_MAX;

            p = n_tree;
            n_tree += 2 * B;
        }

        // if reach here, this means we've reached the root,
        // and it was split into two, so we need a new root
        tree[n_tree] = v;

        tree[n_tree + B] = root;
        tree[n_tree + B + 1] = p;

        root = n_tree;
        n_tree += 2 * B;
        H++;
    }
}
```

这里有许多低效之处，但幸运的是，`if (filled)` 的函数体极少执行——大约每 $\frac{B}{2}$ 次插入一次——而且插入性能并非我们的首要目标，所以我们就这样把它留在那里。

## 评估 {#evaluation}

我们只实现了 `insert` 和 `lower_bound`，所以这就是我们要测量的内容。

我们希望评估花费合理的时间，因此我们的基准是一个在两个步骤之间交替进行的循环：

- 使用逐个 `insert` 将结构大小从 $1.17^k$ 增加到 $1.17^{k+1}$，并测量所花的时间。
- 执行 $10^6$ 次随机 `lower_bound` 查询，并测量所花的时间。

我们从规模 $10^4$ 开始，到 $10^7$ 结束，总共约 $50$ 个数据点。对于两种查询类型，我们都在 $[0, 2^{30})$ 范围内均匀生成数据，且各阶段之间相互独立。由于数据生成过程允许出现重复的键，我们与 `std::multiset` 和 `absl::btree_multiset`[^absl] 进行了比较，不过为简洁起见，我们仍称它们为 `std::set` 和 `absl::btree`。我们还为三次运行都在系统层面启用了[大页](/hpc/cpu-cache/paging)。

[^absl]: 如果你也觉得只与 Abseil 的 B 树比较不够有说服力，[欢迎](https://github.com/sslotin/amh-code/tree/main/b-tree)把你最喜欢的搜索树加入这个基准。

<!--

Keys are uniform, but we should not rely on that fact (e.g., using interpolation search).

It is common that >90% of operations are lookups. Optimizing searches is important because every other operation starts with locating a key.

I apologize to everyone else, but this is sort of your fault for not using a public benchmark.

-->

B− 树的性能与我们最初的预测相符——至少对于查找而言：

![](../img/btree-absolute.svg)

相对加速比随结构大小而变化——相较 STL 为 7-18x/3-8x，相较 Abseil 为 3-7x/1.5-2x：

![](../img/btree-relative.svg)

插入只比 `absl::btree` 快 1.5-2 倍，而后者一切都用标量代码完成。对于插入*为何*如此之慢，我最好的猜测是数据依赖：由于树节点可能发生变化，CPU 在前一个查询完成之前无法开始处理下一个查询（两种查询的[真实延迟](../s-tree/#comparison-with-stdlower_bound)大致相当，约为 `lower_bound` 倒数吞吐量的 3 倍）。

![](../img/btree-absl.svg)

当结构大小较小的时候，`lower_bound` 的[倒数吞吐量](../s-tree/#comparison-with-stdlower_bound)以离散的台阶上升：只有根节点需要访问时从 3.5ns 开始，然后增长到 6.5ns（两个节点），再增长到 12ns（三个节点），之后触及 L2 缓存（图中未显示）并开始更平滑地增长，但在树高增加时仍有明显的尖峰。

有趣的是，即使只存储单个键，B− 树也优于 `absl::btree`：前者大约花费 5ns 停在[分支预测错误](/hpc/pipelining/branching/)上，而（B− 树中的搜索）是完全无分支的。

### 可做的优化 {#possible-optimizations}

在我们之前的数据结构优化工作中，尽可能让更多变量成为编译期常量带来了很大帮助：编译器可以硬编码这些常量到机器码中、简化算术运算、展开所有循环，并为我们做许多其他好事。

如果我们的树具有恒定高度，这根本不会成为问题，但它并不是。不过它在*很大程度*上是恒定的：高度很少变化，事实上在基准测试的约束下，最大高度只有 6。

我们能做的是为几个不同的编译期常量高度预先编译 `insert` 和 `lower_bound` 函数，并随着树的增长在它们之间切换。惯用的 C++ 方式是使用虚函数，但我更愿意显式地使用原始函数指针，就像这样：

```c++
void (*insert_ptr)(int);
int (*lower_bound_ptr)(int);

void insert(int x) {
    insert_ptr(x);
}

int lower_bound(int x) {
    return lower_bound_ptr(x);
}
```

现在我们定义以树高作为参数的模板函数，并在 `insert` 函数内的 grow-tree 代码块中随着树的增长更改这些指针：

```c++
template <int H>
void insert_impl(int _x) {
    // ...
}

template <int H>
void insert_impl(int _x) {
    // ...
    if (/* tree grows */) {
        // ...
        insert_ptr = &insert_impl<H + 1>;
        lower_bound_ptr = &lower_bound_impl<H + 1>;
    }
}

template <>
void insert_impl<10>(int x) {
    std::cerr << "This depth was not supposed to be reached" << std::endl;
    exit(1);
}
```

<!--
insert_ptr = &insert_impl<1>;
lower_bound_ptr = &lower_bound_impl<1>;
-->

我尝试过，但无法获得任何性能提升，不过我仍然对这种做法抱有很高期望，因为编译器（理论上）可以消除 `sk` 和 `si`，完全移除任何临时存储，并且只读取和计算所有内容一次，从而极大地优化 `insert` 过程。

插入或许还可以通过使用更大的块大小来优化，因为这样节点分裂会变得罕见，但代价是查找变慢。我们也可以尝试为不同层使用不同的节点大小：叶子节点或许应该比内部节点更大。

**另一个想法**是在插入时把多余的键移到兄弟节点，尽可能推迟节点分裂。

其中一种具体的改法称为 B* 树。如果当前节点已满，它就把最后一个键移到下一个节点；当两个节点都满时，它把二者一并分裂，产生三个 ⅔ 满的节点。这降低了内存开销（节点平均将是 ⅚ 满），并增大了扇出因子、降低了树高，从而有利于所有操作。

这种技术甚至可以扩展为（比如）三到四路分裂，不过进一步的推广会以 `insert` 变慢为代价。

**还有一个想法**是去掉（部分）指针。例如，对于较大的树，我们大概可以负担得起用一棵小型的 [S+ 树](../s-tree)（约 $16 \cdot 17$ 个元素）作为根，并在它每次发生变化的罕见时刻从头重建它。遗憾的是，你无法把它扩展到整棵树：我相信某处有一篇论文指出，我们无法在不使每次查询都要执行 $\Omega(\sqrt n)$ 次操作的情况下，把动态结构完全变成隐式的。

我们也可以尝试一些非树形数据结构，比如[跳表](https://en.wikipedia.org/wiki/Skip_list)。甚至还有过一次[将其向量化的成功尝试](https://doublequan.github.io/)——尽管加速并不那么令人印象深刻。我对跳表（尤其是它）能被改进不抱太高期望，不过在并发场景下它也许能达到更高的总吞吐量。

### 其他操作 {#other-operations}

要*删除*一个键，我们可以类似地定位它，并用同样的 mask-store 技巧把它从节点中移除。之后，如果节点至少是半满的，我们就完成了。否则，我们尝试从下一个兄弟节点借一个键。如果该兄弟节点有超过 $\frac{B}{2}$ 个键，我们就追加它的第一个键，并把它的键向左移动一位。否则，当前节点和下一个节点的键数都少于 $\frac{B}{2}$，因此我们可以合并它们，然后前往父节点并在那里迭代地删除一个键。

我们可能想要实现的另一件事是*迭代*。从 `l` 到 `r` 批量加载每个键是一种非常常见的模式——例如，在数据库中 `SELECT abc ORDER BY xyz` 这类查询中——而 B+ 树通常在数据层存储指向下一个节点的指针，以支持这种快速迭代。在 B− 树中，由于我们使用的节点大小小得多，如果这样做就可能遇到[指针追逐](/hpc/cpu-cache/latency/)问题。前往父节点并读取其全部 $B$ 个指针可能更快，因为这消除了这个问题。因此，一个祖先栈（即 `sk` 和 `si` 数组，我们在 `insert` 中使用过它们）可以充当迭代器，甚至可能比在节点中单独存储指针更好。

我们可以轻松实现 `std::set` 所做的几乎所有事情，但 B− 树和任何其他 B 树一样，极不可能成为 `std::set` 的直接替代品，原因在于指针稳定性这一要求：指向元素的指针应保持有效，除非该元素被删除，而当我们不断地分裂和合并节点时，这很难做到。这不仅是搜索树的问题，也是大多数数据结构的普遍问题：同时拥有指针稳定性和高性能几乎是不可能的。

<!--
Maybe if the C++ standard adds something like `std::set_with_unstable_pointers`

We can't store junk in keys.
-->

## 致谢 {#acknowledgements}

感谢来自 Google 的 [Danila Kutenin](https://danlark.org/)，我们围绕 B 树在 Abseil 中的适用性与用法进行了有意义的讨论。

<!-- One interesting use case is *rope*, also known as *cord*, which is used for wrapping strings in a tree to support mass operations. For example, editing a very large text file. Which is the topic. -->
