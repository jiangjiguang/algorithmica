---
title: RAM 与 CPU 缓存
weight: 9
---

在[上一章](../external-memory)中，我们从理论角度研究了计算机内存，使用[外部内存模型](../external-memory/model)来估算受内存限制算法的性能。

虽然外部内存模型对于涉及 HDD 和网络存储的计算或多或少是准确的——在这些场景中，对内存中的值进行算术运算的开销与外部 I/O 操作相比可以忽略不计——但对于缓存层次结构中更低的层级，它就过于不精确了，因为这些操作的开销变得可以相提并论。

为了对内存内算法进行更细粒度的优化，我们必须开始考虑 CPU 缓存系统的许多具体细节。而且，我们不会去研读大量枯燥的 Intel 文档（其中尽是干巴巴的规格和理论上可达到的极限），而是通过运行大量小型基准测试程序，用类似实际代码中常见访问模式的模式，来实验性地估计这些参数。


<!--

在这个层级上，我们既不能再简单地忽略所有算术运算，也不能忽略所有内存操作。为了对现实程序进行更细粒度的优化，我们需要知道真实系统上、以真实单位（周期和纳秒）计量的内存访问开销，以及 RAM 和 CPU 缓存系统的许多其他复杂细节。

-->

### 实验设置 {#experimental-setup}

和之前一样，我将在 Ryzen 7 4700U 上运行所有实验，这是一颗“Zen 2” CPU，其主要缓存相关规格如下：

- 8 个物理核心（无超线程），主频 2GHz（加速模式下 4.1GHz——[我们会将其禁用](/hpc/profiling/noise)）；
- 256K 的 8 路组相联 L1 数据缓存，或每核 32K；
- 4M 的 8 路组相联 L2 缓存，或每核 512K；
- 8M 的 16 路组相联 L3 缓存，在 8 个核心之间[共享](sharing)；
- 16GB（2x8G）DDR4 RAM @ 2667MHz。

你可以通过在 Linux 上运行 `dmidecode -t cache` 或 `lshw -class memory`，或者在 Windows 上安装 [CPU-Z](https://en.wikipedia.org/wiki/CPU-Z)，来与自己的硬件进行比较。你还可以在 [WikiChip](https://en.wikichip.org/wiki/amd/ryzen_7/4700u) 和 [7-CPU](https://www.7-cpu.com/cpu/Zen2.html) 上找到关于该 CPU 的更多细节。并非所有结论都能推广到现存的所有 CPU 平台。

<!--

尽管 CPU 在加速模式下可以运行在 4.1GHz，但我们将大部分实验放在 2GHz 下进行以减少噪声——所以请记住，在现实应用中，这些数字可能要乘以 2。

-->

由于[阻止编译器优化掉未使用的值](/hpc/profiling/noise/)存在困难，本文中的代码片段为了叙述方便做了轻微简化。如果你想自己复现，请查看[代码仓库](https://github.com/sslotin/amh-code/tree/main/cpu-cache)。

### 致谢 {#acknowledgements}

本章的灵感来自 Igor Ostrovsky 的“[Gallery of Processor Cache Effects](http://igoro.com/archive/gallery-of-processor-cache-effects/)”以及 Ulrich Drepper 的“[What Every Programmer Should Know About Memory](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf)”，这两篇都是很好的配套读物。

<!--

### 回顾：CPU 缓存 {#recall-cpu-caches}

如果你是从 Google 直接跳到这一页的，或者只是忘了[我们一直在做什么](../)，下面是关于 CPU 中内存操作如何工作的简要总结：

最后几点可能有点含糊，但别担心：随着我们做实验并在实践中演示，它们会变得清晰。

## 总结与经验教训 {#summary-and-lessons-learned}

排除 TLB 后，我们的实验得出以下结论：

| 类型 | 大小 | 延迟 | 带宽 |
|:-----|:-----|---------|-----------|
| L1   | 32K  | 2ns     | $\infty$  |
| L2   | 512K | 10ns    | 50G/s     |
| L3   | 4M   | 50ns    | 35G/s     |
| RAM  | GB   | 100ns   | 8G/s      |

关于 Zen 2 有更详尽的[测量结果](https://www.7-cpu.com/cpu/Zen2.html)。

我们可以从实验中得到宝贵的经验。受内存限制的算法有两类：循环或数据结构。

**受延迟限制。** 对于算法设计而言，更重要的特性是**带宽–延迟积**，它基本上告诉你在等待第一个缓存行时，在不排队的情况下可以请求多少个缓存行。在大多数系统上这个值大约在 5 或更多。CPU 可以检测简单的模式，例如向前或向后的线性迭代。

**受带宽限制。** 我们在上一节开头提到，用哪种算法来确定缓存驱逐并不重要。在大多数实际情况下，确实如此。

但在某些情况下，细节开始变得重要。在组相联缓存中，当我们只处理那些都映射到同一个缓存行的数据单元时，可能会出现问题。什么情况下会这样？当我们考虑的内存位置对某个 2 的大幂取模都得到相同的余数时。

不幸的是，这种情况相当常见，因为我们程序员喜欢在算法和数据结构中使用 2 的幂。

幸运的是，这很容易解决：不要使用 2 的幂。不一定是对算法，但至少对内存布局而言。

Rafael Saavedra 和 Alan Smith 的一篇更基础的[学术论文](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1993/CSD-93-767.pdf)。

-->
