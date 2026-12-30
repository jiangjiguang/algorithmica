---
title: 预取
weight: 6
---

利用内存硬件中可用的[免费并发](../mlp)，如果可以预测接下来很可能被访问的数据的位置，那么*预取*（prefetch）这些数据会很有好处。当流水线中不存在[数据冒险或控制冒险](/hpc/pipelining/hazards)，CPU 能够直接跑到指令流前面并乱序执行内存操作时，这一点很容易做到。

但有时，内存位置并不出现在指令流中，却仍然能以很高的概率被预测出来。在这些情况下，可以通过其他方式对它们进行预取：

- 显式地：单独读取下一个数据字，或者同一缓存行中的任意字节，从而把它提升到缓存层级中。
- 隐式地：利用线性遍历这类简单的访问模式，内存硬件可以检测到这些模式并自动开始预取。

隐藏内存延迟对于获得性能至关重要，因此本节我们将探讨预取技术。

### 硬件预取 {#hardware-prefetching}

让我们修改[指针追逐](../latency)基准测试，以展示硬件预取的效果。现在，我们生成置换的方式使得 CPU 在遍历该置换时会请求连续的缓存行，但访问缓存行内部的元素时仍然是随机顺序：

```cpp
int p[15], q[N];

iota(p, p + 15, 1);

for (int i = 0; i + 16 < N; i += 16) {
    random_shuffle(p, p + 15);
    int k = i;
    for (int j = 0; j < 15; j++)
        k = q[k] = i + p[j];
    q[k] = i + 16;
}
```

没有必要再画图了，因为它会是一条平线：无论数组多大，延迟都是 3ns。尽管指令调度器仍然无法判断我们接下来要取什么，但内存预取器只需观察内存访问就能检测到这一模式，并提前开始加载下一个缓存行，从而缓解延迟。

对于大多数用例来说，硬件预取已经足够聪明，但它只能检测简单的模式。你可以并行地（可能带着小到中等的步长）对多个数组做正向和反向遍历，但也就仅此而已。对于更复杂的情况，预取器无法弄清楚发生了什么，就需要我们自己来帮忙。

### 软件预取 {#software-prefetching}

软件预取最简单的方式，是用 `mov` 或任何其他内存指令去加载缓存行中的任意一个字节，但 CPU 有一条单独的 `prefetch` 指令，它可以把一个缓存行提升到缓存中，而不对其做任何处理。这条指令不属于 C 或 C++ 标准，但大多数编译器都以 `__builtin_prefetch` 内建函数的形式提供了它：

```c++
__builtin_prefetch(&a[k]);
```

很难想出一个*简单的*例子来说明它什么时候有用。为了让指针追逐基准测试从软件预取中受益，我们需要构造一个置换：它同时要能遍历整个数组、无法被硬件预取器预测，并且下一个地址很容易计算。

幸运的是，[线性同余生成器](https://en.wikipedia.org/wiki/Linear_congruential_generator)具有这样的性质：如果模数 $n$ 是质数，那么生成器的周期就恰好是 $n$。因此，只要使用以当前索引为状态的 LCG 生成的置换，我们就能得到所需的全部性质：

```cpp
const int n = find_prime(N); // largest prime not exceeding N

for (int i = 0; i < n; i++)
    q[i] = (2 * i + 1) % n;
```

运行它时，性能与普通的随机置换相当。但现在我们有了向前窥视的能力：

```cpp
int k = 0;

for (int t = 0; t < K; t++) {
    for (int i = 0; i < n; i++) {
        __builtin_prefetch(&q[(2 * k + 1) % n]);
        k = q[k];
    }
}
```

计算下一个地址会有一些额外开销，但对于足够大的数组，它几乎快了一倍：

![](../img/sw-prefetch.svg)

有趣的是，我们可以利用 LCG 函数中的这个模式，一次预取不止一个元素：

$$
\begin{aligned}
   f(x)   &= 2 \cdot x + 1
\\ f^2(x) &= 4 \cdot x + 2 + 1
\\ f^3(x) &= 8 \cdot x + 4 + 2 + 1
\\ &\ldots
\\ f^k(x) &= 2^k \cdot x + (2^k - 1)
\end{aligned}
$$

因此，要提前加载第 `D` 个元素，可以这样做：

```cpp
__builtin_prefetch(&q[((1 << D) * k + (1 << D) - 1) % n]);
```

如果我们在每次迭代中都执行这个请求，那么平均而言我们会同时提前预取 `D` 个元素，吞吐量将提高到原来的 `D` 倍。忽略 `D` 过大时整数溢出之类的问题，我们可以把平均延迟任意地降低到接近计算下一个索引的开销（在这个例子中，该开销主要由[取模运算](/hpc/arithmetic/division)主导）。

![](../img/sw-prefetch-others.svg)

请注意，这是一个刻意构造的例子；实际上，当你试图把软件预取插入真实程序时，失败的情况往往比成功的更多。这主要是因为你需要额外发出一条内存指令，而它可能与其他指令争抢资源。与此同时，硬件预取则是 100% 无害的，因为它只在内存总线和缓存总线空闲时才会启用。

在做软件预取时，你还可以指定数据需要被带到哪一级缓存——当你并不确定是否会用到这份数据、又不想把 L1 缓存里已有的内容挤出去时，这会很有用。你可以使用 `_mm_prefetch` 内建函数，它把整数作为第二个参数来指定缓存级别。与[非临时加载和存储](../bandwidth#bypassing-the-cache)结合使用时，这一点很有用。

<!--

In the bandwidth benchmark, we iterated over array and fetched its elements. Although separately each memory read in that case is not different from the fetch in pointer chasing, they run much faster because they can are overlapped: and in fact, CPU issues read requests in advance without waiting for the old ones to complete, so that the results come about the same time as the CPU needs them.

Apart from having a very large pipeline and using the fact that scheduler can look ahead in it, modern memory controllers can detect simple patterns such as iterating backwards, forwards, including using constant small-ish strides.

### Speculative Execution

In fact, this sometimes works even when we are not sure which instruction is going to be executed next due to [speculative execution]. Consider the following example:

```cpp
bool cond = some_long_memory_operation();

if (cond)
    do_this_fast_operation();
else
    do_that_fast_operation();
```

What most modern CPUs do is they start evaluating one (most likely) branch without waiting for the condition to be computed. If they are right, then you will progress faster, and if they are wrong, the worst thing will happen is they discard some useless computation. This includes memory operations too, including cache system — because, well, we wait for a hundred cycles anyway, why not evaluate at least one of the branches ahead of time. By the way, this is what Meltdown was all about.

-->
