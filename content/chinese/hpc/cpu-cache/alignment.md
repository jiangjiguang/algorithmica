---
title: 对齐与打包
weight: 8
---

内存被划分为 64B 的[缓存行](../cache-lines)，这使得处理跨越缓存行边界的数据字变得困难。当你需要读取某种基本类型（例如 32 位整数）时，你真正希望它位于单个缓存行内——这一方面是因为读取两个缓存行需要更多内存带宽，另一方面是因为在硬件中把结果拼接起来需要消耗宝贵的晶体管资源。

这一特性极大地影响了算法设计，以及编译器如何选择数据结构的存储布局。

### 对齐分配 {#aligned-allocation}

默认情况下，当你分配某种基本类型的数组时，可以保证所有元素的地址都是其大小的整数倍，从而确保每个元素只跨越一个缓存行。例如，`int` 数组的第一个元素以及之后每个元素的地址都保证是 4 字节（`sizeof int`）的整数倍。

有时，你需要确保这一最低对齐要求更高。例如，许多 [SIMD](/hpc/simd) 应用以 32 字节为单位读写数据，而这些 32 字节是否属于同一个缓存行[对性能至关重要](/hpc/simd/moving)。在这种情况下，可以在定义静态数组变量时使用 `alignas` 说明符：

```c++
alignas(32) float a[n];
```

要动态分配按内存对齐的数组，可以使用 `std::aligned_alloc`；它接收对齐值和以字节为单位的数组大小，并返回指向所分配内存的指针——就像 `new` 运算符那样：

```c++
void *a = std::aligned_alloc(32, 4 * n);
```

你还可以把内存对齐到[比缓存行更大的大小](../paging)。唯一的限制是，大小参数必须是对齐值的整数倍。

定义 `struct` 时也可以使用 `alignas` 说明符：

```c++
struct alignas(64) Data {
    // ...
};
```

每当分配一个 `Data` 实例时，它都会位于某个缓存行的起始处。缺点是该结构的有效大小会被向上取整到最接近的 64 字节倍数。必须这样做，这样例如在分配 `Data` 数组时，就不只是第一个元素能正确对齐。

### 结构体对齐 {#structure-alignment}

当我们需要分配一组非一致元素时，问题会变得更加复杂，结构体就是这种情况。为了尽量把 `struct` 的成员排布得让每个成员都落在一个缓存行内，不能靠玩俄罗斯方块式的重排——因为结构体本身并不一定被放在缓存行的起始处——所以大多数 C/C++ 编译器也依赖内存对齐机制。

结构体对齐同样确保其所有基本类型成员（`char`、`int`、`float*` 等）的地址都是其大小的整数倍，从而自动保证每个成员只跨越一个缓存行。它通过以下方式实现这一点：

- 如有必要，用数量可变的空白字节对每个结构体成员进行*填充*（padding），以满足下一个成员的对齐要求；
- 将结构体本身的对齐要求设为它所有成员类型对齐要求的最大值，这样当分配该结构体类型的数组，或把它作为另一个结构体的成员类型使用时，其所有基本类型的对齐要求都能得到满足。

为了更好地理解，考虑下面这个玩具示例：

```cpp
struct Data {
    char a;
    short b;
    int c;
    char d;
};
```

如果紧凑存储，这个结构体每个实例总共需要 $1 + 2 + 4 + 1 = 8$ 字节，但即便假设整个结构体按 4 字节（其最大成员 `int`）对齐，也只有 `a` 是合适的，而 `b`、`c` 和 `d` 没有按大小对齐，可能跨越缓存行边界。

为了解决这个问题，编译器会插入一些匿名成员，让每个后续成员都获得正确的最低对齐：

```cpp
struct Data {
    char a;    // 1 byte
    char x[1]; // 1 byte for the following "short" to be aligned on a 2-byte boundary
    short b;   // 2 bytes 
    int c;     // 4 bytes (largest member, setting the alignment of the whole structure)
    char d;    // 1 byte
    char y[3]; // 3 bytes to make total size of the structure 12 bytes (divisible by 4)
};

// sizeof(Data) = 12
// alignof(Data) = alignof(int) = sizeof(int) = 4
```

这可能会浪费一些空间，但能节省大量 CPU 周期。这种权衡总体上是划算的，因此大多数编译器默认启用结构体对齐。

### 优化成员顺序 {#optimizing-member-order}

填充只会插入在尚未对齐的成员之前，或结构体末尾。通过改变结构体中成员的顺序，就可以改变所需的填充字节数以及结构体的总大小。

在前面的例子中，我们可以这样重排结构体成员：

```c++
struct Data {
    int c;
    short b;
    char a;
    char d;
};
```

现在，每个成员都已对齐且不需要任何填充，结构体大小只有 8 字节。一个结构体的大小乃至其性能竟然取决于成员的声明顺序，这看起来有些愚蠢，但这是二进制兼容性所要求的。

根据经验法则，把类型定义按数据类型从大到小排列——除非遇到某些奇怪的、大小不是 2 的幂的类型，例如 [10 字节](/hpc/arithmetic/ieee-754#float-formats) 的 `long double`[^extended]，否则这种贪心算法保证有效。

[^extended]: 80 位的 `long double` *至少* 占用 10 字节，但具体格式由编译器决定——例如，它可能将其填充到 12 或 16 字节，以尽量减少对齐问题（64 位 GCC 和 Clang 默认使用 16 字节；你可以通过指定 `-mlong-double-64/80/128` 或 `-m96/128bit-long-double` [选项](https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html) 来覆盖这一行为）。

<!--

For example, if members are sorted by descending alignment requirements a minimal amount of padding is required. The minimal amount of padding required is always less than the largest alignment in the structure. Computing the maximum amount of padding required is more complicated, but is always less than the sum of the alignment requirements for all members minus twice the sum of the alignment requirements for the least aligned half of the structure members.


```c++
struct NodeF {
    int* i1;
    bool b1;
    int* i2;
    bool b2;
    int* i3;
    bool b3;
    int* i4;
    bool b4;
    int* i5;
    bool b5;
};
```

12x8 = 80 bytes.

```c++
struct NodeG {
    int* i1;
    int* i2;
    int* i3;
    int* i4;
    int* i5;
    bool b1;
    bool b2;
    bool b3;
    bool b4;
    bool b5;
};
```

-->

### 结构体打包 {#structure-packing}

如果你清楚自己在做什么，可以禁用结构体填充，把数据尽可能紧凑地打包。

你必须明确要求编译器这样做，因为这种功能尚不属于 C 或 C++ 标准。在 GCC 和 Clang 中，可以通过 `packed` 属性实现：

```cpp
struct __attribute__ ((packed)) Data {
    long long a;
    bool b;
};
```

这使得 `Data` 的实例只占 9 字节，而不是对齐所需的 16 字节，代价是读取其元素时可能需要获取两个缓存行。

### 位字段 {#bit-fields}

你还可以把打包与*位字段*（bit field）结合使用，后者允许你以位为单位显式指定成员的大小：

```cpp
struct __attribute__ ((packed)) Data {
    char a;     // 1 byte
    int b : 24; // 3 bytes
};
```

这个结构体在打包时占 4 字节，在填充时占 8 字节。成员所占的位数不必是 8 的倍数，结构体的总大小也不必是。在非整数个字节的情况下，`Data` 数组中相邻元素会被“合并”。它还允许你把宽度设置得超过基础类型，这会起到填充的作用——不过编译器会在此过程中发出警告。

<!-- TODO: verify this -->

这一特性并没有那么普及，因为 CPU 没有 3 字节算术之类的东西，加载时必须做一些低效的逐字节转换：

```cpp
int load(char *p) {
    char x = p[0], y = p[1], z = p[2];
    return (x << 16) + (y << 8) + z;
}
```

当位数不是 8 的整数倍时，开销甚至更大——需要用移位和与掩码来处理。

这个过程可以通过加载一个 4 字节的 `int`，再用掩码丢弃其高位来优化。

```cpp
int load(int *p) {
    int x = *p;
    return x & ((1<<24) - 1);
}
```

编译器通常不会这么做，因为这在技术上是不合法的：那个第 4 字节可能位于你并不拥有的内存页上，因此即使你马上就要丢弃它，操作系统也不会允许你加载它。
