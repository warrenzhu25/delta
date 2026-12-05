# Delta Lake Storage-Partitioned Join (SPJ) — 零基础全量评审指南 / Zero-Background PR Review Guide

> 本指南采用**中英对照**编写，假设读者**没有任何 Delta Lake 或 Spark 内部源码背景**，从最基础的概念讲起，再对**全部 9 个堆叠 PR（PR #1 ~ PR #9）**进行同等深度的逐文件、逐类/方法代码走读、设计权衡说明、自审清单与测试验证汇总。
>
> This bilingual (Chinese / English) guide assumes **no prior background in Delta Lake or Spark internals**. It starts from first principles and provides a file-by-file, class/method-level deep dive for **all 9 stacked PRs (PR #1–#9)**, along with self-review notes and test verification results.

---

## 目录 / Table of Contents

0. [零基础背景知识 / Zero-Background Primer](#0-零基础背景知识--zero-background-primer)
1. [9 个 PR 总览与堆叠状态 / Overview & Branch Stack](#1-9-个-pr-总览与堆叠状态--overview--branch-stack)
2. [一次 Join 查询的端到端对比 / End-to-End Walkthrough of One Query](#2-一次-join-查询的端到端对比--end-to-end-walkthrough-of-one-query)
3. [PR #1 深度走读 / PR #1 Deep Dive (`spj`)](#3-pr-1-深度走读--pr-1-deep-dive-spj)
4. [PR #2 深度走读 / PR #2 Deep Dive (`spj-dv`)](#4-pr-2-深度走读--pr-2-deep-dive-spj-dv)
5. [PR #3 深度走读 / PR #3 Deep Dive (`spj-metadata`)](#5-pr-3-深度走读--pr-3-deep-dive-spj-metadata)
6. [PR #4 深度走读 / PR #4 Deep Dive (`spj-dpp`)](#6-pr-4-深度走读--pr-4-deep-dive-spj-dpp)
7. [PR #5 深度走读 / PR #5 Deep Dive (`spj-packing`)](#7-pr-5-深度走读--pr-5-deep-dive-spj-packing)
8. [PR #6 深度走读 / PR #6 Deep Dive (`spj-skew`)](#8-pr-6-深度走读--pr-6-deep-dive-spj-skew)
9. [PR #7 深度走读 / PR #7 Deep Dive (`spj-columnar`)](#9-pr-7-深度走读--pr-7-deep-dive-spj-columnar)
10. [PR #8 深度走读 / PR #8 Deep Dive (`spj-metrics`)](#10-pr-8-深度走读--pr-8-deep-dive-spj-metrics)
11. [PR #9 深度走读 / PR #9 Deep Dive (`spj-rowcount`)](#11-pr-9-深度走读--pr-9-deep-dive-spj-rowcount)
12. [自审记录、优化建议与测试验证 / Self-Review & Verification](#12-自审记录优化建议与测试验证--self-review--verification)
13. [如何启用与本地测试 / How to Enable & Run Tests](#13-如何启用与本地测试--how-to-enable--run-tests)

---

## 0. 零基础背景知识 / Zero-Background Primer

### 0.1 什么是 Delta Lake？/ What is Delta Lake?

- **中文**：
  普通数据湖只是把一堆 **Parquet 数据文件**丢进对象存储（S3 / GCS / HDFS），没有事务、没有版本、读到一半可能读到脏数据。
  **Delta Lake** 在 Parquet 文件旁边加了一个 `_delta_log/` 目录（**事务日志 / Transaction Log**）：
  - 每次写入/删除都会追加一条 JSON 日志，记录新增了哪些文件（**`AddFile`**）、移除了哪些文件（`RemoveFile`）。
  - 每一条 `AddFile` 记录里保存了文件路径、文件大小、**分区值（`partitionValues`）**、行数/最大最小值统计（stats）、以及可选的删除向量（DV）和行追踪基础值（`baseRowId`、`defaultRowCommitVersion`）。
  - 在某个版本号下把日志从头回放一遍，得到“当前表包含哪些活跃文件 + 表结构（Schema）+ 元数据（Metadata）”，这就是一个 **`Snapshot`（快照）**。
  - **时间旅行（Time Travel）**：历史版本的日志都保留着，可以随时读取旧版本 `Snapshot`（如 `VERSION AS OF 3`）。
  - **乐观并发事务（`OptimisticTransaction`）**：执行 `MERGE` / `UPDATE` / `DELETE` 时，Delta 开启一个事务对象，记录“本次事务读了哪些文件和谓词”；提交时若检测到并发冲突就报错或重试。
- **English**:
  A plain data lake is just a directory of **Parquet files** in object storage (S3 / GCS / HDFS) without ACID transactions or versioning.
  **Delta Lake** adds a `_delta_log/` directory (**Transaction Log**) alongside the Parquet files:
  - Every write or delete appends a JSON commit listing added files (**`AddFile`**) and removed files (`RemoveFile`).
  - Each `AddFile` stores the path, byte size, **partition values (`partitionValues`)**, min/max/row-count stats, and optional Deletion Vector / Row Tracking metadata (`baseRowId`, `defaultRowCommitVersion`).
  - Replaying the log up to a version yields a **`Snapshot`**: the exact set of active files, schema, and table metadata at that version.
  - **Time Travel**: Queries can pin and read any historical `Snapshot` (e.g., `VERSION AS OF 3`).
  - **Optimistic Concurrency (`OptimisticTransaction`)**: DML commands (`MERGE` / `UPDATE` / `DELETE`) run inside an active transaction that tracks read files and predicates for commit-time conflict detection.

### 0.2 什么是 Spark Shuffle？为什么 Join 很慢？/ What is Spark Shuffle & Why Are Joins Slow?

- **中文**：
  假设两张表 `orders` 和 `line_items` 都按地区分区（`PARTITIONED BY (region)`）：
  ```sql
  SELECT * FROM orders o JOIN line_items l ON o.region = l.region
  ```
  Spark 做分布式 Join 时，必须把**相同的 `region` 放到同一个计算任务（Task）里**。默认情况下 Spark 不知道两张表在存储上本来就是按 `region` 分好区的，因此在 Join 前插入两个 **`ShuffleExchangeExec`**：把两张表的数据全部按 `hash(region)` 写盘、序列化、通过网络重分发。对 TB 级表，这两次全表 Shuffle 是最大的性能瓶颈。
- **English**:
  When joining two tables that are both `PARTITIONED BY (region)`, Spark must colocate matching `region` values in the same task. Without storage partitioning metadata, Spark inserts a **`ShuffleExchangeExec`** on both sides—hashing, serializing, spilling, and sending all rows across the network. On large tables, this double shuffle dominates latency and cost.

### 0.3 什么是 Storage-Partitioned Join（SPJ）？/ What is Storage-Partitioned Join (SPJ)?

- **中文**：
  **SPJ（SPARK-37375）** 是 Spark DataSource V2 引入的机制。只要数据源在扫描时做到两件事：
  1. **声明分区方式**：通过 `SupportsReportPartitioning` 向 Spark 汇报 **`KeyGroupedPartitioning`**（例如 `identity(region)`）；
  2. **给每个分片贴标签**：每个 `InputPartition` 实现 **`HasPartitionKey`**，标明自己属于哪个分区键（如 `'US'`）。
  Spark 的 `EnsureRequirements` 规划器就会直接把两张表的 `'US'` 分片配对到同一个 Task 做本地 Join，**彻底省掉两边的 Shuffle！** 按分区列做 `GROUP BY region` 聚合也能同样省掉 Shuffle。
- **English**:
  **SPJ (SPARK-37375)** lets a Spark DataSource V2 scan:
  1. **Report its partitioning**: implement `SupportsReportPartitioning` returning **`KeyGroupedPartitioning`** (e.g., `identity(region)`);
  2. **Tag each split**: have every `InputPartition` implement **`HasPartitionKey`** carrying its key (e.g., `'US'`).
  Spark's `EnsureRequirements` rule pairs matching keys in the same task, **eliminating shuffles on both sides of the join** (and for `GROUP BY` on partition columns).

### 0.4 DataSource V1 vs V2：为什么 Delta Lake 之前不能用 SPJ？/ Why Couldn't Delta Lake Use SPJ Before?

- **中文**：
  - **DataSource V1**（`LogicalRelation` / `FileSourceScanExec`）：**不支持 SPJ**。
  - **DataSource V2**（`DataSourceV2Relation` / `BatchScanExec`）：**支持 SPJ**（Iceberg 就是通过 V2 实现的）。
  - Delta 虽然已有 `DeltaTableV2`，但分析规则 **`FallbackToV1DeltaRelation`** 会把所有 Delta 读取无条件回退到 V1，因为 Delta 的 DV、`_metadata`、Row Tracking、DPP、列式向量化、Metrics、CBO 都在 V1 里。
  - **本系列 9 个 PR 的策略**：在 `FallbackToV1DeltaRelation` 中加一个默认关闭的开关，让符合条件的分区表留在 V2，并按“每个 PR 只做一件事”的原则，在 V2 Scan 上把 V1 的全部关键能力逐层补齐。
- **English**:
  - **DataSource V1** (`LogicalRelation` / `FileSourceScanExec`) **cannot use SPJ**.
  - **DataSource V2** (`DataSourceV2Relation` / `BatchScanExec`) **supports SPJ** (as used by Iceberg).
  - Delta's `FallbackToV1DeltaRelation` previously forced every `DeltaTableV2` read back to V1 because mature features (DVs, `_metadata`, Row Tracking, DPP, columnar reads, metrics, CBO) lived in V1.
  - **Strategy across 9 stacked PRs**: Gate `FallbackToV1DeltaRelation` behind an opt-in flag, introduce a clean V2 scan in PR #1, and restore full V1 feature parity across PRs #2–#9—one concern per PR, disabled by default.

### 0.5 关键术语速查 / Glossary

| 术语 / Term | 中文解释 | English Explanation |
|---|---|---|
| **Deletion Vectors (DV)** | 逻辑删除位图：不重写 Parquet，用小位图记录已删行号，读时跳过。 | Merge-on-read roaring bitmap marking deleted row indices without rewriting Parquet files. |
| **Column Mapping** | 逻辑列名与 Parquet/日志里的物理列名解耦，支持无重写改名/删列。 | Decouples logical column names from physical names in Parquet/`_delta_log`. |
| **`_metadata` 列** | 隐藏结构体列，提供 `file_path`、`file_size`、`row_index` 等行级来源信息。 | Hidden struct column exposing `file_path`, `file_size`, `row_index`, etc. |
| **Row Tracking** | 为每行赋予稳定的 `row_id` 与 `row_commit_version`（`base + row_index` 或物化隐藏列）。 | Assigns stable `row_id` & `row_commit_version` per row via base values or materialized columns. |
| **DPP (Dynamic Partition Pruning)** | 运行时动态分区裁剪：先算小维表过滤结果，再把命中的分区键下推给大表 Scan 跳过无关文件。 | Runtime pruning: evaluates filtered dimension side first and pushes surviving keys into fact scan. |
| **Broadcast Join** | 小表（< 10MB）广播到所有节点；要求 Scan 必须汇报 `sizeInBytes`，否则 Spark 视为无穷大。 | Broadcasts small tables (< 10MB); requires `estimateStatistics()` or Spark assumes infinite size. |
| **Columnar Reads** | Parquet 向量化列式读取，每次批量返回 ~4096 行的 `ColumnarBatch`，通常比逐行快 2–5x。 | Vectorized reading returning ~4096-row `ColumnarBatch`es directly from Parquet (2–5x faster). |
| **CBO (Cost-Based Optimizer)** | 基于代价的优化器，依赖 `numRows` 行数估计选择更优 Join 顺序与策略。 | Uses `numRows` estimates to optimize join order and physical plans. |

---

## 1. 9 个 PR 总览与堆叠状态 / Overview & Branch Stack

- **PR #1（已创建 Draft PR / Draft PR Open）**：https://github.com/delta-io/delta/pull/8414
  - `warrenzhu25:spj` (`0c05c47bd`) → `delta-io/delta:master` (`948920bdb`)
- **PR #2 ~ #9**：已在本地基于最新 `spj` 线性 rebase 完成；原设计文档完整历史保留在本地分支 `spj-docs`。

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

| # | 分支 / Branch | Commit | 改动规模 / Diff | 新增测试 / Tests | 目标 / Target | 状态 / Status |
|---|---|---|---|---|---|---|
| **1** | `spj` | `0c05c47bd` | 5 files, +1363 / -4 | +31 tests | `delta-io/delta:master` | **Draft PR [#8414](https://github.com/delta-io/delta/pull/8414)** |
| **2** | `spj-dv` | `bcc9bfc0c` | 5 files, +290 / -54 | +9 tests | `warrenzhu25/delta:spj` | 本地就绪 / Local ready |
| **3** | `spj-metadata` | `5356843b4` | 6 files, +502 / -43 | +13 tests | `warrenzhu25/delta:spj-dv` | 本地就绪 / Local ready |
| **4** | `spj-dpp` | `2f062f2cc` | 2 files, +224 / -12 | +6 tests | `warrenzhu25/delta:spj-metadata` | 本地就绪 / Local ready |
| **5** | `spj-packing` | `7ead2990e` | 3 files, +238 / -22 | +4 tests | `warrenzhu25/delta:spj-dpp` | 本地就绪 / Local ready |
| **6** | `spj-skew` | `142146712` | 3 files, +147 / -63 | +2 tests | `warrenzhu25/delta:spj-packing` | 本地就绪 / Local ready |
| **7** | `spj-columnar` | `9ac3b5e4d` | 3 files, +220 / -4 | +2 tests | `warrenzhu25/delta:spj-skew` | 本地就绪 / Local ready |
| **8** | `spj-metrics` | `0d73e982f` | 2 files, +145 / -2 | +2 tests | `warrenzhu25/delta:spj-columnar` | 本地就绪 / Local ready |
| **9** | `spj-rowcount` | `c3971d79d` | 2 files, +72 / -8 | +1 test | `warrenzhu25/delta:spj-metrics` | 本地就绪 / Local ready |

---

## 2. 一次 Join 查询的端到端对比 / End-to-End Walkthrough of One Query

```sql
SELECT o.id, l.item, o.region
FROM orders o JOIN line_items l ON o.region = l.region
WHERE o.region IN ('US', 'EU')
```

- **开启前（V1）**：`FileScan orders` → **`Exchange hashpartitioning(region)`** → `SortMergeJoin` ← **`Exchange hashpartitioning(region)`** ← `FileScan line_items`（两边全表 Shuffle）。
- **开启后（V2 SPJ）**：

```mermaid
flowchart TD
    Q["SQL: orders JOIN line_items ON region WHERE region IN ('US','EU')"] --> F["1. FallbackToV1DeltaRelation: 保留为 DataSourceV2Relation"]
    F --> B["2. DeltaScanBuilder: 接收列裁剪与下推过滤 region IN ('US','EU')"]
    B --> S["3. DeltaBatchScan.selectedFiles: 通过 DeltaLog 裁剪掉非 US/EU 文件"]
    S --> G["4. 按 projectedPartitionFields (region) 分组 -> US、EU 分片"]
    G --> K["5. 向 Spark 汇报 KeyGroupedPartitioning(identity(region), N)"]
    K --> J["6. Spark EnsureRequirements 对齐两表同 key 分片 -> 无 ShuffleExchangeExec!"]
    J --> R["7. Executor 读取 Parquet 数据列 + 拼接日志分区值 -> 输出行/列批"]
```

---

## 3. PR #1 深度走读 / PR #1 Deep Dive (`spj`, `0c05c47bd`)

**PR 链接 / Link**: https://github.com/delta-io/delta/pull/8414
**涉及文件 / Files (5)**: `DeltaSQLConf.scala`、`FallbackToV1Relations.scala`、`DeltaTableV2.scala`、`DeltaScanBuilder.scala`、`DeltaStoragePartitionedJoinSuite.scala`（`+1,363 / -4`）

### 解决的问题 / Problem Solved
- **中文**：打通 Delta Lake 分区表的 V2 SPJ 最小可用闭环，在不影响默认行为的前提下，让 Join / GroupBy on partition columns 消除 Shuffle。
- **English**: Establishes the minimal end-to-end opt-in V2 read path for partitioned Delta tables so joins and aggregations on partition columns eliminate shuffles without affecting default behavior.

### 逐文件改动 / File-by-File Changes
1. **`DeltaSQLConf.scala` (+11)**：新增 `spark.databricks.delta.storagePartitionedJoin.enabled`（默认 `false`），需同时开启 `spark.sql.sources.v2.bucketing.enabled=true`。
2. **`FallbackToV1Relations.scala` (+34/-2)**：新增 `shouldKeepAsV2ForSPJ`：先查廉价配置（避免无谓加载 Snapshot），再确认非 CDC 读取、是分区表、且无可读 DV（PR #1 中 DV 表安全回退 V1）。
3. **`DeltaTableV2.scala` (+11/-2)**：混入 `SupportsRead` 实现 `newScanBuilder` 返回 `DeltaScanBuilder`；将 `timeTravelSpec` 放宽为 `private[delta]`。
4. **`DeltaScanBuilder.scala` (+506，新文件)**：
   - `DeltaScanBuilder`：实现 `SupportsPushDownFilters`（全部 filter 保留为 residual 给 Spark 兜底）与 `SupportsPushDownRequiredColumns`。
   - `DeltaBatchScan`：
     - **活跃事务感知 (`activeTxn` / `checkSchemaOnRead`)**：非时间旅行时若存在本表活跃 `OptimisticTransaction`，复用事务 Snapshot、做 schema 与 Column Mapping 读兼容性校验，并通过 `txn.filesForScan` 记录读取用于冲突检测。
     - **分区列子集 (`projectedPartitionFields`)**：仅对出现在 `readSchema` 中的分区列汇报 `KeyGroupedPartitioning`（对齐 Iceberg `groupingKeyType`）。
     - **过滤器下推 (`selectedFiles`)**：用 `spark.sessionState.conf.resolver` 大小写不敏感解析列名，走 Delta Log 分区裁剪与 Data Skipping。
     - **只从日志读分区值 (`extractPartitionRow`)**：按物理列名从 `AddFile.partitionValues` 取值并按 session 时区 cast，不依赖 Parquet 是否物化分区列（兼容 Column Mapping 与 NULL 分区）。
     - **统计信息 (`estimateStatistics`)**：按 `sum(file.size) * fileCompressionFactor` 汇报字节数，保住小表 Broadcast Join。
     - **值等价 (`equals`/`hashCode`)**：比较表路径、version、`activeTxn`、`tableSchema`、`readSchema`、`pushedFilters.toSet`、`options.asCaseSensitiveMap`、`isSPJEligible`，支持 `ReuseExchange`。
   - `DeltaKeyGroupedInputPartition`：实现 `InputPartition` + `HasPartitionKey`。
   - `DeltaPartitionReaderFactory` & `DeltaBatchPartitionReader`：仅向 `DeltaParquetFileFormat` 请求数据列、过滤分区列 Parquet filter，通过 `UnsafeProjection` 重排列顺序，并在切文件与 `close()` 时关闭 `AutoCloseable` 迭代器。
5. **`DeltaStoragePartitionedJoinSuite.scala` (+805，31 tests)**：覆盖单键/复合键/子集键 SPJ、三表 Join、GroupBy、Outer/Semi Join、不匹配分区值、多类型分区、未物化分区列、时间旅行、DML、各类回退、Broadcast Join、活跃事务、Column Mapping、NULL 分区、大小写不敏感过滤与 `equals`/`hashCode`。

---

## 4. PR #2 深度走读 / PR #2 Deep Dive (`spj-dv`, `bcc9bfc0c`)

**标题 / Title**: `[Spark] Storage-Partitioned Join: support tables with Deletion Vectors`
**涉及文件 / Files (5)**: `DeltaSQLConf.scala`、`FallbackToV1Relations.scala`、`TahoeFileIndex.scala`、`DeltaScanBuilder.scala`、`DeltaStoragePartitionedJoinSuite.scala`（`+290 / -54`）

### 解决的问题 / Problem Solved
- **中文**：现代 Delta 表默认开启 **Deletion Vectors（DV）**（`DELETE`/`UPDATE` 时写位图文件而非重写 Parquet）。PR #1 中凡是有可读 DV 的表都会回退 V1，导致大量真实生产表无法享受 SPJ。本 PR 让 V2 Scan 自己完成 DV 行过滤，不再回退 V1。
- **English**: Modern Delta tables enable **Deletion Vectors (DVs)** by default. In PR #1, any table with readable DVs fell back to V1, disqualifying most production tables from SPJ. This PR filters DV-deleted rows directly in the V2 scan.

### 逐文件改动 / File-by-File Changes
1. **`DeltaSQLConf.scala` (+13/-2)**：新增内部开关 `spark.databricks.delta.storagePartitionedJoin.deletionVectors.enabled`（默认 `true`），出问题时可一键退回 V1 行为。
2. **`FallbackToV1Relations.scala` (+6/-2)**：放开 DV 限制——仅当 `DELTA_STORAGE_PARTITIONED_JOIN_DELETION_VECTORS_ENABLED` 为 `false` 且表有可读 DV 时才回退 V1。
3. **`TahoeFileIndex.scala` (+30/-17)**：
   - **避免代码重复**：将原来写在 `TahoeFileIndex.createFileStatusWithMetadata` 中的“构造每文件常量元数据 Map”逻辑抽成公共静态方法 **`TahoeFileIndex.constantMetadataForFile(addFile, rowIndexFilters)`**。
   - 该 Map 包含：`RowId.BASE_ROW_ID`、`DefaultRowCommitVersion`、以及（若文件有 DV）`FILE_ROW_INDEX_FILTER_ID_ENCODED`（Base64 序列化 DV 描述符）和 `FILE_ROW_INDEX_FILTER_TYPE`（默认 `IF_CONTAINED`）。V1 和 V2 共用同一份逻辑。
4. **`DeltaScanBuilder.scala` (+127/-20)**：
   - **`DeltaBatchScan.hasDeletionVectors`**：复刻 V1 `PreprocessTableWithDVs` 优化——只有当表 DV 可读 **且** `selectedFiles.exists(_.deletionVector != null)` 时才开启 DV 过滤路径（如果表启用了 DV 特性但本次裁剪后选中的文件都不含 DV，则零额外开销！）。
   - **`DeltaScanFileInfo`**：新增 `constantMetadata: Map[String, Any]` 字段，写入 `PartitionedFile.otherConstantMetadataColumnValues`。
   - **`DeltaPartitionReaderFactory`**：
     - 当 `deletionVectorTablePath` 有值时，调用 `format.copyWithDVInfo(tablePath, optimizationsEnabled = useMetadataRowIndex)` 切换到 DV-aware 的 `DeltaParquetFileFormat`。
     - 向文件 reader 额外请求两个内部列（`deletionVectorColumns`）：`_tmp_metadata_row_index`（仅当 `useMetadataRowIndex=true` 时，利用 Parquet 原生行号）和 `is_row_deleted`（由 `DeltaParquetFileFormat` 根据每文件 DV 计算）。
     - `isRowDeletedOrdinal` 记录 `is_row_deleted` 在 `fileOutputSchema` 中的下标；`outputExpressions` 输出投影会丢弃这两个内部列，只返回 `readSchema`。
   - **`DeltaBatchPartitionReader`**：
     - 在 `next()` 中循环推进并跳过 `row.getByte(isRowDeletedOrdinal) != RowIndexFilter.KEEP_ROW_VALUE` 的行，同时将合法行缓存到 `currentRow`（顺便让 `get()` 严格幂等！）。
5. **`DeltaStoragePartitionedJoinSuite.scala` (+151/-10，新增 9 个测试变体)**：
   - 2×2 矩阵测试（`useMetadataRowIndex = true/false` × `vectorized = true/false`）验证 SPJ 正确过滤 DV 删除行且无 Shuffle；
   - 多次 `DELETE` + `UPDATE` 后的 SPJ；部分分区含 DV + 分区过滤；表开 DV 但无实际 DV 文件（零开销路径）；DV + Column Mapping；关闭 `deletionVectors.enabled` 时安全回退 V1。

---

## 5. PR #3 深度走读 / PR #3 Deep Dive (`spj-metadata`, `5356843b4`)

**标题 / Title**: `[Spark] Storage-Partitioned Join: support the _metadata column and row tracking fields`
**涉及文件 / Files (6)**: `DeltaAnalysis.scala`、`FallbackToV1Relations.scala`、`DeltaTableV2.scala`、`DeltaSQLConf.scala`、`DeltaScanBuilder.scala`、`DeltaStoragePartitionedJoinSuite.scala`（`+502 / -43`）

### 解决的问题 / Problem Solved
- **中文**：
  1. Spark/Delta 用户经常查询 `_metadata.file_path`、`_metadata.file_size`、`_metadata.row_index`，以及开启 Row Tracking 后的 `_metadata.row_id`、`_metadata.row_commit_version` 等隐藏列。此前 `DeltaTableV2` 未实现 `SupportsMetadataColumns`，走 V2 路径查询 `_metadata` 会直接报列不存在！
  2. 更微妙的交互问题：当 `DeltaTableV2` 暴露了 `_metadata` 列后，执行 `DELETE FROM t WHERE _metadata.file_path = ...` 或 `UPDATE` 时，Spark 会先在 V2 关系上解析 `_metadata`，随后 `DeltaAnalysis` 把 DML 目标表转回 V1 `LogicalRelation`。如果不把表达式里的 V2 `_metadata` 引用改写成 V1 `_metadata` 属性，DML 会解析失败！
- **English**:
  1. Queries selecting `_metadata` fields (`file_path`, `file_size`, `row_index`, and Row Tracking fields `row_id`, `row_commit_version`) failed on the V2 path because `DeltaTableV2` did not implement `SupportsMetadataColumns`.
  2. Subtle DML interaction: once `DeltaTableV2` exposes `_metadata`, `DELETE`/`UPDATE` statements referencing `_metadata` resolve it against the V2 relation before `DeltaAnalysis` converts the DML target back to V1. Without rewriting those attribute references to V1's metadata attribute, DML breaks.

### 逐文件改动 / File-by-File Changes
1. **`FallbackToV1Relations.scala` (+19/-4)**：抽出 `private[delta] def isTableEligibleForV2Read(d: DeltaTableV2)`，供 `FallbackToV1DeltaRelation` 和 `DeltaTableV2.metadataColumns()` 共用，保证“只有走 V2 的表才在 V2 上暴露 `_metadata`”。
2. **`DeltaTableV2.scala` (+27/-4)**：
   - 混入 `SupportsMetadataColumns`，实现 `metadataColumns()`：当 `tableExists && isTableEligibleForV2Read(this)` 时，从 `DeltaParquetFileFormat(protocol, metadata).createFileMetadataCol().dataType` 取得与 V1 **完全一致的 `_metadata` 结构体类型**并暴露出去；否则返回空数组（走原来的 V1 解析逻辑）。
3. **`DeltaScanBuilder.scala` (+209/-22)**：
   - **用户列优先**：`metadataStruct` 先检查 `dataSchema.fieldNames.contains("_metadata")`，若表本身有同名用户列则用户列优先，不把它当隐藏元数据列。
   - **请求底层额外列 (`metadataFileColumns`)**：
     - 请求 `row_index` 或 `row_id` 时，向 Parquet 请求 `RowIndexField`（若 DV 已经请求过则自动去重，不重复请求）；
     - 请求 `row_id` / `row_commit_version` 时，通过 `materializedColumn` 按物化物理列名（保留内部列 Spark metadata 以兼容 Column Mapping）向 Parquet 请求物化隐藏列。
   - **每文件常量元数据 (`ConstantMetadata`)**：复用 `parquetFormat.fileConstantMetadataExtractors` 与 `FileFormat.updateMetadataInternalRow`，每打开一个新文件只算一次 `constantMetadataRow`（包含 `file_path`、`file_size`、`base_row_id`、`default_row_commit_version` 等）。
   - **结构体构造 (`outputExpressions`)**：在 `JoinedRow(fileRow, constantMetadataRow)` 上构造 `CreateNamedStruct`：
     - `row_index` → 读取 Parquet 行号列；
     - `row_id` → 复刻 V1 `GenerateRowIDs`：`Coalesce(物化 row_id, Add(base_row_id, row_index))`；
     - `row_commit_version` → `Coalesce(物化 version, default_row_commit_version)`；
     - 其他常量字段 → 直接引用 `constantMetadataRow`。
   - **过滤掉 `_metadata` 的 Parquet filter**：在 `dataFilters` 中排除引用 `_metadata` 或 `_metadata.*` 的过滤条件，交由 Spark 在 Scan 之后精确过滤。
4. **`DeltaAnalysis.scala` (+100/-9)**：
   - `toV1FileMetadataAttribute`：若 `v2Relation.output` 里已包含 V2 `_metadata` 属性，在 `fromV2Relation` 转 V1 时原地替换为 V1 的 `createFileMetadataCol()`（保持相同 `ExprId` 和 `qualifier`）。
   - `toV1WithMetadataReferences`：在 `DeleteFromTable` 和 `UpdateTable` 规则中，把目标表 `metadataOutput` 里的 V2 `_metadata` 属性映射到新 V1 `LogicalRelation.metadataOutput` 的属性，并改写 `condition` 和 `assignments` 中的引用。
5. **`DeltaStoragePartitionedJoinSuite.scala` (+187，新增 13 个测试变体)**：
   - `_metadata` 文件级字段与 V1 结果逐行比对；同名用户列 `_metadata` 遮蔽隐藏列；SPJ Join 中 select `_metadata` 不触发 Shuffle；DV 表上的 `_metadata.row_index`（`useMetadataRowIndex=true/false`）；Row Tracking 2×2 矩阵（`columnMapping=none/name` × `deletionVectors=false/true`）；非分区表 `_metadata` 仍走 V1；CDC 读取在 SPJ 开启时正常工作；DML（`DELETE`/`UPDATE`）按 `_metadata` 过滤（含/不含 DV）。

---

## 6. PR #4 深度走读 / PR #4 Deep Dive (`spj-dpp`, `2f062f2cc`)

**标题 / Title**: `[Spark] Storage-Partitioned Join: dynamic partition pruning for the V2 scan`
**涉及文件 / Files (2)**: `DeltaScanBuilder.scala`、`DeltaStoragePartitionedJoinSuite.scala`（`+224 / -12`）

### 解决的问题 / Problem Solved
- **中文**：在星型模型查询（大事实表 Join 带过滤条件的小维表）中，V1 扫描支持 Spark **动态分区裁剪（DPP）**，运行时只读取维表命中的少量分区。V2 Scan 必须实现 `SupportsRuntimeV2Filtering`，否则就会扫描事实表的全部分区导致严重性能退化。
- **English**: In star-schema queries (large fact table joined with a filtered dimension table), V1 scans support Spark **Dynamic Partition Pruning (DPP)** to skip unreferenced partitions at runtime. Without `SupportsRuntimeV2Filtering`, the V2 scan would read every partition of the fact table.

### 逐文件改动 / File-by-File Changes
1. **`DeltaScanBuilder.scala` (+88/-12)**：
   - `DeltaBatchScan` 混入 `SupportsRuntimeV2Filtering`。
   - **`filterAttributes()`**：返回 `projectedPartitionColumns.map(FieldReference.column)`——只暴露投影中的分区列，明确不接受数据列运行时过滤（因为数据列裁剪需要解析统计信息）。
   - **`filter(predicates: Array[V2Predicate])`**：
     - 将 V2 `Predicate` 经 `PredicateUtils.toV1` → `DeltaSourceUtils.translateFilters` 转为 Catalyst 表达式，用 `resolver` 绑定到 `metadata.partitionSchema` 属性；无法翻译或涉及非分区列的谓词安全忽略（Join 仍会保证最终结果正确）。
     - 用 `Predicate.createInterpreted` 在每个文件的 `partitionValues` 上求值裁剪，保存结果到 `@volatile private var runtimeFilteredPartitions`，并打印结构化日志 `"Runtime filtering kept N of M files"`。
     - **关键不变量**：裁剪后剩余的分区键一定是原汇报键的子集（不修改已汇报的 `outputPartitioning()` 和 `estimateStatistics()`，Spark 会自动为缺失的 key 补空分区）。
     - **同步更新 `equals`/`hashCode`**：维护 `@volatile private var appliedRuntimePredicates: Set[V2Predicate]`，纳入 `equals`/`hashCode`，防止带不同运行时过滤条件的两个扫描被 `ReuseExchange` 错误复用！
2. **`DeltaStoragePartitionedJoinSuite.scala` (+148/-1，新增 6 个测试)**：
   - Broadcast Join 中的 DPP；无 Shuffle SPJ Join 中的 DPP（配合 `reuseBroadcastOnly=false`）；DPP 裁剪掉全部 100% 分区返回空结果；DV 表上的 DPP；带类型分区列 + Column Mapping 的 DPP；数据列或关闭 DPP 时不触发动态裁剪。

---

## 7. PR #5 深度走读 / PR #5 Deep Dive (`spj-packing`, `7ead2990e`)

**标题 / Title**: `[Spark] Storage-Partitioned Join: pack and split files in V2 scans without SPJ`
**涉及文件 / Files (3)**: `DeltaSQLConf.scala`、`DeltaScanBuilder.scala`、`DeltaStoragePartitionedJoinSuite.scala`（`+238 / -22`）

### 解决的问题 / Problem Solved
- **中文**：在 PR #1–#4 中，当查询**没有投影任何分区列**（例如 `SELECT sum(amount) FROM partitioned_table`）时，`isSPJEligible = false`（汇报 `UnknownPartitioning`），此时逻辑是“**1 个文件 = 1 个 InputPartition**”。这会导致两个严重问题：
  1. **小文件风暴**：如果有 10 万个 10KB 小文件，会启动 10 万个 Spark Task，调度开销巨大；
  2. **大文件长尾**：如果有一个 2GB Parquet 文件，整个文件只能由 1 个 Task 串行读完，无法并行切分。
  本 PR 在非 SPJ 路径复刻 V1 的文件切分与合并（Packing & Splitting）。
- **English**: When a query on a partitioned table does not project any partition column (`isSPJEligible = false`, `UnknownPartitioning`), PRs #1–#4 created **1 InputPartition per file**. This caused task explosion on many small files and single-task bottlenecks on large files. This PR replicates V1's file splitting and bin-packing for non-SPJ V2 scans.

### 逐文件改动 / File-by-File Changes
1. **`DeltaSQLConf.scala` (+10)**：新增内部开关 `spark.databricks.delta.storagePartitionedJoin.fileSplitting.enabled`（默认 `true`）。
2. **`DeltaScanBuilder.scala` (+136/-22)**：
   - **`DeltaScanFileInfo`**：新增 `start: Long`（字节偏移）和 `length: Long`（字节长度），与整文件大小 `size: Long` 区分开；新增 `toPartitionedFile` 方法构造字节范围对应的 `PartitionedFile`。
   - **可切分判断 (`isSplittable`)**：严格对齐 `DeltaParquetFileFormat.isSplitable`——`!(hasDeletionVectors && !useMetadataRowIndex)`（只有 DV 扫描且关闭 Parquet 原生行号、靠顺序计数算行号时，必须整文件读取，不可切分）。
   - **目标切分大小 (`maxSplitBytes`)**：直接调用 Spark 原生 `FilePartition.maxSplitBytes(spark, selectedFiles.map(_.size + openCostInBytes).sum)`，自动尊重 `maxPartitionBytes`、`openCostInBytes` 和默认并行度。
   - **切分与装箱 (`splitFile` & `packFiles`)**：把大文件按 `maxSplitBytes` 切成多个字节区间（Parquet Reader 会只读 midpoint 落在该区间内的 Row Group），按大小降序排列后交给 Spark 原生 **`FilePartition.getFilePartitions`** 做 Next-Fit Decreasing 装箱打包（同时自动尊重 `spark.sql.files.maxPartitionNum`）。
   - 通过 `IdentityHashMap[PartitionedFile, DeltaScanFileInfo]` 无损把 Spark 返回的 `FilePartition` 映射回 `DeltaKeyGroupedInputPartition`。
3. **`DeltaStoragePartitionedJoinSuite.scala` (+114，新增 4 个测试变体)**：
   - 小文件打包进少量 InputPartition；大文件按 `maxPartitionBytes` 切分为多个字节区间且结果精确一致；DV 文件仅在 `useMetadataRowIndex=true` 时切分、在 `false` 时整文件读取（测试两种开关）。

---

## 8. PR #6 深度走读 / PR #6 Deep Dive (`spj-skew`, `142146712`)

**标题 / Title**: `[Spark] Storage-Partitioned Join: split large partition keys in SPJ scans`
**涉及文件 / Files (3)**: `DeltaSQLConf.scala`、`DeltaScanBuilder.scala`、`DeltaStoragePartitionedJoinSuite.scala`（`+147 / -63`）

### 解决的问题 / Problem Solved
- **中文**：PR #5 只解决了**非 SPJ** 扫描的文件切分。但在 **SPJ 扫描**中，如果某一个热点分区（如 `region = 'US'`）非常大（包含数十 GB 数据），把 `'US'` 的所有文件硬塞进 1 个 `InputPartition` 会导致严重数据倾斜！
  Spark 4.2 的 `KeyedPartitioning` 允许多个 `InputPartition` 拥有**相同的 `partitionKey`**，配合 `spark.sql.sources.v2.bucketing.partiallyClusteredDistribution.enabled` 可以把大分区键拆到多个 Task 并行执行 Join。本 PR 将 PR #5 的切分与打包能力延伸到每个 SPJ 分区键内部！
- **English**: PR #5 only split/packed files for non-SPJ scans. In SPJ scans, a skewed hot key (e.g., `region = 'US'` with 50GB) still landed in a single `InputPartition`. Spark 4.2's `KeyedPartitioning` allows multiple `InputPartition`s with the same key (and `partiallyClusteredDistribution` spreads them across join tasks). This PR applies splitting and packing *within* each SPJ partition key group.

### 逐文件改动 / File-by-File Changes
1. **`DeltaSQLConf.scala` (+6/-3)**：更新 `fileSplitting.enabled` 文档，说明 SPJ 下也在每个分区键内部生效。
2. **`DeltaScanBuilder.scala` (+126/-60)**：
   - **`planPartitionsFor`**：当 `isSPJEligible && fileSplittingEnabled` 时，先按 `projectedPhysicalCols` 分组，再在**每个 key 组内调用 `packFiles(groupFiles)`**，产生多个拥有相同 `key` 的 `DeltaKeyGroupedInputPartition`。
   - **关键不变量修复（DPP + 切分）**：
     - 如果运行时过滤（`filter()`）像 PR #4 那样对剩余文件重新调一次 `planPartitionsFor`，可能会因为重排装箱导致某个 key 的分区数反而变多——这会违反 Spark 对 `KeyGroupedPartitioning` 的契约！
     - 因此本 PR 将 `filter()` 改为：**直接在已规划的 `planInputPartitions()` 中原地过滤每个分片的 `files`，丢弃变空的 `InputPartition`**，并删除了不再需要的 `runtimeFilteredFiles` 字段。这样每个 key 的分区数严格**只减不增**！
     - 日志中的文件数统计也改为按 `path` 去重（切分后的多段同一文件只计 1 次）。
3. **`DeltaStoragePartitionedJoinSuite.scala` (+78/-3，新增 2 个测试)**：
   - SPJ 大分区键被拆分为多个同 key `InputPartition` 且 Join 依然无 Shuffle、结果正确；
   - 带切分分区的 SPJ 扫描上执行 DPP，验证裁剪后结果与分区数行为正确。

---

## 9. PR #7 深度走读 / PR #7 Deep Dive (`spj-columnar`, `9ac3b5e4d`)

**标题 / Title**: `[Spark] Storage-Partitioned Join: columnar reads in the V2 scan`
**涉及文件 / Files (3)**: `DeltaSQLConf.scala`、`DeltaScanBuilder.scala`、`DeltaStoragePartitionedJoinSuite.scala`（`+220 / -4`）

### 解决的问题 / Problem Solved
- **中文**：PR #1–#6 始终通过 `OPTION_RETURNING_BATCH -> "false"` 强制 Parquet 逐行返回 `InternalRow`，在大表扫描时吞吐显著低于 V1 的 Parquet 向量化列式读取。本 PR 为 V2 Scan 补齐零拷贝列式向量化读取，追平 V1 扫描吞吐。
- **English**: PRs #1–#6 forced row-by-row reading (`OPTION_RETURNING_BATCH -> "false"`), leaving significant Parquet scan throughput on the table compared to V1's vectorized reader. This PR adds zero-copy columnar batch reading to match V1 scan speed.

### 逐文件改动 / File-by-File Changes
1. **`DeltaSQLConf.scala` (+10)**：新增内部开关 `spark.databricks.delta.storagePartitionedJoin.columnarReads.enabled`（默认 `true`）。
2. **`DeltaScanBuilder.scala` (+112/-4)**：
   - **`DeltaBatchScan.columnarReads`**：严格对齐 V1 `FileSourceScanExec` 的启用条件：
     1. `columnarReads.enabled = true`；
     2. 无 DV 文件（`!hasDeletionVectors`）且不读 `_metadata` 列（`!readsMetadataColumn`）——这两者需要逐行过滤或拼装；
     3. 开启 whole-stage codegen（`conf.wholeStageEnabled`）且字段数未超限（`!WholeStageCodegenExec.isTooManyFields(conf, readSchema)`）；
     4. `new DeltaParquetFileFormat(protocol, metadata).supportBatch(spark, readSchema)` 为 `true`（向量化开关开启且所有列类型支持向量化，例如非复杂嵌套类型）。
   - **`columnarSupportMode()`**：根据 `columnarReads` 返回 `SUPPORTED` 或 `UNSUPPORTED`。
   - **`DeltaPartitionReaderFactory`**：
     - 将 `OPTION_RETURNING_BATCH -> columnarReads.toString` 传给 `buildReaderWithPartitionValues`；
     - 预计算 `batchColumnOrdinals: Array[Int]`（每个 `readSchema` 列在文件输出 `ColumnarBatch` 中的列下标）；
     - 实现 `supportColumnarReads` 与 `createColumnarReader`。
   - **`DeltaColumnarPartitionReader`（新类）**：
     - 顺序遍历分片内的文件，从 Parquet 向量化 reader 取出 `ColumnarBatch`，用 **`new ColumnarBatch(columnOrdinals.map(batch.column), batch.numRows())`** 直接重排列向量引用（**零内存拷贝**），并在切文件与 `close()` 时关闭 `AutoCloseable` 迭代器。
3. **`DeltaStoragePartitionedJoinSuite.scala` (+102，新增 2 个测试)**：
   - 验证满足条件时 `BatchScanExec.supportsColumnar == true`、走向量化读取且结果与 V1 一致（含列顺序重排）；
   - 验证不满足条件时（DV 表、读 `_metadata`、复杂类型、关闭 `columnarReads.enabled` 或关闭 Parquet 向量化）自动安全回退到行式读取。

---

## 10. PR #8 深度走读 / PR #8 Deep Dive (`spj-metrics`, `0d73e982f`)

**标题 / Title**: `[Spark] Storage-Partitioned Join: scan metrics for the V2 scan`
**涉及文件 / Files (2)**: `DeltaScanBuilder.scala`、`DeltaStoragePartitionedJoinSuite.scala`（`+145 / -2`）

### 解决的问题 / Problem Solved
- **中文**：V1 `FileSourceScanExec` 在 Spark SQL UI 上会展示 `number of files read`、`size of files read`、`number of partitions read`，帮助用户直观确认分区裁剪和 DPP 是否生效。V2 `BatchScanExec` 默认没有这些指标，可观测性不如 V1。
- **English**: V1 `FileSourceScanExec` displays `numFiles`, `filesSize`, and `numPartitions` in the Spark SQL UI so users can verify pruning and DPP. V2 `BatchScanExec` lacks these unless reported via Spark's custom metrics API.

### 逐文件改动 / File-by-File Changes
1. **`DeltaScanBuilder.scala` (+75/-2)**：
   - 新增 **`DeltaScanMetrics`** 及 4 个顶层无参构造的 `CustomMetric` 类（Spark 按类名反射实例化聚合器）：
     - `DeltaScanNumFilesMetric`（`numFiles`: `"number of files read"`）
     - `DeltaScanFilesSizeMetric`（`filesSize`: `"size of files read"`，用 `Utils.bytesToString` 格式化展示）
     - `DeltaScanNumPartitionsMetric`（`numPartitions`: `"number of partitions read"`）
     - `DeltaScanNumDeletedRowsSkippedMetric`（`numDeletedRowsSkipped`: `"number of rows skipped by deletion vectors"`）
   - **`DeltaBatchScan.reportDriverMetrics()`**：Spark 在运行时过滤（DPP）完成后调用。遍历 `planInputPartitions()` 中的所有 `DeltaScanFileInfo`，**按 `path` 去重**（切分文件只计一次），汇报精准的 `numFiles`、`filesSize` 和去重后的 `numPartitions`。
   - **`DeltaBatchPartitionReader.currentMetricsValues()`**：在跳过 DV 删除行时累加 `numDeletedRowsSkipped` 并实时上报为任务级指标。
2. **`DeltaStoragePartitionedJoinSuite.scala` (+72/-1，新增 2 个测试)**：
   - 验证普通/切分扫描上报的 `numFiles`、`filesSize`、`numPartitions` 与 V1 一致；
   - 验证 DPP 之后指标反映裁剪后的文件数与分区数，以及 DV 表的 `numDeletedRowsSkipped` 精确等于被删行数。

---

## 11. PR #9 深度走读 / PR #9 Deep Dive (`spj-rowcount`, `c3971d79d`)

**标题 / Title**: `[Spark] Storage-Partitioned Join: report a row count with the cost-based optimizer`
**涉及文件 / Files (2)**: `DeltaScanBuilder.scala`、`DeltaStoragePartitionedJoinSuite.scala`（`+72 / -8`）

### 解决的问题 / Problem Solved
- **中文**：PR #1 中 `estimateStatistics()` 只汇报了 `sizeInBytes()`，而 `numRows()` 始终返回 `OptionalLong.empty()`，因为默认调用 `filesForScan` 不会解析每文件的统计 JSON（解析 JSON 有额外 CPU 开销）。但如果用户明确开启了 **CBO（`spark.sql.cbo.enabled=true`）** 或 `planStatsEnabled`，优化器需要 `numRows()` 来估算基数并决定更优 Join 顺序。
- **English**: PR #1 only reported `sizeInBytes()` and left `numRows()` empty to avoid parsing per-file stats JSON by default. When users explicitly enable **CBO (`spark.sql.cbo.enabled=true`)** or `planStatsEnabled`, the optimizer needs `numRows()` for cardinality estimation.

### 逐文件改动 / File-by-File Changes
1. **`DeltaScanBuilder.scala` (+35/-8)**：
   - **`reportRowCount`**：仅当 `conf.cboEnabled || conf.planStatsEnabled` 为 `true` 时开启，默认关闭，保证未开 CBO 时零性能开销。
   - **`selectedFiles`**：调用 `filesForScan(catalystFilters, keepNumRecords = reportRowCount)`。
   - **`scanStatistics`**：若 `reportRowCount` 为真，取所有选中文件的 `AddFile.numLogicalRecords`（自动扣除 DV 删除的行数）；仅当**每一个**选中文件都有记录数统计时才汇报总和（`OptionalLong.of(counts.map(_.get).sum)`），否则保守返回 `OptionalLong.empty()` 避免给出低估的错误基数。
2. **`DeltaStoragePartitionedJoinSuite.scala` (+45，新增 1 个综合测试)**：
   - 验证 CBO 关闭时 `numRows` 为空；CBO 开启时上报精确行数；含 DV 删除行时上报扣除删除行后的逻辑行数；存在缺失统计的文件时保守返回空。

---

## 12. 自审记录、优化建议与测试验证 / Self-Review & Verification

### 12.1 已完成修复 / Fixes Already Applied
1. **过滤器列名大小写解析一致（PR #1）**：`DeltaBatchScan.selectedFiles` 改用 `spark.sessionState.conf.resolver`，与 PR #4 的 `filter()` 保持一致，并补充单测。
2. **`DeltaBatchScan` 值等价（PR #1 & PR #4）**：实现 `equals`/`hashCode`（使用 `options.asCaseSensitiveMap`，PR #4 中纳入 `appliedRuntimePredicates`），并补充单测。
3. **同步最新 `origin/master`**：rebase 前进 503 commits，解决 `DeltaAnalysis.scala` 1 行 import 冲突，确认与上游 `org.apache.spark.sql.delta.v2.read.DeltaV2ScanBuilder` 无包名/类名冲突。

### 12.2 PR #1 二次深度 Review 发现（供评估是否继续打磨 PR #1）

#### 可简化与去重项 / Simplification & Redundancy Findings
1. **`DeltaBatchPartitionReader.get()` 幂等性契约与 `next()` 冗余分支**（中高优先级）：
   - PR #1 中 `get()` 直接调用了 `currentFileReader.get.next()`，违反 Spark `PartitionReader.get()` 的幂等契约（多次调用 `get()` 会消费下一行；PR #2 已改为在 `next()` 缓存 `currentRow`，建议直接前移到 PR #1）。同时 `next()` 里的 `if (currentFileReader.exists(_.hasNext)) true else advanceToNextFile()` 可直接简化为 `advanceToNextFile()`。
2. **重复构造 `partitionNames` 小写集合 & `toLowerCase(Locale.ROOT)`**（中优先级）：
   - `DeltaPartitionReaderFactory` 中 `readDataSchema` 和 `dataFilters` 各构造了一遍 `partitionSchema.fieldNames.map(_.toLowerCase(Locale.ROOT)).toSet`（且出现两次 `scalastyle:off caselocale`）；`DeltaBatchScan` 也手写了 `readFieldNamesLower`。统一用 `spark.sessionState.conf.resolver` 既去重又正确支持 `spark.sql.caseSensitive=true`。
3. **`planPartitions` 参数与分组键冗余**（低优先级）：
   - `planPartitions(groups: Seq[(Map[String, String], Seq[AddFile])])` 的 tuple 第一个元素在函数体内完全未使用，可直接简化为 `Seq[Seq[AddFile]]`；且 `isSPJEligible == false` 时可直接用 `InternalRow.empty` 替代每次构造 0 列 `GenericInternalRow`。
   - 同组内 `extractPartitionRow` 对每个文件重复创建 `Cast(Literal(...)).eval()`，若分组键等于全部分区列（最常见情况），每组只需算一次并复用。
4. **`DeltaScanFileInfo.modificationTime` 在 PR #1 中未被传入 `PartitionedFile`**（低优先级）：
   - `DeltaScanFileInfo` 保存了 `modificationTime`，但 `advanceToNextFile()` 构造 `PartitionedFile` 时未传 `modificationTime` 与 `fileSize`（可顺手传入，与 PR #3 保持一致）。
5. **微小清理**：
   - `DeltaScanBuilder` 混入了 `with DeltaLogging` 但未使用；
   - `DeltaPartitionReaderFactory` 中 `private val parquetFormat` 仅在 Driver 构造 `readerBuilder` 时用了一次，改成局部变量可避免被序列化到 Executor。

#### PR #1 测试覆盖缺口 / Test Coverage Gaps in PR #1
1. **CDC 读取回退 V1 测试**：`FallbackToV1Relations.scala` 写了 `!CDCReader.isCDCRead(dsv2.options)`，但 PR #1 的 31 个测试里缺少 CDC 测试（目前放在 PR #3）。
2. **数据列过滤 & 混合过滤（分区列 + 数据列）**：缺少 `WHERE id > 10` 及 `WHERE part = 'p1' AND id > 10` 测试，以验证 `dataFilters` 剔除分区列后数据列过滤仍正确工作。
3. **非 SPJ 路径（不投影分区列，如 `SELECT sum(id) FROM t` / `SELECT count(*) FROM t`）**：缺少显式测试验证 `isSPJEligible == false` 时汇报 `UnknownPartitioning` 且结果正确。
4. **非空表过滤后 0 文件命中**（如 `WHERE part = 'nonexistent'`）：验证 `selectedFiles.isEmpty` 路径返回 0 行且无异常。
5. **特殊字符分区值**（空格、`=`、`%20`、中文等）与 `spark.sql.caseSensitive=true` 场景。
6. **`equals`/`hashCode` 的 `isSPJEligible` 与 `activeTxn` 差异分支**。

### 12.3 自动化验证结果 / Automated Verification Results

| 检查项 / Check | 分支 / Branch | 结果 / Result |
|---|---|---|
| `spark/scalastyle` & `spark/Test/scalastyle` | `spj` & `spj-rowcount` | **0 errors, 0 warnings** |
| `Checkstyle` | `spj` & `spj-rowcount` | **No issues found** |
| `DeltaStoragePartitionedJoinSuite` | `spj` (PR #1) | **31 / 31 passed** |
| `DeltaStoragePartitionedJoinSuite` | `spj-rowcount` (Full Stack) | **67 / 67 passed** |

---

## 13. 如何启用与本地测试 / How to Enable & Run Tests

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
