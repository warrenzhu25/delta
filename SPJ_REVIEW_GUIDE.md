# Delta Lake Storage-Partitioned Join (SPJ) — 零基础全量评审指南 / Zero-Background PR Review Guide

> 本指南采用**中英对照**编写，假设读者**没有任何 Delta Lake 或 Spark 内部源码背景**，从最基础的概念讲起，再逐层剖析全部 9 个 PR 的设计、代码改动、自审记录与测试验证。
>
> This bilingual (Chinese / English) guide assumes **no prior background in Delta Lake or Spark internals**. It starts from first principles, then walks through the architecture, all 9 stacked PRs, self-review findings, and test verification.

---

## 目录 / Table of Contents

0. [零基础背景知识 / Zero-Background Primer](#0-零基础背景知识--zero-background-primer)
1. [9 个 PR 总览与堆叠状态 / Overview & Branch Stack](#1-9-个-pr-总览与堆叠状态--overview--branch-stack)
2. [一次 Join 查询的端到端对比 / End-to-End Walkthrough of One Query](#2-一次-join-查询的端到端对比--end-to-end-walkthrough-of-one-query)
3. [PR #1 深度代码走读 / PR #1 Deep Dive (`spj`)](#3-pr-1-深度代码走读--pr-1-deep-dive-spj)
4. [后续 PR #2–#9 逐层详解 / Stacked PRs #2–#9 Explained](#4-后续-pr-29-逐层详解--stacked-prs-29-explained)
5. [自审记录与测试验证 / Self-Review & Verification](#5-自审记录与测试验证--self-review--verification)
6. [如何启用与本地测试 / How to Enable & Run Tests](#6-如何启用与本地测试--how-to-enable--run-tests)

---

## 0. 零基础背景知识 / Zero-Background Primer

### 0.1 什么是 Delta Lake？/ What is Delta Lake?

- **中文**：
  普通数据湖只是把一堆 **Parquet 数据文件**丢进对象存储（S3 / GCS / HDFS），没有事务、没有版本、读到一半可能读到脏数据。
  **Delta Lake** 在 Parquet 文件旁边加了一个 `_delta_log/` 目录（**事务日志 / Transaction Log**）：
  - 每次写入/删除都会追加一条 JSON 日志，记录新增了哪些文件（**`AddFile`**）、移除了哪些文件（`RemoveFile`）。
  - 每一条 `AddFile` 记录里保存了文件路径、文件大小、**分区值（`partitionValues`）**、行数/最大最小值统计（stats）、以及可选的删除向量信息。
  - 在某个版本号下把日志从头回放一遍，得到“当前表包含哪些活跃文件 + 表结构（Schema）+ 元数据（Metadata）”，这就是一个 **`Snapshot`（快照）**。
  - **时间旅行（Time Travel）**：因为历史版本的日志都保留着，你可以随时读取旧版本的 `Snapshot`（例如 `SELECT * FROM t VERSION AS OF 3`）。
  - **乐观并发事务（`OptimisticTransaction`）**：执行 `MERGE` / `UPDATE` / `DELETE` 时，Delta 会开启一个事务对象，记录“本次事务读了哪些文件和过滤条件”。提交时如果发现别人并发改了同一批数据，就触发冲突检测并报错/重试。
- **English**:
  A plain data lake is just a directory of **Parquet files** in object storage (S3 / GCS / HDFS) with no ACID transactions or versioning.
  **Delta Lake** adds a `_delta_log/` directory (**Transaction Log**) alongside the Parquet files:
  - Every write or delete appends a JSON commit recording which files were added (**`AddFile`**) or removed (`RemoveFile`).
  - Each `AddFile` stores the file path, byte size, **partition values (`partitionValues`)**, min/max/row-count stats, and optional deletion-vector metadata.
  - Replaying the log up to a version produces a **`Snapshot`**: the exact set of active files, schema, and table metadata at that version.
  - **Time Travel**: Since older commits remain in `_delta_log/`, queries can pin and read any historical `Snapshot` (e.g., `VERSION AS OF 3`).
  - **Optimistic Concurrency (`OptimisticTransaction`)**: DML operations (`MERGE` / `UPDATE` / `DELETE`) run inside an active transaction that tracks which files and predicates were read, so concurrent conflicting writes are detected at commit time.

### 0.2 什么是 Spark Shuffle？为什么 Join 很慢？/ What is Spark Shuffle & Why Are Joins Slow?

- **中文**：
  假设有两张按地区分区的表 `orders` 和 `line_items`（都声明了 `PARTITIONED BY (region)`）：
  ```sql
  SELECT * FROM orders o JOIN line_items l ON o.region = l.region
  ```
  Spark 做分布式 Join 时，必须保证**相同的 `region` 出现在同一个计算节点（Task）上**。默认情况下，Spark 并不知道两张表在磁盘上本来就是按 `region` 分好区的，于是会在 Join 之前插入两个 **`ShuffleExchangeExec`**：
  1. 把 `orders` 的所有数据按 `hash(region)` 写磁盘并通过网络重新分发；
  2. 把 `line_items` 的所有数据也按 `hash(region)` 写磁盘并通过网络重新分发。
  对于 TB 级表，这两次全表 Shuffle 是最大的性能瓶颈（网络 IO + 磁盘 Spill + 序列化开销）。
- **English**:
  Consider joining two tables that are both `PARTITIONED BY (region)`:
  ```sql
  SELECT * FROM orders o JOIN line_items l ON o.region = l.region
  ```
  To join them in a distributed cluster, Spark must ensure rows with the same `region` meet in the same task. By default, Spark does not know that both tables are already physically partitioned by `region` on storage, so it inserts a **`ShuffleExchangeExec`** on both sides—hashing, serializing, spilling, and sending all rows across the network. On terabyte-scale tables, this double shuffle dominates query latency and cost.

### 0.3 什么是 Storage-Partitioned Join（SPJ）？/ What is Storage-Partitioned Join (SPJ)?

- **中文**：
  **SPJ（SPARK-37375）** 是 Spark DataSource V2 引入的机制。既然 `region = 'US'` 的数据在两张表里都已经各自独立存放在 `US` 分区的文件中，只要数据源在扫描时做到两件事：
  1. **声明分区方式**：通过 `SupportsReportPartitioning` 告诉 Spark：“我的输出已经按 `region` 分组了”（返回 **`KeyGroupedPartitioning`**）；
  2. **给每个输入分片贴标签**：每个 `InputPartition` 实现 **`HasPartitionKey`**，标明“这个分片里全是 `region = 'US'` 的文件”。
  Spark 的 `EnsureRequirements` 规划器看到两边都是按 `region` 分组的，就会**直接把两张表的 `'US'` 分片配对到同一个 Task 里做本地 Join，彻底省掉两边的 Shuffle！** 同理，按分区列做 `GROUP BY region` 聚合也能省掉 Shuffle。
- **English**:
  **SPJ (SPARK-37375)** is a Spark DataSource V2 optimization. Because all `region = 'US'` rows already live only in `'US'` partition files on both sides, a V2 scan only needs to:
  1. **Report its layout**: implement `SupportsReportPartitioning` and return **`KeyGroupedPartitioning`** on `region`;
  2. **Tag each split**: have every `InputPartition` implement **`HasPartitionKey`** carrying its partition key (e.g., `'US'`).
  Spark's `EnsureRequirements` rule then pairs matching keys directly in the same task—**eliminating the shuffle on both sides of the join** (and also eliminating shuffles for `GROUP BY region` aggregations).

### 0.4 DataSource V1 vs V2：为什么 Delta Lake 之前不能用 SPJ？/ Why Couldn't Delta Lake Use SPJ Before?

- **中文**：
  Spark 有两代数据源接口：
  - **DataSource V1**（老接口，基于 `LogicalRelation` / `HadoopFsRelation` / `FileSourceScanExec`）：**不支持 SPJ**，无法向 Spark 汇报 `KeyGroupedPartitioning`。
  - **DataSource V2**（新接口，基于 `DataSourceV2Relation` / `ScanBuilder` / `BatchScanExec`）：**支持 SPJ**（Apache Iceberg 就是通过 V2 支持 SPJ 的）。

  虽然 Delta Lake 已经有 `DeltaTableV2`，但在分析阶段有一条规则叫 **`FallbackToV1DeltaRelation`**，它会**把所有 Delta 读取无条件转回 V1 `LogicalRelation`**（因为 Delta 长期以来没有完整的 V2 Reader，所有高级功能如 DV、`_metadata`、行追踪、CBO 统计都在 V1 里实现）。
  因此，只要 Delta 一直回退到 V1，就永远无法触发 Spark 的 SPJ。

  **本系列 PR 的核心思路**：在 `FallbackToV1DeltaRelation` 中开一个受开关控制的“门”，让符合条件的分区表留在 V2 路径并由我们新实现的 `DeltaBatchScan` 读取；同时分 9 个小 PR，循序渐进地把 V1 的关键能力（DV、`_metadata`、DPP、文件切分、列式向量化、Metrics、CBO 行数）全部在 V2 上补齐，做到**默认关闭、零风险、按需启用**。
- **English**:
  Spark has two generations of DataSource APIs:
  - **DataSource V1** (`LogicalRelation` / `HadoopFsRelation` / `FileSourceScanExec`): **does not support SPJ** (`KeyGroupedPartitioning` is V2-only).
  - **DataSource V2** (`DataSourceV2Relation` / `ScanBuilder` / `BatchScanExec`): **supports SPJ** (this is how Apache Iceberg supports SPJ).

  Although Delta Lake already has `DeltaTableV2`, its analyzer rule **`FallbackToV1DeltaRelation`** unconditionally rewrites every Delta read back to a V1 `LogicalRelation`, because Delta's mature scan features (Deletion Vectors, `_metadata`, Row Tracking, stats, etc.) lived in V1. As long as reads fell back to V1, SPJ was impossible.

  **Our approach**: Gate `FallbackToV1DeltaRelation` behind an opt-in flag so eligible partitioned tables stay on the V2 path via a new `DeltaBatchScan`, and progressively bring V1 feature parity to V2 across 9 clean, reviewable stacked PRs—**disabled by default, zero risk to existing users**.

### 0.5 关键术语速查 / Glossary of Delta & Spark Terms Used in PR #1–#9

| 术语 / Term | 中文解释 | English Explanation |
|---|---|---|
| **Deletion Vectors (DV)** | Delta 的“逻辑删除”机制：执行 `DELETE`/`UPDATE` 时不重写整个 Parquet 文件，而是写一个很小的位图文件记录哪些行号被删了；读取时跳过这些行。 | Delta's merge-on-read delete mechanism: instead of rewriting whole Parquet files on `DELETE`/`UPDATE`, a small roaring bitmap records deleted row indices, which readers filter out on read. |
| **Column Mapping** | Delta 允许列重命名/删除而不重写数据文件：表里看到的叫**逻辑名**（如 `region`），Parquet 和日志里存的叫**物理名**（如 `col-3a9f...`）。 | Lets columns be renamed/dropped without rewriting Parquet files by decoupling **logical names** from **physical names** stored in Parquet and `_delta_log`. |
| **`_metadata` 列** | Spark/Delta 提供的隐藏元信息列，可查出每行来自哪个文件（`file_path`、`file_size`）、行号（`row_index`）等。 | Hidden metadata struct column exposing per-row provenance (`file_path`, `file_size`, `row_index`, etc.). |
| **Row Tracking** | Delta 给每一行分配全局唯一的稳定 `row_id` 和最后修改版本号 `row_commit_version`（默认由 `base_row_id + row_index` 算出，移动过的行会物化在隐藏列里）。 | Assigns each row a stable `row_id` and `row_commit_version` (computed from `base_row_id + row_index`, or read from materialized hidden columns when rows move). |
| **Dynamic Partition Pruning (DPP)** | 动态分区裁剪：例如大表 Join 小维表（`WHERE dim.country = 'US'`），Spark 在运行时先算出维表只剩 `'US'`，再把 `'US'` 回调给大表 Scan，直接跳过其他所有分区的文件。 | Runtime pruning: when a fact table joins a filtered dimension table, Spark evaluates the dimension side first and pushes the surviving partition keys into the fact scan to skip irrelevant files. |
| **Broadcast Join** | 如果 Join 的一侧表很小（默认 < 10MB），Spark 会直接把小表广播到所有节点，比 SPJ/Shuffle 更快。前提是 Scan 必须汇报表大小（`estimateStatistics`），否则 Spark 默认当成无穷大而放弃广播。 | When one side of a join is small (< 10MB default), Spark broadcasts it to all executors. The scan must report `estimateStatistics()` or Spark assumes infinite size and skips broadcast. |
| **Columnar Reads** | 列式向量化读取：Parquet 本身按列存储，一次批量读出 4096 行的列向量（`ColumnarBatch`），避免逐行构造 `InternalRow`，速度通常快 2–5 倍。 | Vectorized reading: reads batches of ~4096 rows as column arrays (`ColumnarBatch`) directly from Parquet instead of row-by-row `InternalRow`, often 2–5x faster. |
| **CBO (Cost-Based Optimizer)** | 基于代价的优化器：利用表/扫描的**行数估计（`numRows`）**选择更优的 Join 顺序和物理策略。 | Uses estimated row counts (`numRows`) to pick better join orders and execution strategies. |

---

## 1. 9 个 PR 总览与堆叠状态 / Overview & Branch Stack

- **PR #1（已创建 Draft PR / Draft PR Open）**：https://github.com/delta-io/delta/pull/8414
  - 标题 / Title: `[Spark] Support Storage-Partitioned Join (SPJ) for partitioned Delta tables`
  - 分支 / Branch: `warrenzhu25:spj` (`0c05c47bd`) → `delta-io/delta:master` (`948920bdb`)
- **后续 8 个分支 (`spj-dv` → `spj-rowcount`)**：已在本地基于最新 `spj` 线性 rebase 完成，待你确认后可一键推送并创建堆叠 Draft PR。
- **原设计文档备份**：旧分支完整状态（含 `STORAGE_PARTITIONED_JOIN.md`）保留在本地分支 `spj-docs`。

```mermaid
flowchart LR
    M["origin/master (948920bdb)"] --> P1["PR #1: spj (0c05c47bd)"]
    P1 --> P2["PR #2: spj-dv (bcc9bfc0c)"]
    P2 --> P3["PR #3: spj-metadata (5356843b4)"]
    P3 --> P4["PR #4: spj-dpp (2f062f2cc)"]
    P4 --> P5["PR #5: spj-packing (7ead2990e)"]
    P5 --> P6["PR #6: spj-skew (142146712)"]
    P6 --> P7["PR #7: spj-columnar (9ac3b5e4d)"]
    P7 --> P8["PR #8: spj-metrics (0d73e982f)"]
    P8 --> P9["PR #9: spj-rowcount (c3971d79d)"]
```

| # | 分支 / Branch | Commit | 改动规模 / Diff | 目标 / Target | 状态 / Status | 核心价值 / Value |
|---|---|---|---|---|---|---|
| **1** | `spj` | `0c05c47bd` | 5 files, +1363 / -4 | `delta-io/delta:master` | **Draft PR [#8414](https://github.com/delta-io/delta/pull/8414)** | 打通 V2 SPJ 最小可用闭环 / Core V2 SPJ read path |
| **2** | `spj-dv` | `bcc9bfc0c` | 5 files, +290 / -54 | `warrenzhu25/delta:spj` | 本地就绪 / Local ready | 让启用 DV 的现代 Delta 表也能用 SPJ / Enable SPJ on DV tables |
| **3** | `spj-metadata` | `5356843b4` | 6 files, +502 / -43 | `warrenzhu25/delta:spj-dv` | 本地就绪 / Local ready | 支持 `_metadata` 与 Row Tracking / `_metadata` & Row Tracking parity |
| **4** | `spj-dpp` | `2f062f2cc` | 2 files, +224 / -12 | `warrenzhu25/delta:spj-metadata` | 本地就绪 / Local ready | 支持运行时动态分区裁剪 / Dynamic Partition Pruning |
| **5** | `spj-packing` | `7ead2990e` | 3 files, +238 / -22 | `warrenzhu25/delta:spj-dpp` | 本地就绪 / Local ready | 非 SPJ 扫描防止小文件过多或单大文件过慢 / File splitting & packing (non-SPJ) |
| **6** | `spj-skew` | `142146712` | 3 files, +147 / -63 | `warrenzhu25/delta:spj-packing` | 本地就绪 / Local ready | 防止单个大分区键成为单 Task 瓶颈 / Split large keys in SPJ (anti-skew) |
| **7** | `spj-columnar` | `9ac3b5e4d` | 3 files, +220 / -4 | `warrenzhu25/delta:spj-skew` | 本地就绪 / Local ready | 恢复 V1 的列式向量化读取性能 / Vectorized columnar read performance |
| **8** | `spj-metrics` | `0d73e982f` | 2 files, +145 / -2 | `warrenzhu25/delta:spj-columnar` | 本地就绪 / Local ready | Spark UI 可观测性对齐 V1 / SQL UI metrics parity |
| **9** | `spj-rowcount` | `c3971d79d` | 2 files, +72 / -8 | `warrenzhu25/delta:spj-metrics` | 本地就绪 / Local ready | 补齐 CBO 行数统计 / Row count stats for CBO |

---

## 2. 一次 Join 查询的端到端对比 / End-to-End Walkthrough of One Query

假设执行：
```sql
SELECT o.id, l.item, o.region
FROM orders o JOIN line_items l ON o.region = l.region
WHERE o.region IN ('US', 'EU')
```

### 开启前（V1 路径）/ Before (V1 Path)
1. `FallbackToV1DeltaRelation` 把两张表都转成 V1 `LogicalRelation`。
2. 物理计划：`FileScan parquet orders` → **`Exchange hashpartitioning(region)`** → `Sort` → `SortMergeJoin` ← `Sort` ← **`Exchange hashpartitioning(region)`** ← `FileScan parquet line_items`。
3. 两张表全量经过网络 Shuffle。

### 开启后（V2 SPJ 路径）/ After (V2 SPJ Path)

```mermaid
flowchart TD
    Q["SQL: orders JOIN line_items ON region WHERE region IN ('US','EU')"] --> F["1. FallbackToV1DeltaRelation: 保留为 DataSourceV2Relation"]
    F --> B["2. DeltaScanBuilder: 接收列裁剪 (id/item, region) 与过滤条件 region IN ('US','EU')"]
    B --> S["3. DeltaBatchScan.selectedFiles: 通过 DeltaLog 裁剪掉非 US/EU 文件"]
    S --> G["4. 按 projectedPartitionFields (region) 分组，生成 US、EU 两个 DeltaKeyGroupedInputPartition"]
    G --> K["5. 向 Spark 汇报 KeyGroupedPartitioning(identity(region), 2)"]
    K --> J["6. Spark EnsureRequirements 对齐两表同 key 分片 -> 无 ShuffleExchangeExec!"]
    J --> R["7. Executor 上 DeltaBatchPartitionReader 读取 Parquet 数据列 + 拼接日志中的分区值 -> 输出行"]
```

---

## 3. PR #1 深度代码走读 / PR #1 Deep Dive (`spj`, `0c05c47bd`)

**PR 链接 / Link**: https://github.com/delta-io/delta/pull/8414
**涉及文件 / Files**: 5 个文件（`+1,363 / -4` 行，其中 805 行为测试代码）

### 3.1 `DeltaSQLConf.scala`（配置开关 / Feature Flag）
- **改动**：新增 `spark.databricks.delta.storagePartitionedJoin.enabled`（默认 `false`）。
- **为什么重要 / Why**: 默认关闭意味着只要用户不显式开启，所有现有 Delta 查询 100% 走原来的 V1 路径，零回归风险。

### 3.2 `FallbackToV1Relations.scala`（V1/V2 路由守门人 / V1/V2 Gatekeeper）
- **改动**：在 `FallbackToV1DeltaRelation.unapply` 中增加 `shouldKeepAsV2ForSPJ(d, dsv2)`。
- **为什么这样设计 / Why**:
  1. **先判配置，再加载 Snapshot**：配置未开启时直接回退，零额外开销。
  2. **要求同时开启 `spark.sql.sources.v2.bucketing.enabled`**：如果 Spark 自己没开 V2 bucketing，走 V2 不会带来 SPJ 收益，直接回退 V1 更稳妥。
  3. **排除非分区表、CDC 读取、DV 表**：非分区表没有分区键可做 SPJ；CDC 读取需要特殊逻辑；DV 表在 PR #1 中安全回退 V1，避免读出已删除行（PR #2 会补上 DV 支持）。

### 3.3 `DeltaTableV2.scala`（V2 读入口 / V2 Read Entrypoint）
- **改动**：混入 `SupportsRead` 实现 `newScanBuilder(...)`；将 `timeTravelSpec` 可见性从 `private` 放宽为 `private[delta]`。
- **为什么 / Why**: Spark 只有在 `Table` 实现 `SupportsRead` 时才会构造 `BatchScanExec`；放宽 `timeTravelSpec` 是为了让 `DeltaBatchScan` 知道当前是不是时间旅行查询。

### 3.4 `DeltaScanBuilder.scala`（核心 V2 Scan 实现，506 行）

这是 PR #1 的核心文件，包含 5 个类：

1. **`DeltaScanBuilder`**（查询规划期接收下推 / Planning-time pushdown）：
   - `pushFilters`: 保存所有下推过滤条件用于 Delta Log 文件裁剪，但**把所有 filter 原样返回给 Spark 作为 residual**（保证即使某些复杂条件无法被 Delta Log 裁剪，Spark 也会在 Scan 之后做最终精确过滤，绝不会漏过滤）。
   - `pruneColumns`: 记录查询实际需要的 `readSchema`，避免读取无用列。

2. **`DeltaBatchScan`**（驱动端计划与元数据核心 / Driver-side planning core）：
   - **活跃事务感知 (`activeTxn` / `checkSchemaOnRead`)**：
     - 如果当前查询运行在某个 `OptimisticTransaction` 中（例如 `MERGE` / `UPDATE` / `DELETE` 内部读目标表）且不是时间旅行，就复用该事务的 `snapshot`，先校验表结构与 Column Mapping 自分析阶段以来未发生不兼容变更，再通过 `txn.filesForScan` 列出文件——确保事务冲突检测能看到这次读取！
   - **分区列子集分组 (`projectedPartitionFields`)**：
     - 只把**出现在 `readSchema` 中的分区列**纳入 `KeyGroupedPartitioning`（参考 Apache Iceberg 的 `groupingKeyType`）。例如表按 `(date, region)` 分区，但查询只查并 Join `region`，依然能触发 SPJ。
   - **大小写不敏感过滤器裁剪 (`selectedFiles`)**：
     - 把下推的 V1 `Filter` 翻译成 Catalyst 表达式，并用 `spark.sessionState.conf.resolver` 大小写不敏感地解析列名，交给 `filesForScan` 做分区裁剪与 Data Skipping。
   - **只从 Delta Log 读分区值 (`extractPartitionRow`)**：
     - **关键正确性设计**：很多 Delta 表并不会把分区列的值重复写进 Parquet 文件内部。如果让 Parquet 去读分区列，会全部读出 `NULL` 导致 Join 结果为空！因此这里严格从 `AddFile.partitionValues`（通过物理列名兼容 Column Mapping）取出字符串并按 session 时区 cast 成目标类型。
   - **统计信息汇报 (`estimateStatistics`)**：
     - 按 `sum(file.size) * fileCompressionFactor` 汇报字节数（对齐 V1）。如果不汇报，Spark 会把 V2 表当成无穷大，导致所有小表都失去 Broadcast Join 优化！
   - **值语义等价 (`equals` / `hashCode`)**：
     - 比较表路径、`snapshot.version`、`activeTxn`、`tableSchema`、`readSchema`、`pushedFilters.toSet`、`options.asCaseSensitiveMap` 和 `isSPJEligible`，使 Spark 的 `ReuseExchange` 等优化可以正确识别两个等价扫描。

3. **`DeltaKeyGroupedInputPartition`**：
   - 实现 `InputPartition` + `HasPartitionKey`，封装单个分片内的文件列表和 `partitionKeyInternalRow`。

4. **`DeltaPartitionReaderFactory`**（构建 Parquet Reader / Parquet Reader Factory）：
   - 复刻 V1 `FileSourceScanExec` 行为：只向 `DeltaParquetFileFormat` 请求**数据列**（剔除分区列），并从传给 Parquet 的 `dataFilters` 中剔除分区列条件（防止 Parquet 把未物化分区列判为 NULL 误过滤掉所有行）。
   - 底层 reader 会自动把 `PartitionedFile.partitionValues` 拼在行尾形成 `dataColumns ++ partitionColumns`，再用 `UnsafeProjection` 精确重排成 `readSchema` 的列顺序。

5. **`DeltaBatchPartitionReader`**（Executor 端逐行读取 / Executor-side Row Reader）：
   - 顺序遍历分片里的所有文件，每次切文件或 `close()` 时确保关闭底层 `AutoCloseable` Parquet 迭代器，防止文件句柄泄漏。

### 3.5 `DeltaStoragePartitionedJoinSuite.scala`（31 个单元测试，805 行）
全面覆盖：单键/复合键/子集键 SPJ、三表 Join、GroupBy、Left/Right/Full Outer/Semi Join、不匹配分区值、Date/Int/Timestamp 分区、Parquet 未物化分区列、分区列不在表尾、时间旅行、DML、各类 V1 回退、Broadcast Join、活跃事务（快照/冲突检测/schema 变更）、Column Mapping、NULL 分区、大小写不敏感过滤、`equals`/`hashCode`。

---

## 4. 后续 PR #2–#9 逐层详解 / Stacked PRs #2–#9 Explained

为什么不把所有功能塞进一个 4000 行大 PR？因为开源社区（尤其是 Delta Lake）要求**每个 PR 只做一件事（One concern per PR）**，这样 Reviewer 才看得懂、合并快。下面说明后续 8 个 PR 各自解决什么生产痛点：

### PR #2: `spj-dv` (`bcc9bfc0c`) — 支持 Deletion Vectors
- **痛点 / Problem**: 现代 Delta 表默认开启 DV（逻辑删除）。PR #1 为了安全，遇到 DV 表直接回退 V1，导致大量生产表用不了 SPJ。
- **方案 / Solution**: 将 V1 `TahoeFileIndex` 中构造每文件 DV 元数据的代码抽成公共方法 `constantMetadataForFile`；V2 Reader 通过 `copyWithDVInfo` 让 `DeltaParquetFileFormat` 算出隐藏列 `is_row_deleted`，`DeltaBatchPartitionReader` 直接跳过已删除行。附带内部回退开关 `storagePartitionedJoin.deletionVectors.enabled`（默认 `true`）。

### PR #3: `spj-metadata` (`5356843b4`) — 支持 `_metadata` 列与 Row Tracking
- **痛点 / Problem**: 用户查询 `_metadata.file_path`、`_metadata.row_index`、`_metadata.row_id` 等隐藏列时，V2 Scan 默认不认识 `_metadata` 会报错；且 `DELETE`/`UPDATE` 条件里引用 `_metadata` 时，V2 转 V1 会出现属性不匹配。
- **方案 / Solution**: `DeltaTableV2` 实现 `SupportsMetadataColumns` 暴露与 V1 完全一致的 `_metadata` 结构；`DeltaPartitionReaderFactory` 按 V1 `GenerateRowIDs` 规则拼接文件常量字段、行号与 Row Tracking 物化列；`DeltaAnalysis` 在 DML 目标从 V2 转 V1 时自动改写 `_metadata` 属性引用。

### PR #4: `spj-dpp` (`2f062f2cc`) — 支持动态分区裁剪（DPP）
- **痛点 / Problem**: 事实表 Join 过滤后的小维表时，V1 能在运行时只扫命中的几个分区，而 V2 如果不实现运行时过滤就会全表扫描，性能反倒退化。
- **方案 / Solution**: `DeltaBatchScan` 实现 `SupportsRuntimeV2Filtering`，把投影中的分区列暴露给 Spark；运行时收到动态谓词后直接在文件 `partitionValues` 上求值裁剪，并把 `appliedRuntimePredicates` 纳入 `equals`/`hashCode`。

### PR #5: `spj-packing` (`7ead2990e`) — 非 SPJ 场景的文件切分与小文件合并
- **痛点 / Problem**: 当分区表被做普通全表扫（未投影分区列、汇报 `UnknownPartitioning`）时，如果 1 个文件对应 1 个 Task，遇到 10 万个小文件会产生 10 万个 Task，遇到 1 个 10GB 大文件又只有 1 个 Task 跑得极慢。
- **方案 / Solution**: 复用 Spark 原生 `FilePartition.maxSplitBytes` 与 `FilePartition.getFilePartitions`，像 V1 一样把大文件按字节切分、小文件打包合并（遵守 DV 在 `useMetadataRowIndex=false` 时不切分的规则）。附带开关 `storagePartitionedJoin.fileSplitting.enabled`。

### PR #6: `spj-skew` (`142146712`) — SPJ 场景下切分大分区键（抗数据倾斜）
- **痛点 / Problem**: 即使触发了 SPJ，如果某个热点分区（例如 `region = 'US'`）有 50GB 数据，全部塞进 1 个 Task 会严重拖慢整个 Join（数据倾斜）。
- **方案 / Solution**: 在每个分区键组内部也做切分与打包，使单个大分区键拆成多个同 key 的 `InputPartition`（Spark 4.2 `KeyedPartitioning` 允许重复 key，配合 `partiallyClusteredDistribution` 提升并行度）。同时调整 DPP 逻辑为在已规划分片内原地删文件，严格满足 Spark “每个 key 的分区数只能减少不能增加”的不变量。

### PR #7: `spj-columnar` (`9ac3b5e4d`) — 列式向量化读取（Columnar Reads）
- **痛点 / Problem**: PR #1–#6 都是逐行返回 `InternalRow`，在大扫描场景下 CPU 开销比 V1 的向量化 Parquet Reader 高 2–5 倍。
- **方案 / Solution**: 新增 `DeltaColumnarPartitionReader` 与开关 `storagePartitionedJoin.columnarReads.enabled`。在无 DV、不读 `_metadata`、开启 whole-stage codegen 且 Parquet 支持向量化时，直接返回 `ColumnarBatch`，只按 `readSchema` 重排列向量指针（零数据拷贝）。

### PR #8: `spj-metrics` (`0d73e982f`) — Spark UI 扫描指标
- **痛点 / Problem**: 运维和调优人员在 Spark SQL UI 上看不到 V2 扫描到底读了多少文件、多大字节、跳过多少 DV 删除行。
- **方案 / Solution**: 新增 `DeltaScanMetrics`，在 `BatchScan` 节点上报与 V1 同名的 `numFiles`、`filesSize`、`numPartitions`（在 DPP 之后统计且对切分文件去重）以及任务级指标 `numDeletedRowsSkipped`。

### PR #9: `spj-rowcount` (`c3971d79d`) — CBO 行数统计汇报
- **痛点 / Problem**: 开启 CBO（`spark.sql.cbo.enabled=true`）时，优化器需要行数估计来做多表 Join 重排。
- **方案 / Solution**: 仅在开启 `cboEnabled || planStatsEnabled` 时让 `filesForScan` 保留 `keepNumRecords = true`，汇总 DV 感知的 `AddFile.numLogicalRecords` 上报给 Spark；未开 CBO 时零额外开销。

---

## 5. 自审记录与测试验证 / Self-Review & Verification

### 代码自审修复记录 / Self-Review Fixes Applied
1. **大小写不敏感过滤器解析（PR #1）**：`DeltaBatchScan.selectedFiles` 改用 `spark.sessionState.conf.resolver`，与 PR #4 的 `filter()` 完全一致，并新增单测验证。
2. **`DeltaBatchScan` `equals`/`hashCode`（PR #1 & PR #4）**：补齐值等价判断（使用 `options.asCaseSensitiveMap` 防止引用比较；PR #4 中纳入 `appliedRuntimePredicates`），并新增单测验证。
3. **与最新 `origin/master` 同步**：已 rebase 到最新 `master`（前进 503 commits），解决 `DeltaAnalysis.scala` 1 行 import 冲突，确认与上游 `org.apache.spark.sql.delta.v2.read.DeltaV2ScanBuilder` 无包名/类名冲突。
4. **DCO 与代码规范**：全部 commit 均含 `Signed-off-by`，且排除根目录草稿文档。

### 自动化验证结果 / Verification Results

| 检查项 / Check | 分支 / Branch | 结果 / Result |
|---|---|---|
| `spark/scalastyle` & `spark/Test/scalastyle` | `spj` & `spj-rowcount` | **0 errors, 0 warnings** |
| `Checkstyle` | `spj` & `spj-rowcount` | **No issues found** |
| `DeltaStoragePartitionedJoinSuite` | `spj` (PR #1) | **31 / 31 passed** |
| `DeltaStoragePartitionedJoinSuite` | `spj-rowcount` (Full Stack) | **67 / 67 passed** |

---

## 6. 如何启用与本地测试 / How to Enable & Run Tests

### 启用 SPJ 的 Spark SQL 配置 / Spark SQL Configurations

```scala
// 必需 / Required
spark.conf.set("spark.databricks.delta.storagePartitionedJoin.enabled", "true")
spark.conf.set("spark.sql.sources.v2.bucketing.enabled", "true")
spark.conf.set("spark.sql.sources.v2.bucketing.pushPartValues.enabled", "true")

// 可选：允许按分区列子集触发 SPJ / Optional: subset partition keys
spark.conf.set("spark.sql.sources.v2.bucketing.allowJoinKeysSubsetOfPartitionKeys.enabled", "true")

// 可选：无 Broadcast 的 SPJ Join 也启用 DPP / Optional: DPP in shuffle-free SPJ joins
spark.conf.set("spark.sql.optimizer.dynamicPartitionPruning.reuseBroadcastOnly", "false")
```

### 运行测试 / Run Tests Locally

```bash
JAVA_HOME=$HOME/jdk17 PATH="$HOME/jdk17/bin:$PATH" \
  ./build/sbt "spark/testOnly org.apache.spark.sql.delta.DeltaStoragePartitionedJoinSuite"
```

### 推送后续 8 个分支到 Fork（如需开启 PR #2–#9）/ Push Remaining 8 Branches

```bash
git push --force-with-lease me \
  spj-dv spj-metadata spj-dpp spj-packing spj-skew spj-columnar spj-metrics spj-rowcount
```
