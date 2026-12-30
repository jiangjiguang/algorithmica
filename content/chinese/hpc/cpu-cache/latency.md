---
title: 内存延迟
weight: 2
---

尽管[带宽](../bandwidth)是一个更复杂的概念，但它比延迟更容易观察和测量：你只需执行一长串独立的读或写请求，拥有预先访问权的调度器就会重排并重叠这些请求，从而隐藏它们的延迟并最大化总吞吐量。

为了测量*延迟*，我们需要设计一个实验，让 CPU 无法通过预先知道我们将请求哪些内存位置来“作弊”。确保这一点的一种方法是生成一个大小为 $N$ 的随机置换，它对应一个环路，然后反复沿着这个置换走：

```cpp
int p[N], q[N];

// generating a random permutation
iota(p, p + N, 0);
random_shuffle(p, p + N);

// this permutation may contain multiple cycles,
// so instead we use it to construct another permutation with a single cycle
int k = p[N - 1];
for (int i = 0; i < N; i++)
    k = q[k] = p[i];

for (int t = 0; t < K; t++)
    for (int i = 0; i < N; i++)
        k = q[k];
```

与线性迭代相比，以这种方式访问数组的所有元素要*慢得多*——慢好几个数量级。这不仅使 [SIMD](/hpc/simd) 无法使用，还会[使流水线停顿](/hpc/pipelining)，造成大量指令“堵车”，它们都在等待从内存中取回同一个数据。

这种性能反模式被称为*指针追逐*（pointer chasing），它在数据结构中非常常见，尤其是在那些使用大量堆分配对象以及动态类型所需的、指向这些对象的指针的高级语言编写的数据结构中。

![](../img/latency-throughput.svg)

谈到延迟时，用周期或纳秒比用吞吐量单位更有意义，所以我们把这张图换成它的倒数：

![](../img/permutation-latency.svg)

请注意，两张图上的悬崖都不像带宽图那样分明。这是因为即使数组不能完全放进上一层缓存，我们仍然有一定概率命中它。

### 理论延迟 {#theoretical-latency}

更正式地说，如果缓存层次结构中有 $k$ 层，大小分别为 $s_i$、延迟分别为 $l_i$，那么它们的期望延迟不再是等于最慢的访问，而是：

$$
E[L] = \frac{
      s_1 \cdot l_1
    + (s_2 - s_1) \cdot l_2
%    + (s_3 - s_2) \cdot l_3
    + \ldots
    + (N - s_k) \cdot l_{RAM}
    }{N}
$$

如果我们把所有发生在最慢缓存层之前的事情抽象掉，可以把公式简化为：

$$
E[L] = \frac{N \cdot l_{last} - C}{N} = l_{last} - \frac{C}{N}
$$

随着 $N$ 增大，期望延迟会慢慢逼近 $l_{last}$；如果你眯着眼看，吞吐量（延迟的倒数）的图大致看起来像是几条经过平移和缩放的双曲线组成的：

$$
\begin{aligned}
E[L]^{-1} &= \frac{1}{l_{last} - \frac{C}{N}}
\\        &= \frac{N}{N \cdot l_{last} - C}
\\        &= \frac{1}{l_{last}} \cdot \frac{N + \frac{C}{l_{last}} - \frac{C}{l_{last}}}{N - \frac{C}{l_{last}}}
\\        &= \frac{1}{l_{last}} \cdot \left(\frac{1}{N \cdot \frac{l_{last}}{C} - 1} + 1\right)
\\        &= \frac{1}{k \cdot (x - x_0)} + y_0
\end{aligned}
$$

要得到实际的延迟数字，我们可以反复套用第一个公式，先推导出 $l_1$，再推导 $l_2$，依此类推。或者直接看悬崖前的值——它们应该在真实延迟的 10-15% 以内。

还有更直接的测量延迟的方法，包括使用[非临时读取](../bandwidth)，但这个基准测试更能代表实际的访问模式。

<!--

E[L] \approx \frac{s_{k} \cdot l_{k} + (N - s_k) \cdot l_{k+1}}{N}
= l_{k+1} - \frac{s_k \cdot (l_{k+1} - l_k)}{N} 

-->

### 频率缩放 {#frequency-scaling}

与带宽类似，所有 CPU 缓存的延迟都与其时钟频率成比例缩放，而 RAM 则不然。如果我们通过开启睿频来改变频率，也能观察到这种差异。

![](../img/permutation-boost.svg)

如果我们把它画成相对加速比，这张图就开始更有意义了。

![](../img/permutation-boost-speedup.svg)

你可能会预期：对于能完全放进 CPU 缓存的数组大小，速度提升 2 倍；而对于存储在 RAM 中的数组，则大致相同。但实际情况并非完全如此：即使在低频运行下，RAM 访问也有一个小的、固定延迟的额外开销。这是因为 CPU 在把读请求发送到主内存之前，必须先检查自己的缓存——以便为其他可能需要它的进程节省 RAM 带宽。

内存延迟还会受到[虚拟内存实现](../paging)和 [RAM 特定时序](../mlp)的某些细节的轻微影响，我们将在后面讨论。
