---
title: 内存分页
weight: 12
---

[再一次](../associativity)考察这个跨步递增循环：

```cpp
const int N = (1 << 13);
int a[D * N];

for (int i = 0; i < D * N; i += D)
    a[i] += 1;
```

我们改变步长 $D$，并按比例增大数组，使迭代总次数 $N$ 保持不变。由于内存访问的总次数也保持不变，对所有的 $D \geq 16$，我们应当恰好获取 $N$ 个缓存行——准确地说，是 $64 \cdot N = 2^6 \cdot 2^{13} = 2^{19}$ 字节。无论步长多大，这都恰好能装进 L2 缓存，因此吞吐量曲线应当看起来很平坦。

这一次，我们考虑更大的 $D$ 取值范围，最大到 1024。从 256 左右开始，曲线明显不再平坦：

![](../img/strides.svg)

这个异常同样要归因于缓存系统，不过标准的 L1-L3 数据缓存与此无关。问题出在[虚拟内存](/hpc/external-memory/virtual)，具体来说是*转译后备缓冲区*（TLB），它是一个负责取回虚拟内存页物理地址的缓存。

在[我的 CPU](https://en.wikichip.org/wiki/amd/microarchitectures/zen_2) 上有两级 TLB：

- L1 TLB 有 64 个条目；如果页大小为 4K，那么它无需访问 L2 TLB 就能处理 $64 \times 4K = 512K$ 的活跃内存。
- L2 TLB 有 2048 个条目，它无需访问页表就能处理 $2048 \times 4K = 8M$ 的内存。

当 $D$ 等于 256 时会分配多少内存？你猜对了：$8K \times 256 \times 4B = 8M$，恰好是 L2 TLB 能处理的上限。当 $D$ 大于这个值时，一些请求开始被重定向到主内存中的页表，页表的延迟很大、吞吐量非常有限，从而成为整个计算的瓶颈。

### 改变页大小 {#changing-page-size}

那 8MB 没有降速的内存看起来是一个极其严格的限制。虽然我们无法通过改变硬件特性来解除这一限制，但我们*可以*增大页大小，这反过来会减轻对 TLB 容量的压力。

现代操作系统允许我们全局设置页大小，也可针对单个分配设置页大小。CPU 只支持一组有限的页大小——例如我的 CPU 可以使用 4K 或 2M 的页。另一种典型的页大小是 1G——它通常只与拥有数百 GB 内存的服务器级硬件相关。任何大于默认 4K 的页，在 Linux 上称为*大页*（huge pages），在 Windows 上称为*大页*（large pages）。

在 Linux 上，有一个特殊的系统文件用来控制大页的分配。下面介绍如何让内核在每次分配时都为你提供大页：

```bash
$ echo always > /sys/kernel/mm/transparent_hugepage/enabled
```

像这样全局启用大页并不总是好主意，因为它降低了内存粒度，提高了进程消耗的最小内存量——而且某些环境的进程数比可用的空闲内存兆字节数还多。因此，除了 `always` 和 `never` 之外，该文件中还有第三个选项：

```bash
$ cat /sys/kernel/mm/transparent_hugepage/enabled
always [madvise] never
```

`madvise` 是一个特殊的系统调用，它让程序可以建议内核是否使用大页，从而可用于按需分配大页。如果它已启用，你可以在 C++ 中这样使用：

```c++
#include <sys/mman.h>

void *ptr = std::aligned_alloc(page_size, array_size);
madvise(ptr, array_size, MADV_HUGEPAGE);
```

只有当内存区域具有相应的对齐时，你才能请求使用大页来分配它。

Windows 有类似的功能。它的内存 API 将这两个函数合二为一：

```c++
#include "memoryapi.h"

void *ptr = VirtualAlloc(NULL, array_size,
                         MEM_RESERVE | MEM_COMMIT | MEM_LARGE_PAGES, PAGE_READWRITE);
```

在这两种情况下，`array_size` 都应为 `page_size` 的整数倍。

### 大页的影响 {#impact-of-huge-pages}

这两种分配大页的方式都会立即让曲线变平：

![](../img/strides-hugepages.svg)

对于放不进 L2 缓存的数组，启用大页还能将[延迟](../latency)降低最多 10-15%：

![](../img/permutation-hugepages.svg)

一般而言，当你有任何形式的稀疏读取时，启用大页是个好主意，因为它们通常会略微改善性能，并且（[几乎](../aos-soa)）从不会损害性能。

话虽如此，如果可能的话，你不应该依赖大页，因为它们由于硬件或计算环境的限制而并不总是可用。还有[许多](../cache-lines)[其他](../prefetching)[原因](../aos-soa)说明为什么在空间上对数据访问进行分组可能有益，而这样做会自动解决分页问题。

<!--


virtually located, physically tagged

Actually, TLB misses may stall memory reads for the same reason. The TLB cache is called "lookaside" because the lookup can happen independently from normal data cache lookups. L1 and L2 caches on the other side are private to the core, and so they can store virtual addresses and be queried concurrently with TLB — after fetching a cache line, its tag is used to restore the physical address, which is then checked against the concurrently fetched TLB entry. This trick does not work for shared memory however, because their bandwidth is limited, and dispatching read queries there for no reason is not a good idea in general. So we can observe a similar effect in L3 and RAM reads when the page does not fit L1 TLB and L2 TLB respectively.

For sparse reads, it often makes sense to increase page size, which improves the latency.

Typical size of a page is 4KB, but it can be up to 1G or so for large databases, but enabling it by default is not a good idea as scenarios when we have a VPS with 256M or RAM and more than 256 processes are not uncommon.

Typical page sizes are 4K, 2M and 1G (e.g., allowing for 256K, 128M, 64G memory regions to be stored in a 64-entry L1 TLB respectively).


- There are other types of cache inside CPUs that are used for things other than data. The most important for us are *instruction cache* (I-cache), which is used to speed up the fetching of machine code from memory, and *translation lookaside buffer* (TLB), which is used to store physical locations of virtual memory pages, which is instrumental to the efficiency of virtual memory.

You can fetch this information for your architecture with `cpuid` command.

-->

