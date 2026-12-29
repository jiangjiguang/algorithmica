# Algorithmica 阅读计划（MILC / AVX-512 面试向）

> 目标：不是“读完这本书”，而是把书里的概念**对回 `pangpang-spark_erfen/MilcTest` 的 AVX-512 二分查找优化**，
> 形成面试里能讲的因果链：数据布局 → 为什么慢 → 怎么改成 SIMD → 效果和边界。
>
> 总投入：约 **8–10 小时**（2–3 个晚上）。只看 `content/english/hpc/`；`content/russian/` 不用看。
> 源文件：`/Users/admin/dcodes/algorithmica`

---

## 0. 读之前的 3 条规则

1. **问题驱动**：每读一节，先写下“它回答我项目里的哪个问题”，读完后用 3 句话说答案。
2. **所有数字都要怀疑**：书里的 benchmark 是作者机器上的结果；你面试时要讲的是**机制**（lane、mask、依赖链、cache），不是背数字。
3. **不翻译整本**：先读英文（可浏览器翻译）；确实要中文，只翻当前要读的几个文件。

---

## 阶段 1 · SIMD（约 2.5h）

目录：`content/english/hpc/simd/`（按书中 weight 的顺序）

- [ ] `_index.md` — SIMD 总览：为什么宽度翻倍能快、AVX-512 是什么
- [ ] `intrinsics.md` — Intrinsics and Vector Types（`__m512i`、lane、mask 类型）
- [ ] `moving.md` — Moving Data（load/store、masked load、对齐）
- [ ] `reduction.md` — Reductions（mask → popcount 的思想铺垫）
- [ ] **`masking.md`** — Masking and Blending ★ 你问的“什么时候用 mask、怎么不用分支”就在这里
- [ ] `shuffling.md` — In-Register Shuffles ★ `vpermi2w` 就属于这一类
- [ ] `auto-vectorization.md` — 扫读即可

**读完要能回答：**

- 什么是 lane？一个 zmm 的 8/16/32/64-bit lane 各多少个？
- `mask` 是“谓词化 / predication”的一种实现；它怎么替代 `if`？
- `mask` 和 `maskz` 的区别（保留旧值 vs 置 0）？
- 为什么 `unpack_3u8u` 里 `_mm512_maskz_loadu_epi8(0xFFFFFF, src)` 正好读 24 字节？
- 为什么两份源（`srcmm0` / `srcmm1`）+ `vpermi2w` 能选任意字节起的 16-bit 窗口？

**写一份 1 页笔记**：`notes/simd.md`（自己建），把 `masking.md` 里的例子和 `_mm512_mask_cmpge_epu32_mask` 联系上。

---

## 阶段 2 · 二分与静态 B 树（约 2.5h）

目录：`content/english/hpc/data-structures/`

- [ ] **`binary-search.md`** — 普通二分为何慢；无分支 / cache-friendly / SIMD 二分
- [ ] **`s-tree.md`** — 静态 B 树 / 隐式 B 树：block + skip pointer（和 MILC 的 129 值块 + `meta_skip` 是同一个思想）
- [ ] `_index.md`（很短，扫一眼）
- [ ] 选读：`b-tree.md`、`segment-trees.md`

**读完要能回答：**

- 为什么“把二分本身 SIMD 化”很难？（`mid` 依赖上一步比较）
- 什么是 “branchless binary search”？它和 MILC 的“窗口扫描 + `popcount`”什么关系？
- cache line / branch / SIMD 三种层面各自怎么改善二分？
- `meta_skip` 为什么相当于一个静态 B 树的跳表？4B + 6B = 10B 的布局调整换来什么？

**输出**：`notes/binary-search.md`，画一张“普通二分 → 无分支 → SIMD 窗口”的对比表。

---

## 阶段 3 · 分支、缓存、测量（约 2h）

### 3.1 Pipelining

`content/english/hpc/pipelining/`

- [ ] **`branching.md`** — 分支预测 & mispredict 代价
- [ ] **`branchless.md`** — 无分支化怎么实现
- [ ] `throughput.md` / `hazards.md` — latency / throughput / 依赖链
- [ ] 其余（`scheduling.md`、`tables.md` 等）可跳过

**能回答**：面试官问“为什么 7 次标量分支换成 1..8 个窗口会快？”——不是比较次数少了（最坏是 8 vs 8），
而是**去掉了数据相关的分支 + 标量 bit 提取，把每次探测变成一次向量比较 + 位计数**。

### 3.2 CPU Cache（选读）

`content/english/hpc/cpu-cache/`

- [ ] `cache-lines.md`、`latency.md`、`bandwidth.md`
- [ ] `prefetching.md`、`pointers.md`（二分是 pointer-chasing 的典型）
- [ ] `alignment.md`、`aos-soa.md`（`meta_skip` 为什么是连续 u32 数组）

### 3.3 Profiling（选读）

`content/english/hpc/profiling/`

- [ ] `benchmarking.md` — micro-benchmark 的正确姿势
- [ ] `mca.md` — 用 `llvm-mca` 静态看吞吐/端口
- [ ] `events.md` — 硬件性能计数器

**这点要注意**：原仓库里**没有可复核的 benchmark 数字**，只有 commit message 说 V4 与 V2 的 micro-benchmark 大体相同。
所以面试时别报加速比，可以说“要测的话我会用这一章的方法”。

---

## 阶段 4 · 输出 & 追问（约 1h）

- [ ] 填好面试速记：`/Users/admin/dcodes/pangpang-spark/二分查找_docs/1-AVX512优化二分查找-面试总结版.md`
- [ ] 用 `notes/` 里的内容，自己口头讲一遍（30 秒 / 90 秒两个版本）
- [ ] 如果还有时间：`arithmetic/bit-hacks.md`（`bextr` / `popcount` 的位运算）、
      `compilation/flags.md`（`-march=skylake-avx512` 的含义）、`architecture/assembly.md`（读反汇编）

---

## 如果时间只有 1 个晚上（最小路径）

1. `simd/masking.md`（30 min）
2. `simd/shuffling.md` 的前半（20 min）
3. `data-structures/binary-search.md`（40 min）
4. `pipelining/branchless.md`（20 min）
5. 回来看你自己的 `utility.h` 和面试总结版（30 min）

---

## 不建议现在读

- `content/russian/`（俄文，也用不到）
- `algorithms/matmul.md`、`number-theory/`、`external-memory/`、`parallel/`——和这次面试无关，先放着
- 不要一开始就整本翻译（整本 130 个 md、约 830KB；SIMD 这一章只有 59KB，优先它）

---

## 本地预览（可选）

```bash
cd /Users/admin/dcodes/algorithmica
brew install hugo               # 如果还没装
git submodule update --init --recursive
hugo server                     # → http://localhost:1313/hpc/simd/
hugo server -D                  # 连 draft 页面（中文翻译的草稿）也显示
```

平时直接读 Markdown 用 VS Code / IDEA 都可以（见 `README.md` 和前面的讨论）。
