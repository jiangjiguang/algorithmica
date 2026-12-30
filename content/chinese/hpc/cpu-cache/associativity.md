---
title: 缓存关联度
weight: 11
---

考虑一个[带步长的递增循环](../cache-lines)，遍历大小为 $N=2^{21}$ 的数组，固定步长为 256：

```cpp
for (int i = 0; i < N; i += 256)
    a[i]++;
```

然后是这个，步长为 257：

```cpp
for (int i = 0; i < N; i += 257)
    a[i]++;
```

哪一个会更快结束？有几点值得考虑：

- 起初，你会认为两者应该没有太大差别，或者第二个循环大约快 $\frac{257}{256}$ 倍，因为它的总迭代次数更少。
- 然后你又想起 256 是一个漂亮的整数，可能与 [SIMD](/hpc/simd) 或内存系统有关，所以也许第一个更快。

但正确答案非常反直觉：第二个循环更快——而且快 10 倍。

这并非只是一个糟糕的步长。对于所有是 2 的大次幂的倍数的索引，性能都会下降：

![数组大小经过归一化，使总迭代次数保持恒定](../img/strides-small.svg)

这里没有任何向量化之类的东西，除了步长之外，两个循环生成的汇编完全相同。这种效应完全来自内存系统，具体来说来自一种称为*缓存关联度*（cache associativity）的特性，它是 CPU 缓存在硬件中实现方式的一个特殊产物。

### 硬件缓存 {#hardware-caches}

当我们从[理论上](/hpc/external-memory)研究内存系统时，讨论过在软件中[实现缓存淘汰策略](/hpc/external-memory/policies/)的不同方式。我们重点关注的一种具体策略是*最近最少使用*（LRU）策略，它简单有效，但仍然需要一些不平凡的数据操作。

在硬件语境下，这种方案称为*全相联缓存*（fully associative cache）：我们有 $M$ 个单元，每个都能存放一条缓存行，该缓存行可以对应总共 $N$ 个内存位置中的任意一个；当发生冲突时，最久未被访问的那条会被逐出，并被新的替换。

![全相联缓存](../img/cache1.png)

全相联缓存的问题在于，实现“在数百万条缓存行中找到最老的一条”这一操作在软件中相当困难，在硬件中则根本不可行。你可以做一个有大约 16 个条目的全相联缓存，但管理几百条缓存行就已经要么代价高得惊人，要么慢得得不偿失。

我们可以退而采用另一种简单得多的方法：把 RAM 中每个 64 字节的块映射到一条它可以占用的缓存行。比如说，如果内存中有 4096 个块，而有 64 条缓存行可供存放，那么每条缓存行在任意时刻存储的是 $\frac{4096}{64} = 64$ 个不同块中某一个的内容。

![直接映射缓存](../img/cache2.png)

直接映射缓存易于实现，除了缓存行的标签（被缓存块的实际内存位置）之外，不需要存储任何与之关联的额外元信息。缺点是条目可能被过快逐出——例如，在两个映射到同一条缓存行的地址之间来回切换时——从而降低缓存整体利用率。

因此，我们选择一种介于直接映射缓存和全相联缓存之间的方案：*组相联缓存*（set-associative cache）。它把地址空间划分为大小相等的组，每组分别作为一个小型的全相联缓存工作。

![组相联缓存（2 路组相联）](../img/cache3.png)

*关联度*就是这些组的大小，换句话说，就是每个数据块可以映射到多少条不同的缓存行。更高的关联度可以更有效地利用缓存，但也会增加成本。

例如，在[我的 CPU](https://en.wikichip.org/wiki/amd/ryzen_7/4700u) 上，L3 缓存是 16 路组相联的，单个核心可用 4MB。这意味着总共有 $\frac{2^{22}}{2^{6}} = 2^{16}$ 条缓存行，它们被分成 $\frac{2^{16}}{16} = 2^{12}$ 组，每组各自作为一个小型全相联缓存，对应 RAM 的 $(\frac{1}{2^{12}})$ 分之一。

大多数其他 CPU 缓存也是组相联的，包括指令缓存和 TLB 等非数据缓存。例外的是只容纳 64 个或更少条目的小型专用缓存——这些通常是全相联的。

### 地址转换 {#address-translation}

还剩一个歧义：缓存行映射究竟是如何完成的。

如果我们在软件中实现组相联缓存，就会计算某个内存块地址的哈希函数，然后将其值用作缓存行索引。在硬件中，我们实际上做不到这一点，因为太慢了：例如，对于 L1 缓存，延迟要求是 4 或 5 个周期，而即使[取模](/hpc/arithmetic/division)也要花大约 10–15 个周期，更不用说更复杂的方法了。

因此，硬件采用一种偷懒的做法。它取出需要访问的内存地址，从低位到高位将其分成三部分：

- *偏移*（offset）——字在 64B 缓存行内的索引（$\log_2 64 = 6$ 位）；
- *索引*（index）——缓存行组的索引（接下来的 $12$ 位，因为 L3 缓存中有 $2^{12}$ 条缓存行）；
- *标签*（tag）——内存地址的其余部分，用于区分存储在各缓存行中的内存块。

换句话说，所有“中间”部分相同的内存地址都映射到同一组。

![一个 64 条目、2 路组相联缓存的地址组成](../img/address.png)

这使得缓存系统更简单、实现成本更低，但也容易受到某些不良访问模式的影响。

### 病态映射 {#pathological-mappings}

那么，我们刚才说到哪儿了？哦，对：步长为 256 的迭代为何会造成如此严重的性能下降。

当我们每次跳过 256 个整数时，指针总是增加 $1024 = 2^{10}$，最后 10 位保持不变。由于缓存系统用低 6 位作为偏移、接下来的 12 位作为缓存行索引，我们在 L3 缓存中实际上只使用了 $2^{12 - (10 - 6)} = 2^8$ 个不同的组，而不是 $2^{12}$ 个，这相当于把 L3 缓存缩小了 $2^4 = 16$ 倍。数组不再能装进 L3 缓存（$N=2^{21}$），并溢出到慢一个数量级左右的 RAM 中，从而导致性能下降。

<!--

TODO: Implement this in software:

Inside these sets, cache operates simply as LRU. Instead of storing time, you just store counters: the later an element was accessed, the lower its counter is. In hardware, you need to maintain $n$ counters of $\log_2 n$ bits each. When a cell is accessed, its counter becomes $(n-1)$ (maximum possible), and the others that are larger need to be decremented by one. Then to kick out an element you need to find the counter with zero and replace it, and then decrement everyone else's counters.

Simply speaking, the CPU just maintains these cells containing data, and when reading any cell from the main memory the CPU first looks it up in the cache, and if it contains the data, it reads it and otherwise goes to a higher cache level until it reaches main memory. Simple and beautiful.

along with a "tag" information which helps identify which block it is

-->

由缓存关联度效应引起的性能问题在算法中出现的频率相当高，原因有很多——程序员就是喜欢用 2 的幂来索引数组：

- 如果最后一维是 2 的幂，多维数组访问的地址计算会更容易，因为只需要一次二进制移位而不是乘法。
- 对 2 的幂取模更容易，因为只需一次按位 `and` 就能完成。
- 在分治算法中使用大小为 2 的幂的问题规模既方便，往往甚至必要。
- 2 的幂是最小的整数底数，因此在基准测试内存受限算法时，使用递增的 2 的幂序列作为问题规模是一种流行选择。
- 另外，更自然的 10 的幂按传递性也能被略低一些的 2 的幂整除。

这尤其常见于使用固定内存布局的隐式数据结构。例如，在大小为 $2^{20}$ 的数组上进行[二分查找](/hpc/data-structures/binary-search)每次查询约需 360ns，而在大小为 $(2^{20} + 123)$ 的数组上搜索约需 300ns。当数组大小是某个大 2 的幂的倍数时，“最热”元素——也就是我们大概在前十几轮迭代中就会请求的那些元素——的索引也会被某些大的 2 的幂整除，并映射到同一缓存行，彼此相互逐出，导致约 20% 的性能下降。

幸运的是，这类问题更多是个别异常而不是严重问题。解决方案通常很简单：避免以 2 的幂为步长迭代，把多维数组的最后一维改成稍有不同的尺寸，或用其他方法在内存布局中插入“空洞”，或者在数组索引和数据的实际存储位置之间构造某种看似随机的双射。

<!-- seemingly random bijection, link to segment tree, to binary search -->
