---
title: 静态 B 树
weight: 2
---

本文是[上一节](../binary-search)的续篇。在那一节中，我们通过消除分支和改善内存布局优化了二分查找。这里我们同样会在有序数组中搜索，但这一次不再局限于每次只读取并比较一个元素。

在本节中，我们把为二分查找开发的技术推广到*静态 B 树*，并使用 [SIMD 指令](/hpc/simd)进一步加速。具体来说，我们会给出两种新的隐式数据结构：

- [第一种](#b-tree-layout)基于 B 树的内存布局。根据数组大小，它比 `std::lower_bound` 快至多 8 倍，同时占用与数组相同的空间，只需对数组元素做一次置换。
- [第二种](#b-tree-layout-1)基于 B+ 树的内存布局，比 `std::lower_bound` 快至多 15 倍，而只多用 6-7% 的内存——或者，在我们能够保留原始有序数组的情况下，只占用其 6-7% **的**内存。

为了把它们与 B 树——那种带有指针、每个节点有数百到数千个键、并且内部存在空白空间的结构——区分开来，我们分别用 *S-tree* 和 *S+ tree* 来称呼这两种特定的内存布局[^name]。

[^name]: [与 B 树类似](https://en.wikipedia.org/wiki/B-tree#Origin)，“S 树中的 S 代表什么，你想得越多，就越能理解 S 树。”

<!--

与 B 树中的 B 代表许多东西类似，我们对这个字母的理由甚至比 Bayer 对 B 树的理由还要充分：它代表 succinct（简洁）、static（静态）、simd、我的名字、我的姓氏。

- *S-tree*：一种基于隐式（无指针）B 布局的方法，借助 SIMD 操作高效地执行搜索，使用更少的内存带宽；它在小数组上约快 8 倍，在大数组上约快 5 倍。
- *S+ tree*：一种类似地基于 B+ 布局的方法，在小数组上可快至多 15 倍，在大数组上约快 7 倍。它占用数组内存的 6-7%。

计算机视觉中还有一种鲜为人知的数据结构。

最后两种方法使用了 SIMD，严格来说这使它们不再属于二分查找。严格来说，这不是一个可以直接替换的方案，因为它需要一些预处理；但我想不出有多少场景是拿到了一个有序数组，却无法花线性时间做预处理的。

-->

据我所知，这是对现有[方法](http://kaldewey.com/pubs/FAST__SIGMOD10.pdf)的一次重大改进。和之前一样，我们使用以 Zen 2 CPU 为目标的 Clang 10，但性能提升应该大体上可以迁移到大多数其他平台，包括基于 Arm 的芯片。如果你想在自己的机器上测试，可以使用最终实现的[这个单源基准测试](https://github.com/sslotin/amh-code/blob/main/binsearch/standalone.cc)。

这是一篇长文，而且它同时也是一份[教材](/hpc/)案例研究，因此出于教学目的，我们会逐步改进算法。如果你已经是专家，能够毫不费力地阅读大量[内建函数](/hpc/simd/intrinsics)代码而几乎不需要上下文，可以直接跳到[最终实现](#implicit-b-tree-1)。

## B 树布局 {#b-tree-layout}

B 树推广了二叉搜索树的概念，允许节点拥有两个以上的孩子。阶为 $k$ 的 B 树节点不再只存一个键，而是最多可以存储 $B = (k - 1)$ 个按序排列的键，以及最多 $k$ 个指向子节点的指针。每个孩子 $i$ 都满足以下性质：其子树中的所有键都位于父节点的第 $(i - 1)$ 个键与第 $i$ 个键之间（如果这些键存在）。

![4 阶 B 树](../img/b-tree.jpg)

这种方法的主要优势在于，它把树高缩短为原来的 $\frac{\log_2 n}{\log_k n} = \frac{\log k}{\log 2} = \log_2 k$ 分之一，而只要一个节点能放进单个[内存块](/hpc/external-memory/hierarchy/)，读取每个节点所需的时间仍大致相同。

B 树最初主要是为了管理磁盘上的数据库而开发的；在那种场景中，随机读取单个字节的延迟，与顺序读取随后 1MB 数据所需的时间相当。对于我们的用例，将使用 $B = 16$ 个元素——也就是 $64$ 字节，相当于一个缓存行的大小——作为块大小。这使得树高以及每次查询读取的缓存行总数，都只有二分查找对应数值的 $\log_2 17 \approx 4$ 分之一。

### 隐式 B 树 {#implicit-b-tree}

在 B 树节点中存储和读取指针会浪费宝贵的缓存空间并降低性能，但在插入和删除时改变树结构又离不开它们。不过，当没有更新、树的结构是*静态*的时候，我们就可以去掉指针，使结构变成*隐式的*。

实现这一点的方法之一，是把 [Eytzinger 编号](../binary-search#eytzinger-layout)推广到 $(B + 1)$ 叉树：

- 根节点编号为 $0$。
- 节点 $k$ 有 $(B + 1)$ 个子节点，编号为 $\\{k \cdot (B + 1) + i + 1\\}$，其中 $i \in [0, B]$。

这样一来，我们只需分配一个存放键的大型二维数组，并依靠索引运算定位树中的子节点，就能只使用 $O(1)$ 的额外内存：

```c++
const int B = 16;

int nblocks = (n + B - 1) / B;
int btree[nblocks][B];

int go(int k, int i) { return k * (B + 1) + i + 1; }
```

<!-- todo: 精确高度 -->

这种编号方式会自动让 B 树成为完全或几乎完全的，其高度为 $\Theta(\log_{B + 1} n)$。如果初始数组的长度不是 $B$ 的倍数，最后一个块会用该数据类型的最大值填充。

### 构建 {#construction}

我们可以像构建 Eytzinger 数组那样来构建这棵 B 树——通过遍历搜索树：

```c++
void build(int k = 0) {
    static int t = 0;
    if (k < nblocks) {
        for (int i = 0; i < B; i++) {
            build(go(k, i));
            btree[k][i] = (t < n ? a[t++] : INT_MAX);
        }
        build(go(k, B));
    }
}
```

这是正确的，因为初始数组中的每个值都会被复制到结果数组中的唯一位置；并且由于每次下降到子节点时 $k$ 都会乘以 $(B + 1)$，树高为 $\Theta(\log_{B+1} n)$。

请注意，这种编号会造成轻微的不平衡：更靠左的孩子可能拥有更大的子树，不过这种情况只涉及 $O(\log_{B+1} n)$ 个父节点。

### 查找 {#searches}

为了求下界，我们需要读取节点中的 $B$ 个键，找到第一个不小于 $x$ 的键 $a_i$，下降到第 $i$ 个孩子，然后继续这一过程，直到抵达叶节点。寻找这第一个键的方式有一些变化。例如，我们可以做一次很小的内部二分查找，共进行 $O(\log B)$ 次迭代；或者直接按顺序比较每个键，在 $O(B)$ 时间内找到局部下界，并希望循环能稍微提前退出。

但我们不打算这么做——因为我们可以使用 [SIMD](/hpc/simd)。它不太适合分支，所以本质上我们要做的是：无论如何都与全部 $B$ 个元素比较，根据这些比较计算出一个位掩码，然后用 `ffs` 指令找出对应于第一个“不小于”元素的位：

```cpp
int mask = (1 << B);

for (int i = 0; i < B; i++)
    mask |= (btree[k][i] >= x) << i;

int i = __builtin_ffs(mask) - 1;
// now i is the number of the correct child node
```

不幸的是，编译器目前还不够聪明，无法[自动向量化](/hpc/simd/auto-vectorization/)这段代码，因此我们必须手动优化。在 AVX2 中，我们可以加载 8 个元素，将它们与搜索键比较，生成一个[向量掩码](/hpc/simd/masking/)，然后用 `movemask` 从中提取标量掩码。下面是一个经过简化的图示示例，展示我们想要做的事情：

```center
       y = 4        17       65       103     
       x = 42       42       42       42      
   y ≥ x = 00000000 00000000 11111111 11111111
           ├┬┬┬─────┴────────┴────────┘       
movemask = 0011                               
           ┌─┘                                
     ffs = 3                                  
```

由于我们一次只能处理 8 个元素（这是块 / 缓存行大小的一半），就必须把元素分成两组，然后合并两个 8 位掩码。为此，把条件改成 `x > y` 并改为计算反转后的掩码会稍微容易一些：

```c++
typedef __m256i reg;

int cmp(reg x_vec, int* y_ptr) {
    reg y_vec = _mm256_load_si256((reg*) y_ptr); // load 8 sorted elements
    reg mask = _mm256_cmpgt_epi32(x_vec, y_vec); // compare against the key
    return _mm256_movemask_ps((__m256) mask);    // extract the 8-bit mask
}
```

现在，为了处理整个块，我们需要调用它两次并合并掩码：

```c++
int mask = ~(
    cmp(x, &btree[k][0]) +
    (cmp(x, &btree[k][8]) << 8)
);
```

为了沿树向下，我们在该掩码上使用 `ffs` 取得正确的孩子编号，然后直接调用前面定义的 `go` 函数：

```c++
int i = __builtin_ffs(mask) - 1;
k = go(k, i);
```

为了最终真正返回结果，我们本想在最后访问的节点中直接读取 `btree[k][i]`，但问题在于，有时局部下界并不存在（$i \ge B$），因为 $x$ 恰好大于该节点中的所有键。理论上，我们可以采用与 [Eytzinger 二分查找](../binary-search/#search-implementation)相同的方法，在算出最后一个索引*之后*再还原正确的元素；但这一次我们没有什么漂亮的位运算技巧，必须做大量[除以 17](/hpc/arithmetic/division)的运算才能算出来，这会很慢，而且几乎肯定得不偿失。

相反，我们只需记住并返回沿树下降过程中遇到的最后一个局部下界：

```c++
int lower_bound(int _x) {
    int k = 0, res = INT_MAX;
    reg x = _mm256_set1_epi32(_x);
    while (k < nblocks) {
        int mask = ~(
            cmp(x, &btree[k][0]) +
            (cmp(x, &btree[k][8]) << 8)
        );
        int i = __builtin_ffs(mask) - 1;
        if (i < B)
            res = btree[k][i];
        k = go(k, i);
    }
    return res;
}
```

这个实现胜过了此前所有的二分查找实现，而且优势巨大：

![](../img/search-btree.svg)

这已经非常好了——但我们还能进一步优化。

### 优化 {#optimization}

首先，让我们把数组内存分配到[大页](/hpc/cpu-cache/paging)上：

```c++
const int P = 1 << 21;                        // page size in bytes (2MB)
const int T = (64 * nblocks + P - 1) / P * P; // can only allocate whole number of pages
btree = (int(*)[16]) std::aligned_alloc(P, T);
madvise(btree, T, MADV_HUGEPAGE);
```

这能在较大数组规模下略微提升性能：

![](../img/search-btree-hugepages.svg)

理想情况下，为了公平比较，我们也应该为所有[此前的实现](../binary-search)启用大页；不过这关系不大，因为它们都有某种形式的预取，可以缓解这个问题。

这个问题解决后，让我们开始真正的优化。首先，我们尽可能使用编译期常量而不是变量，因为这样编译器就能把它们嵌入机器码、展开循环、优化算术运算，并免费帮我们完成各种其他优化。具体来说，我们想提前知道树高：

<!-- todo: 也许这可以算得更简单？ -->

```c++
constexpr int height(int n) {
    // grow the tree until its size exceeds n elements
    int s = 0, // total size so far
        l = B, // size of the next layer
        h = 0; // height so far
    while (s + l - B < n) {
        s += l;
        l *= (B + 1);
        h++;
    }
    return h;
}

const int H = height(N);
```

<!--

```c++
constexpr std::pair<int, int> precalc(int n) {
    int s = 0, // total size
        l = B, // size of next layer
        h = 0; // height so far
    while (s + l - B < n) {
        s += l;
        l *= (B + 1);
        h++;
    }
    int r = (n - s + B - 1) / B; // remaining blocks on the last layer
    return {h, s / B + (r + B) / (B + 1) * (B + 1)};
}

const int [height, nblocks] = precalc(N);
```

-->

接下来，我们可以在节点内更快地找到局部下界。我们不再分别计算两个 8 元素块的局部下界再合并两个 8 位掩码，而是使用 [packs](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html#ig_expand=3037,4870,6715,4845,3853,90,7307,5993,2692,6946,6949,5456,6938,5456,1021,3007,514,518,7253,7183,3892,5135,5260,3915,4027,3873,7401,4376,4229,151,2324,2310,2324,4075,6130,4875,6385,5259,6385,6250,1395,7253,6452,7492,4669,4669,7253,1039,1029,4669,4707,7253,7242,848,879,848,7251,4275,879,874,849,833,6046,7250,4870,4872,4875,849,849,5144,4875,4787,4787,4787,5227,7359,7335,7392,4787,5259,5230,5223,6438,488,483,6165,6570,6554,289,6792,6554,5230,6385,5260,5259,289,288,3037,3009,590,604,5230,5259,6554,6554,5259,6547,6554,3841,5214,5229,5260,5259,7335,5259,519,1029,515,3009,3009,3011,515,6527,652,6527,6554,288,3841,5230,5259,5230,5259,305,5259,591,633,633,5259,5230,5259,5259,3017,3018,3037,3018,3017,3016,3013,5144&text=_mm256_packs_epi32&techs=AVX,AVX2) 指令合并向量掩码，然后只用一次 `movemask` 就把它提取出来：

```c++
unsigned rank(reg x, int* y) {
    reg a = _mm256_load_si256((reg*) y);
    reg b = _mm256_load_si256((reg*) (y + 8));

    reg ca = _mm256_cmpgt_epi32(a, x);
    reg cb = _mm256_cmpgt_epi32(b, x);

    reg c = _mm256_packs_epi32(ca, cb);
    int mask = _mm256_movemask_epi8(c);

    // we need to divide the result by two because we call movemask_epi8 on 16-bit masks:
    return __tzcnt_u32(mask) >> 1;
}
```

这条指令把存放在两个寄存器中的 32 位整数转换成存放在一个寄存器中的 16 位整数——在我们的情况下，相当于把两个向量掩码合并成一个。注意我们交换了比较的顺序——这样最后就不必反转掩码，但必须在开头从搜索键中减去 1[^float] 才能保证结果正确（否则它的行为相当于 `upper_bound`）。

[^float]: 如果你需要处理[浮点数](/hpc/arithmetic/float)键，请考虑 `upper_bound` 是否就足够了——因为如果你确实需要 `lower_bound`，那么从搜索键中减去 1 或机器 epsilon 是不行的：你需要改为[取得前一个可表示的数](https://stackoverflow.com/questions/10160079/how-to-find-nearest-next-previous-double-value-numeric-limitsepsilon-for-give)。除了一些边界情况外，这本质上意味着把它的比特重新解释为整数，减一，再重新解释回浮点数（由于 [IEEE-754 浮点数](/hpc/arithmetic/ieee-754)在内存中的存储方式，这会神奇地奏效）。

问题在于，它会做这种奇怪的穿插，结果的写出顺序是 `a1 b1 a2 b2`，而不是我们想要的 `a1 a2 b1 b2`——许多 AVX2 指令都有这种倾向。为了纠正这一点，我们需要[重排](/hpc/simd/shuffling)结果向量；但与其在查询时进行，不如在预处理阶段就直接对每个节点做置换：

```c++
void permute(int *node) {
    const reg perm = _mm256_setr_epi32(4, 5, 6, 7, 0, 1, 2, 3);
    reg* middle = (reg*) (node + 4);
    reg x = _mm256_loadu_si256(middle);
    x = _mm256_permutevar8x32_epi32(x, perm);
    _mm256_storeu_si256(middle, x);
}
```

现在，在构建完节点之后，我们只需立即调用 `permute(&btree[k])`。交换中间元素可能还有更快的方法，但我们先放在这里，因为目前预处理时间并没有那么重要。

这个新的 SIMD 例程明显更快，因为额外的一次 `movemask` 很慢，而且混合两个掩码也要花不少指令。遗憾的是，现在元素已经被置换，我们不能再直接执行 `res = btree[k][i]` 这样的更新了。我们可以围绕 `i` 用一些位级技巧来解决这个问题，但结果证明，索引一张小型查找表更快，而且也不需要新的分支：

```c++
const int translate[17] = {
    0, 1, 2, 3,
    8, 9, 10, 11,
    4, 5, 6, 7,
    12, 13, 14, 15,
    0
};

void update(int &res, int* node, unsigned i) {
    int val = node[translate[i]];
    res = (i < B ? val : res);
}
```

这个 `update` 过程会花一些时间，但它不在迭代之间的关键路径上，所以对实际性能的影响没那么大。

把所有东西拼在一起（并省去一些其他次要优化）：

```c++
int lower_bound(int _x) {
    int k = 0, res = INT_MAX;
    reg x = _mm256_set1_epi32(_x - 1);
    for (int h = 0; h < H - 1; h++) {
        unsigned i = rank(x, &btree[k]);
        update(res, &btree[k], i);
        k = go(k, i);
    }
    // the last branch:
    if (k < nblocks) {
        unsigned i = rank(x, btree[k]);
        update(res, &btree[k], i);
    }
    return res;
}
```

所有这些工作带来了大约 15-20% 的提升：

![](../img/search-btree-optimized.svg)

到目前为止感觉还不是很令人满意，但这些优化思路我们后面还会复用。

当前实现有两个主要问题：

- `update` 过程开销相当大，尤其是考虑到它很可能根本用不上：17 次中有 16 次，我们都可以直接从最后一个块中取结果。
- 我们进行的迭代次数不是常数，这会造成类似 [Eytzinger 二分查找](../binary-search/#removing-the-last-branch)中的分支预测问题；这一次你也可以在图上看到它，只是延迟的凸起具有 $2^4$ 的周期。

为了解决这些问题，我们需要稍微改变一下布局。

## B+ 树布局 {#b-tree-layout-1}

多数时候，人们所说的 B 树其实是指 *B+ 树*；后者是对 B 树的一种修改，区分了两类节点：

- *内部节点*最多存储 $B$ 个键和 $(B + 1)$ 个指向子节点的指针。第 $i$ 个键始终等于第 $(i + 1)$ 个孩子子树中的最小键。
- *数据节点*或*叶节点*最多存储 $B$ 个键、指向下一个叶节点的指针，以及在结构被用作键值映射时每个键可选关联的一个值。

这种方法的优点包括搜索时间更快（因为内部节点只存储键），以及能够快速遍历一个范围内的条目（沿着指向下一个叶节点的指针），但这会付出一些内存开销：我们必须在内部节点中存储键的副本。

![4 阶 B+ 树](../img/bplus.png)

回到我们的用例，这种布局可以帮助我们解决前面的两个问题：

- 我们要下降到的最后一个节点要么包含局部下界，要么局部下界就是下一个叶节点的第一个键，因此不需要在每次迭代时调用 `update`。
- 所有叶子的深度都相同，因为 B+ 树是在根处生长而不是在叶子处生长，这就消除了分支的需要。 <!-- todo: 展开说明这一点 -->

这种布局的缺点是不够*简洁*（succinct）：我们需要一些额外内存来存储内部节点——确切地说，约为原始数组大小的 $\frac{1}{16}$——但性能提升绝对值得。

### 隐式 B+ 树 {#implicit-b-tree-1}

为了把指针运算写得更明确，我们会把整棵树存储在一个一维数组中。为了尽量减少运行时的索引计算，我们会把每一层依次存放在这个数组里，并使用编译期计算出的偏移量来定位：第 `h` 层中编号为 `k` 的节点，其键从 `btree[offset(h) + k * B]` 开始，而它的第 `i` 个孩子位于 `btree[offset(h - 1) + (k * (B + 1) + i) * B]`。

为了实现这些，我们需要稍微多一些 `constexpr` 函数：

```c++
// number of B-element blocks in a layer with n keys
constexpr int blocks(int n) {
    return (n + B - 1) / B;
}

// number of keys on the layer previous to one with n keys
constexpr int prev_keys(int n) {
    return (blocks(n) + B) / (B + 1) * B;
}

// height of a balanced n-key B+ tree
constexpr int height(int n) {
    return (n <= B ? 1 : height(prev_keys(n)) + 1);
}

// where the layer h starts (layer 0 is the largest)
constexpr int offset(int h) {
    int k = 0, n = N;
    while (h--) {
        k += blocks(n) * B;
        n = prev_keys(n);
    }
    return k;
}

const int H = height(N);
const int S = offset(H); // the tree size is the offset of the (non-existent) layer H

int *btree; // the tree itself is stored in a single hugepage-aligned array of size S
```

注意，我们以相反的顺序存储各层，但同一层内的节点以及节点内的数据仍然是从左到右排列的；此外，层是从下往上编号的：叶子是第 0 层，根是第 `H - 1` 层。这些只是随意的选择——这样写代码只是稍微容易一点。

### 构建 {#construction-1}

为了从有序数组 `a` 构建这棵树，我们首先需要把它复制到第 0 层，并用无穷大填充多余位置：

```c++
memcpy(btree, a, 4 * N);

for (int i = N; i < S; i++)
    btree[i] = INT_MAX;
```

现在我们逐层构建内部节点。对于每个键，我们需要先下降到它右侧的子树，然后一直向左，直到抵达一个叶节点，再取该叶节点的第一个键——它就是该子树中最小的键：

```c++
for (int h = 1; h < H; h++) {
    for (int i = 0; i < offset(h + 1) - offset(h); i++) {
        // i = k * B + j
        int k = i / B,
            j = i - k * B;
        k = k * (B + 1) + j + 1; // compare to the right of the key
        // and then always to the left
        for (int l = 0; l < h - 1; l++)
            k *= (B + 1);
        // pad the rest with infinities if the key doesn't exist 
        btree[offset(h) + i] = (k * B < N ? btree[k * B] : INT_MAX);
    }
}
```

最后再来一个收尾——我们需要对内部节点中的键做置换，以便更快地搜索它们：

```c++
for (int i = offset(1); i < S; i += B)
    permute(btree + i);
```

我们从 `offset(1)` 开始，特意不对叶节点做置换，让数组保持原来的有序顺序。原因在于，如果键被置换过，我们就得在 `update` 中做那种复杂的索引转换，而当这是最后一个操作时，它正处于关键路径上。因此，仅对这一层，我们改用最初那种通过混合掩码来求局部下界的过程。

### 查找 {#searching}

搜索过程比 B 树布局更简单：我们不需要执行 `update`，而且只需要执行固定次数的迭代——不过最后一次要做一些特殊处理：

```c++
int lower_bound(int _x) {
    unsigned k = 0; // we assume k already multiplied by B to optimize pointer arithmetic
    reg x = _mm256_set1_epi32(_x - 1);
    for (int h = H - 1; h > 0; h--) {
        unsigned i = permuted_rank(x, btree + offset(h) + k);
        k = k * (B + 1) + i * B;
    }
    unsigned i = direct_rank(x, btree + k);
    return btree[k + i];
}
```

改用 B+ 布局绝对物有所值：与优化后的 S-tree 相比，S+ tree 快 1.5-3 倍：

![](../img/search-bplus.svg)

图右端的高峰是由于 L1 TLB 不够大造成的：它有 64 个表项，因此最多只能覆盖 64 × 2 = 128MB 的数据，而这恰好是存储 `2^25` 个整数所需的容量。由于约 7% 的内存开销，S+ tree 会稍微更早地碰到这个限制。

### 与 `std::lower_bound` 的比较 {#comparison-with-stdlower_bound}

与二分查找相比，我们已经取得了长足的进步：

![](../img/search-all.svg)

在这些规模下，看相对加速比更有意义：

![](../img/search-relative.svg)

图开头处的陡峭下降是因为 `std::lower_bound` 的运行时间随数组大小平滑增长，而对 S+ 树来说，它在局部是平坦的，只有在需要增加新层时才会以离散的阶梯方式上升。

还有一个我们尚未讨论的重要星号：我们测量的并不是真正的延迟，而是*吞吐量的倒数*——执行大量查询所花的总时间除以查询数量：

```c++
clock_t start = clock();

for (int i = 0; i < m; i++)
    checksum ^= lower_bound(q[i]);

float seconds = float(clock() - start) / CLOCKS_PER_SEC;
printf("%.2f ns per query\n", 1e9 * seconds / m);
```

为了测量*真正的*延迟，我们需要在循环迭代之间引入依赖，使得下一次查询必须等上一次完成后才能开始：

```c++
int last = 0;

for (int i = 0; i < m; i++) {
    last = lower_bound(q[i] ^ last);
    checksum ^= last;
}
```

就真正的延迟而言，加速并没有那么惊人：

![](../img/search-relative-latency.svg)

S+ 树性能提升的很大一部分来自消除分支和最小化内存请求，这使得更多相邻查询的执行可以相互重叠——看起来平均大约能重叠三个。

<!-- 显式地把请求分组到一起？ -->

尽管除了高频交易（HFT）从业者之外，可能没人在意真正的延迟，而且即使大家嘴上说“延迟”，实际测量的都是吞吐量，但在预测用户应用中的可能加速时，这个细微差别仍然值得考虑。

### 各种修改与进一步优化 {#modifications-and-further-optimizations}

<!--

过于臃肿：

```c++
void permute32(int *node) {
    // a b c d 1 2 3 4 -> (a c) (b d) (1 3) (2 4) -> (a c) (1 3) (b d) (2 4)
    reg x = _mm256_load_si256((reg*) (node + 8));
    reg y = _mm256_load_si256((reg*) (node + 16));
    _mm256_storeu_si256((reg*) (node + 8), y);
    _mm256_storeu_si256((reg*) (node + 16), x);
    permute16(node);
    permute16(node + 16);
}

unsigned permuted_rank32(reg x, int *node) {
    reg a = _mm256_load_si256((reg*) node);
    reg b = _mm256_load_si256((reg*) (node + 8));
    reg c = _mm256_load_si256((reg*) (node + 16));
    reg d = _mm256_load_si256((reg*) (node + 24));

    reg ca = _mm256_cmpgt_epi32(a, x);
    reg cb = _mm256_cmpgt_epi32(b, x);
    reg cc = _mm256_cmpgt_epi32(c, x);
    reg cd = _mm256_cmpgt_epi32(d, x);

    reg cab = _mm256_packs_epi32(ca, cb);
    reg ccd = _mm256_packs_epi32(cc, cd);
    reg cabcd = _mm256_packs_epi16(cab, ccd);
    unsigned mask = _mm256_movemask_epi8(cabcd);

    return __tzcnt_u32(mask);
}
```

```c++
unsigned rank32(reg x, int *node) {
    unsigned mask = cmp(x, node)
                  | (cmp(x, node + 8) << 8)
                  | (cmp(x, node + 16) << 16)
                  | (cmp(x, node + 24) << 24);
```

就是这样。这个实现甚至应该能胜过高性能数据库中使用的[最先进的索引](http://kaldewey.com/pubs/FAST__SIGMOD10.pdf)，不过这主要是因为真实数据库中的数据结构必须支持快速更新，而我们不需要。

问题还有更多维度。

-->

为了尽量减少查询期间的内存访问次数，我们可以增大块大小。要在 32 元素的节点（跨越两个缓存行、四个 AVX2 寄存器）中找到局部下界，我们可以使用一个[类似的技巧](https://github.com/sslotin/amh-code/blob/a74495a2c19dddc697f94221629c38fee09fa5ee/binsearch/bplus32.cc#L94)，用两条 `packs_epi32` 和一条 `packs_epi16` 来合并掩码。

我们还可以通过控制树的每一层在缓存层次结构中的存放位置来更有效地利用缓存。具体做法是在查询期间把节点预取到[特定层级](/hpc/cpu-cache/prefetching/#software-prefetching)，并使用[非临时读取](/hpc/cpu-cache/bandwidth/#bypassing-the-cache)。

我实现了这些优化的两个版本：一个使用大小为 32 的块，另一个让最后一次读取使用非临时访问。它们并没有提高吞吐量：

![](../img/search-bplus-other.svg)

……但它们确实降低了延迟：

![](../img/search-latency-bplus.svg)

以下是我尚未成功实现、但认为非常有前景的想法：

- 让块大小不均匀。这样做的动机是：多出一个 32 元素层所造成的减速，要小于多出两个独立层所造成的减速。此外，根节点常常没有存满，所以有时它或许应该只有 8 个键，甚至只有 1 个键。为给定数组大小选择最优的层配置，应该能消除相对加速图中的尖峰，使它看起来更像其上包络。
  
  我知道可以用代码生成做到这一点，但我选择了一种通用方案，尝试用现代 C++ 提供的手段来[实现](
https://github.com/sslotin/amh-code/blob/main/binsearch/bplus-adaptive.cc) 它，但编译器无法以这种方式生成最优代码。
- 把节点与它的一代或两代后代分到一组（约 300 个节点 / 约 5000 个键），让它们在内存中彼此靠近——这正是 [FAST](http://kaldewey.com/pubs/FAST__SIGMOD10.pdf) 所称的层次化分块的精神。这样做可以减轻 TLB 缺失的严重程度，还可能改善延迟，因为内存控制器或许会提前保持 [RAM 行缓冲区](/hpc/cpu-cache/aos-soa/#ram-specific-timings)打开，以预判局部读取。
- 可选地在某些特定层上使用预取。除了有 $\frac{1}{17}$ 的概率正好取到我们需要的节点之外，如果数据总线不忙，硬件预取器还可能顺便帮我们取到它的一些邻居。它也会带来与分块相同的 TLB 和行缓冲区效果。

其他可能的小优化包括：

- 把最后一层的节点也做置换——前提是我们只需要索引而不需要值。
- 把各层的存储顺序反过来，改为从左到右，这样前几层就会位于同一个页面上。
- 用汇编写整个实现，因为编译器似乎在指针运算上有些吃力。
- 用[混合](/hpc/simd/masking)代替 `packs`：可以对节点键做奇偶洗牌（`[1 3 5 7] [2 4 6 8]`），与搜索键比较，然后把第一个寄存器掩码的低 16 位与第二个寄存器的高 16 位混合起来。混合在许多架构上略快一些；而且交替使用打包和混合可能有帮助，因为它们使用不同的端口子集。（感谢 HackerNews 上的 Const-me [提出](https://news.ycombinator.com/item?id=30381912)这一点。）
- 用 [popcount](/hpc/simd/shuffling/#shuffles-and-popcount) 代替 `tzcnt`：索引 `i` 等于小于 `x` 的键的数量，所以我们可以把 `x` 与所有键比较，按任意方式合并向量掩码，调用 `maskmov`，然后用 `popcnt` 计算置位的位数。这样一来，键不需要按任何特定顺序存储，我们就能跳过置换步骤，并且也可以把这一过程用在最后一层上。
- 把第 $i$ 个键定义为第 $i$ 个孩子子树中的*最大*键，而不是第 $(i + 1)$ 个孩子子树中的*最小*键。这不会改变正确性，但可以保证结果存储在最后访问的节点中（而不是下一个相邻节点的第一个元素中），从而让我们读取稍少的缓存行。   

注意，当前实现是针对 AVX2 的，若要适配其他平台可能需要一些不小的改动。把它移植到支持 AVX-512 的 Intel CPU 和支持 128 位 NEON 的 Arm CPU 上会很有意思，不过可能需要一些[技巧](https://github.com/WebAssembly/simd/issues/131)才能实现。

<!--

移动设备和一些较旧的 CPU 只有 128 位宽的寄存器，而一些高端 CPU 拥有 512 位寄存器。此外，有些计算机的缓存行大小也不相同。NEON 可能需要一些[技巧](https://github.com/WebAssembly/simd/issues/131)

-->

如果把这些优化都实现出来，我不会惊讶于能在某些平台上再获得 10-30% 的提升，并在大数组上比 `std::lower_bound` 快 10 倍以上。

### 作为动态树 {#as-a-dynamic-tree}

与 `std::set` 以及其他基于指针的树相比，比较结果甚至更加有利。在我们的基准测试中，我们加入相同的元素（不测量加入它们所花的时间），并使用相同的下界查询，S+ tree 最多快 30 倍： 

![](../img/search-set-relative.svg)

这表明，我们或许也可以用这种方法大幅改进*动态*搜索树。

为了验证这个假设，我给每个节点添加了一个包含 17 个索引的数组，用来指向其各孩子应该位于的位置，并用这个数组代替通常的隐式编号来沿树下降。这个数组与树是分开的，没有对齐，甚至不在大页上——我们唯一做的优化是预取一个节点的第一个和最后一个指针。

我还把 [Abseil 的 B 树](https://abseil.io/blog/20190812-btree)加入了比较，它是我所知道的唯一被广泛使用的 B 树实现。它的表现只比 `std::lower_bound` 稍好一点，而带指针的 S+ tree 在大数组上约快 15 倍：

<!--

我接下来的优先事项是把它适配到线段树（这个我知道怎么做）和 B 树（这个我不太清楚怎么做）。但与 `std::set` 的比较暗示，最多可能有 30 倍的改进：

`absl::btree_set`——我所知道的唯一被广泛使用的 B 树实现——只比二分查找稍快一点。

-->

![](../img/search-set-relative-all.svg)

当然，这种比较并不公平，因为实现动态搜索树是一个维度更高的问题。

我们还需要实现更新操作，它不会那么高效，而且我们还需要为它牺牲扇出因子。但看起来仍然有可能实现一个快 10-20 倍的 `std::set` 和一个快 3-5 倍的 `absl::btree_set`，这取决于你如何定义“更快”——这也是我们接下来会[尝试去做](../b-tree)的事情之一。


<!--

约 15 倍的改进绝对值得——而且内存开销并不大，因为我们只需要为内部节点存储指针（实际上是索引）。它可能更高，因为我们需要读取两个独立的内存块；也可能更低，因为我们需要以某种方式处理更新。无论如何，这都会是一个有趣的优化问题。

不过这主要是因为真实数据库中的数据结构必须支持快速更新，而我们不需要。

问题还有更多维度。

-->

### 致谢 {#acknowledgements}

我采用的那个对 16 个元素做置换再搜索的技巧，来自 Cory Nelson 的这篇 [StackOverflow 回答](https://stackoverflow.com/questions/20616605/using-simd-avx-sse-for-tree-traversal)。

<!--

我从博客上盗用了一些图片，现在已经找不到原图了。

-->


