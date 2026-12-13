# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-13 03:11 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/49051013319)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.10× | 1.3% | **PASS** |
| Writes | 1.63× | 1.1% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.89× | 1.3% | **PASS** |
| Writes | 1.20× | 1.8% | **PASS** |
| Autocommit writes | 2.05× | 2.5% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.12× | 1.1% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.07× | 1.1% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.10× | 1.3% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.12× | 1.7% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.58× | 1.1% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.67× | 0.9% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.73× | 1.0% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.54× | 2.1% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.92× | 1.6% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.91× | 1.3% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.92× | 1.2% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.81× | 1.4% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.33× | 1.4% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.38× | 1.7% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.12× | 2.1% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 0.97× | 9.4% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.07× | 1.3% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.02× | 1.1% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.05× | 1.0% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.03× | 1.3% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.11× | 1.9% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.12× | 1.8% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 1.64× | 3.3% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.33× | 23.8% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.79ms | 17.79ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_range_select` | 7.79ms | 8.54ms | 1.1× | 2.0% | PASS |
| mem_reads | `oltp_sum_range` | 7.31ms | 8.21ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_order_range` | 1.99ms | 2.13ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_distinct_range` | 2.65ms | 2.86ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.79ms | 3.66ms | 1.3× | 1.6% | PASS |
| mem_reads | `select_random_points` | 10.48ms | 9.49ms | 0.9× | 1.2% | PASS |
| mem_reads | `select_random_ranges` | 3.15ms | 3.26ms | 1.0× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 4.79ms | 6.71ms | 1.4× | 0.6% | PASS |
| mem_reads | `groupby_scan` | 21.39ms | 22.59ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 4.18ms | 6.02ms | 1.4× | 1.9% | PASS |
| mem_reads | `index_join_scan` | 2.26ms | 4.04ms | 1.8× | 3.1% | PASS |
| mem_reads | `types_table_scan` | 760.99ms | 502.89ms | 0.7× | 0.3% | PASS |
| mem_reads | `table_scan` | 862.94ms | 582.12ms | 0.7× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 72.21ms | 79.72ms | 1.1× | 1.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 108.18ms | 158.46ms | 1.5× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 9.67ms | 16.11ms | 1.7× | 0.4% | PASS |
| mem_writes | `oltp_update_index` | 34.89ms | 62.46ms | 1.8× | 0.9% | PASS |
| mem_writes | `oltp_update_non_index` | 22.94ms | 35.83ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_delete_insert` | 29.74ms | 45.93ms | 1.5× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 14.65ms | 27.23ms | 1.9× | 1.6% | PASS |
| mem_writes | `types_delete_insert` | 16.05ms | 19.70ms | 1.2× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 42.34ms | 63.24ms | 1.5× | 1.6% | PASS |
| file_reads | `oltp_point_select` | 36.79ms | 22.28ms | 0.6× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 9.81ms | 8.99ms | 0.9× | 2.2% | PASS |
| file_reads | `oltp_sum_range` | 9.23ms | 8.68ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 2.21ms | 2.16ms | 1.0× | 2.2% | PASS |
| file_reads | `oltp_distinct_range` | 2.89ms | 2.89ms | 1.0× | 1.6% | PASS |
| file_reads | `oltp_index_scan` | 5.02ms | 4.20ms | 0.8× | 1.6% | PASS |
| file_reads | `select_random_points` | 12.98ms | 10.18ms | 0.8× | 1.2% | PASS |
| file_reads | `select_random_ranges` | 5.36ms | 3.79ms | 0.7× | 1.6% | PASS |
| file_reads | `covering_index_scan` | 7.10ms | 7.30ms | 1.0× | 0.9% | PASS |
| file_reads | `groupby_scan` | 22.04ms | 22.73ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 5.50ms | 6.65ms | 1.2× | 2.1% | PASS |
| file_reads | `index_join_scan` | 2.66ms | 4.46ms | 1.7× | 3.6% | PASS |
| file_reads | `types_table_scan` | 770.96ms | 506.73ms | 0.7× | 0.6% | PASS |
| file_reads | `table_scan` | 923.74ms | 584.67ms | 0.6× | 4.5% | PASS |
| file_reads | `oltp_read_only` | 106.02ms | 89.22ms | 0.8× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 118.14ms | 170.96ms | 1.4× | 0.7% | PASS |
| file_writes | `oltp_insert` | 12.90ms | 18.75ms | 1.5× | 1.6% | PASS |
| file_writes | `oltp_update_index` | 47.97ms | 71.39ms | 1.5× | 1.3% | PASS |
| file_writes | `oltp_update_non_index` | 34.37ms | 40.41ms | 1.2× | 1.5% | PASS |
| file_writes | `oltp_delete_insert` | 41.91ms | 55.18ms | 1.3× | 2.0% | PASS |
| file_writes | `oltp_write_only` | 25.30ms | 35.29ms | 1.4× | 1.6% | PASS |
| file_writes | `types_delete_insert` | 23.96ms | 24.90ms | 1.0× | 1.3% | PASS |
| file_writes | `oltp_read_write` | 55.79ms | 73.36ms | 1.3× | 1.2% | PASS |
| ac_reads | `oltp_point_select` | 23.10ms | 22.93ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_range_select` | 8.74ms | 9.18ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 7.99ms | 8.80ms | 1.1× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 2.14ms | 2.22ms | 1.0× | 2.1% | PASS |
| ac_reads | `oltp_distinct_range` | 2.82ms | 2.95ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 3.66ms | 4.27ms | 1.2× | 1.9% | PASS |
| ac_reads | `select_random_points` | 11.51ms | 10.06ms | 0.9× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 3.95ms | 3.79ms | 1.0× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 5.60ms | 7.28ms | 1.3× | 0.6% | PASS |
| ac_reads | `groupby_scan` | 21.79ms | 22.69ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 4.78ms | 6.47ms | 1.4× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 2.56ms | 4.35ms | 1.7× | 2.8% | PASS |
| ac_reads | `types_table_scan` | 756.35ms | 501.56ms | 0.7× | 0.3% | PASS |
| ac_reads | `table_scan` | 859.62ms | 576.71ms | 0.7× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 80.22ms | 85.92ms | 1.1× | 0.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.48ms | 13.19ms | 1.6× | 1.7% | PASS |
| ac_writes | `oltp_insert_ac` | 9.50ms | 19.57ms | 2.1× | 1.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.19ms | 27.65ms | 2.7× | 2.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.47ms | 15.68ms | 1.9× | 1.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.17ms | 21.14ms | 2.3× | 1.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.26ms | 21.19ms | 2.3× | 2.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.41ms | 16.52ms | 2.0× | 2.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.86ms | 25.55ms | 2.2× | 2.1% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.21ms | 25.16ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_range_select` | 12.43ms | 11.51ms | 0.9× | 1.0% | PASS |
| mem_reads | `oltp_sum_range` | 12.34ms | 10.96ms | 0.9× | 1.2% | PASS |
| mem_reads | `oltp_order_range` | 2.49ms | 2.46ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.15ms | 3.20ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 2.93ms | 4.71ms | 1.6× | 1.3% | PASS |
| mem_reads | `select_random_points` | 18.74ms | 17.14ms | 0.9× | 1.5% | PASS |
| mem_reads | `select_random_ranges` | 4.90ms | 4.54ms | 0.9× | 1.1% | PASS |
| mem_reads | `covering_index_scan` | 4.82ms | 7.07ms | 1.5× | 0.7% | PASS |
| mem_reads | `groupby_scan` | 23.85ms | 24.38ms | 1.0× | 0.3% | PASS |
| mem_reads | `index_join` | 9.48ms | 7.68ms | 0.8× | 1.3% | PASS |
| mem_reads | `index_join_scan` | 2.78ms | 5.51ms | 2.0× | 1.7% | PASS |
| mem_reads | `types_table_scan` | 791.14ms | 588.74ms | 0.7× | 1.0% | PASS |
| mem_reads | `table_scan` | 875.20ms | 659.28ms | 0.8× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 95.96ms | 97.69ms | 1.0× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 147.95ms | 198.12ms | 1.3× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 11.69ms | 24.04ms | 2.1× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 47.01ms | 93.26ms | 2.0× | 0.6% | PASS |
| mem_writes | `oltp_update_non_index` | 33.28ms | 55.00ms | 1.7× | 2.1% | PASS |
| mem_writes | `oltp_delete_insert` | 36.93ms | 64.77ms | 1.8× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 19.42ms | 38.05ms | 2.0× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 27.74ms | 33.16ms | 1.2× | 0.9% | PASS |
| mem_writes | `oltp_read_write` | 65.76ms | 90.91ms | 1.4× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 46.70ms | 29.73ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 14.20ms | 12.05ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 14.13ms | 11.55ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 2.70ms | 2.52ms | 0.9× | 1.9% | PASS |
| file_reads | `oltp_distinct_range` | 3.38ms | 3.24ms | 1.0× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 5.13ms | 5.09ms | 1.0× | 0.8% | PASS |
| file_reads | `select_random_points` | 21.07ms | 17.59ms | 0.8× | 1.6% | PASS |
| file_reads | `select_random_ranges` | 7.07ms | 5.07ms | 0.7× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 7.14ms | 7.73ms | 1.1× | 0.9% | PASS |
| file_reads | `groupby_scan` | 24.11ms | 24.73ms | 1.0× | 0.5% | PASS |
| file_reads | `index_join` | 11.01ms | 8.33ms | 0.8× | 1.9% | PASS |
| file_reads | `index_join_scan` | 3.13ms | 5.58ms | 1.8× | 3.2% | PASS |
| file_reads | `types_table_scan` | 796.41ms | 589.85ms | 0.7× | 2.1% | PASS |
| file_reads | `table_scan` | 913.61ms | 660.28ms | 0.7× | 3.9% | PASS |
| file_reads | `oltp_read_only` | 133.33ms | 106.73ms | 0.8× | 1.3% | PASS |
| file_writes | `oltp_bulk_insert` | 164.13ms | 214.21ms | 1.3× | 1.0% | PASS |
| file_writes | `oltp_insert` | 15.70ms | 29.09ms | 1.9× | 1.8% | PASS |
| file_writes | `oltp_update_index` | 68.83ms | 113.66ms | 1.7× | 1.8% | PASS |
| file_writes | `oltp_update_non_index` | 53.04ms | 69.32ms | 1.3× | 1.6% | PASS |
| file_writes | `oltp_delete_insert` | 61.29ms | 83.50ms | 1.4× | 1.5% | PASS |
| file_writes | `oltp_write_only` | 35.94ms | 49.79ms | 1.4× | 2.4% | PASS |
| file_writes | `types_delete_insert` | 45.44ms | 41.66ms | 0.9× | 3.6% | PASS |
| file_writes | `oltp_read_write` | 82.17ms | 101.68ms | 1.2× | 1.6% | PASS |
| ac_reads | `oltp_point_select` | 32.72ms | 29.97ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 13.46ms | 12.20ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_sum_range` | 13.30ms | 11.60ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_order_range` | 2.65ms | 2.56ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_distinct_range` | 3.31ms | 3.29ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 3.82ms | 5.27ms | 1.4× | 1.6% | PASS |
| ac_reads | `select_random_points` | 20.62ms | 17.95ms | 0.9× | 1.1% | PASS |
| ac_reads | `select_random_ranges` | 5.95ms | 5.13ms | 0.9× | 1.3% | PASS |
| ac_reads | `covering_index_scan` | 5.73ms | 7.82ms | 1.4× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 24.07ms | 24.72ms | 1.0× | 0.3% | PASS |
| ac_reads | `index_join` | 11.15ms | 8.55ms | 0.8× | 1.9% | PASS |
| ac_reads | `index_join_scan` | 3.11ms | 5.91ms | 1.9× | 3.6% | PASS |
| ac_reads | `types_table_scan` | 791.74ms | 599.77ms | 0.8× | 2.6% | PASS |
| ac_reads | `table_scan` | 903.03ms | 657.53ms | 0.7× | 3.7% | PASS |
| ac_reads | `oltp_read_only` | 106.37ms | 103.78ms | 1.0× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.13ms | 12.72ms | 1.4× | 1.1% | PASS |
| ac_writes | `oltp_insert_ac` | 10.49ms | 19.24ms | 1.8× | 2.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.71ms | 32.37ms | 3.0× | 1.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.90ms | 16.74ms | 1.9× | 1.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.23ms | 25.97ms | 2.5× | 1.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.05ms | 24.02ms | 2.4× | 1.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.58ms | 17.75ms | 1.9× | 2.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.78ms | 28.86ms | 2.1× | 2.2% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 30.94ms | 30.60ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_range_select` | 13.34ms | 14.24ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 12.82ms | 12.89ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_order_range` | 2.93ms | 3.08ms | 1.1× | 1.7% | PASS |
| mem_reads | `oltp_distinct_range` | 3.85ms | 4.16ms | 1.1× | 1.9% | PASS |
| mem_reads | `oltp_index_scan` | 3.63ms | 5.49ms | 1.5× | 1.7% | PASS |
| mem_reads | `select_random_points` | 20.57ms | 19.19ms | 0.9× | 1.0% | PASS |
| mem_reads | `select_random_ranges` | 5.62ms | 5.54ms | 1.0× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 6.54ms | 9.51ms | 1.5× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 32.69ms | 32.67ms | 1.0× | 1.0% | PASS |
| mem_reads | `index_join` | 10.21ms | 9.35ms | 0.9× | 1.5% | PASS |
| mem_reads | `index_join_scan` | 3.14ms | 5.78ms | 1.8× | 1.8% | PASS |
| mem_reads | `types_table_scan` | 977.95ms | 779.41ms | 0.8× | 0.3% | PASS |
| mem_reads | `table_scan` | 1.11s | 862.00ms | 0.8× | 0.5% | PASS |
| mem_reads | `oltp_read_only` | 119.09ms | 124.66ms | 1.0× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 194.60ms | 266.62ms | 1.4× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 15.59ms | 31.75ms | 2.0× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 55.85ms | 115.06ms | 2.1× | 0.8% | PASS |
| mem_writes | `oltp_update_non_index` | 40.50ms | 68.19ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 45.53ms | 84.85ms | 1.9× | 0.7% | PASS |
| mem_writes | `oltp_write_only` | 23.55ms | 49.47ms | 2.1× | 0.9% | PASS |
| mem_writes | `types_delete_insert` | 32.48ms | 41.78ms | 1.3× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 80.82ms | 116.09ms | 1.4× | 1.4% | PASS |
| file_reads | `oltp_point_select` | 60.88ms | 37.27ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 16.82ms | 15.34ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_sum_range` | 16.25ms | 13.91ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 3.36ms | 3.30ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 4.29ms | 4.33ms | 1.0× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 6.86ms | 6.39ms | 0.9× | 1.4% | PASS |
| file_reads | `select_random_points` | 24.09ms | 20.09ms | 0.8× | 1.2% | PASS |
| file_reads | `select_random_ranges` | 8.86ms | 6.31ms | 0.7× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 9.79ms | 10.32ms | 1.1× | 1.3% | PASS |
| file_reads | `groupby_scan` | 33.12ms | 32.77ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 12.45ms | 10.28ms | 0.8× | 1.2% | PASS |
| file_reads | `index_join_scan` | 3.62ms | 6.19ms | 1.7× | 1.7% | PASS |
| file_reads | `types_table_scan` | 1.00s | 800.62ms | 0.8× | 1.1% | PASS |
| file_reads | `table_scan` | 1.28s | 911.05ms | 0.7× | 1.9% | PASS |
| file_reads | `oltp_read_only` | 170.23ms | 138.82ms | 0.8× | 0.8% | PASS |
| file_writes | `oltp_bulk_insert` | 269.70ms | 343.51ms | 1.3× | 2.5% | PASS |
| file_writes | `oltp_insert` | 30.00ms | 56.94ms | 1.9× | 1.0% | PASS |
| file_writes | `oltp_update_index` | 166.48ms | 209.93ms | 1.3× | 1.8% | PASS |
| file_writes | `oltp_update_non_index` | 149.05ms | 132.06ms | 0.9× | 3.4% | PASS |
| file_writes | `oltp_delete_insert` | 164.81ms | 159.14ms | 1.0× | 1.5% | PASS |
| file_writes | `oltp_write_only` | 122.51ms | 113.07ms | 0.9× | 1.6% | PASS |
| file_writes | `types_delete_insert` | 121.92ms | 91.61ms | 0.8× | 4.5% | PASS |
| file_writes | `oltp_read_write` | 183.16ms | 180.10ms | 1.0× | 3.2% | PASS |
| ac_reads | `oltp_point_select` | 41.49ms | 37.78ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 14.81ms | 15.44ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_sum_range` | 14.30ms | 13.90ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 3.15ms | 3.31ms | 1.1× | 1.8% | PASS |
| ac_reads | `oltp_distinct_range` | 4.04ms | 4.29ms | 1.1× | 1.7% | PASS |
| ac_reads | `oltp_index_scan` | 4.89ms | 6.36ms | 1.3× | 1.0% | PASS |
| ac_reads | `select_random_points` | 22.07ms | 20.14ms | 0.9× | 1.1% | PASS |
| ac_reads | `select_random_ranges` | 6.95ms | 6.28ms | 0.9× | 1.6% | PASS |
| ac_reads | `covering_index_scan` | 7.61ms | 10.17ms | 1.3× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 32.43ms | 32.34ms | 1.0× | 0.6% | PASS |
| ac_reads | `index_join` | 11.41ms | 10.20ms | 0.9× | 1.1% | PASS |
| ac_reads | `index_join_scan` | 3.48ms | 6.17ms | 1.8× | 1.6% | PASS |
| ac_reads | `types_table_scan` | 985.67ms | 784.75ms | 0.8× | 0.5% | PASS |
| ac_reads | `table_scan` | 1.12s | 862.85ms | 0.8× | 0.7% | PASS |
| ac_reads | `oltp_read_only` | 134.58ms | 135.01ms | 1.0× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 32.26ms | 40.72ms | 1.3× | 4.9% | PASS |
| ac_writes | `oltp_insert_ac` | 33.52ms | 56.15ms | 1.7× | 2.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 33.85ms | 69.33ms | 2.0× | 4.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 30.71ms | 47.04ms | 1.5× | 3.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 33.42ms | 58.35ms | 1.7× | 2.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 32.29ms | 56.71ms | 1.8× | 2.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 32.44ms | 45.66ms | 1.4× | 6.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 37.48ms | 63.92ms | 1.7× | 3.4% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.51ms | 29.80ms | 1.1× | 2.0% | PASS |
| mem_reads | `oltp_range_select` | 17.14ms | 17.33ms | 1.0× | 2.1% | PASS |
| mem_reads | `oltp_sum_range` | 14.88ms | 16.61ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_order_range` | 3.07ms | 3.23ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 3.90ms | 4.11ms | 1.1× | 0.6% | PASS |
| mem_reads | `oltp_index_scan` | 3.82ms | 5.04ms | 1.3× | 1.7% | PASS |
| mem_reads | `select_random_points` | 23.25ms | 22.86ms | 1.0× | 3.4% | PASS |
| mem_reads | `select_random_ranges` | 6.17ms | 6.67ms | 1.1× | 1.7% | PASS |
| mem_reads | `covering_index_scan` | 5.95ms | 8.21ms | 1.4× | 1.4% | PASS |
| mem_reads | `groupby_scan` | 30.79ms | 32.99ms | 1.1× | 1.0% | PASS |
| mem_reads | `index_join` | 6.44ms | 9.13ms | 1.4× | 2.0% | PASS |
| mem_reads | `index_join_scan` | 3.34ms | 5.29ms | 1.6× | 4.0% | PASS |
| mem_reads | `types_table_scan` | 878.56ms | 724.58ms | 0.8× | 1.2% | PASS |
| mem_reads | `table_scan` | 1.12s | 808.80ms | 0.7× | 3.7% | PASS |
| mem_reads | `oltp_read_only` | 123.61ms | 131.39ms | 1.1× | 2.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 194.79ms | 247.16ms | 1.3× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 15.19ms | 26.20ms | 1.7× | 1.2% | PASS |
| mem_writes | `oltp_update_index` | 55.11ms | 93.85ms | 1.7× | 2.1% | PASS |
| mem_writes | `oltp_update_non_index` | 43.45ms | 62.66ms | 1.4× | 2.1% | PASS |
| mem_writes | `oltp_delete_insert` | 41.18ms | 70.39ms | 1.7× | 2.1% | PASS |
| mem_writes | `oltp_write_only` | 23.09ms | 42.07ms | 1.8× | 2.0% | PASS |
| mem_writes | `types_delete_insert` | 27.88ms | 36.58ms | 1.3× | 2.0% | PASS |
| mem_writes | `oltp_read_write` | 86.07ms | 115.19ms | 1.3× | 2.3% | PASS |
| file_reads | `oltp_point_select` | 99.18ms | 47.45ms | 0.5× | 1.8% | PASS |
| file_reads | `oltp_range_select` | 25.32ms | 19.47ms | 0.8× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 22.83ms | 18.75ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 3.88ms | 3.44ms | 0.9× | 0.7% | PASS |
| file_reads | `oltp_distinct_range` | 4.72ms | 4.32ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 11.19ms | 6.91ms | 0.6× | 1.3% | PASS |
| file_reads | `select_random_points` | 30.78ms | 25.08ms | 0.8× | 1.4% | PASS |
| file_reads | `select_random_ranges` | 13.43ms | 8.52ms | 0.6× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 13.68ms | 10.18ms | 0.7× | 0.8% | PASS |
| file_reads | `groupby_scan` | 31.56ms | 33.27ms | 1.1× | 0.8% | PASS |
| file_reads | `index_join` | 10.51ms | 10.16ms | 1.0× | 1.8% | PASS |
| file_reads | `index_join_scan` | 4.12ms | 5.44ms | 1.3× | 2.3% | PASS |
| file_reads | `types_table_scan` | 979.58ms | 766.63ms | 0.8× | 1.4% | PASS |
| file_reads | `table_scan` | 1.14s | 825.56ms | 0.7× | 5.2% | PASS |
| file_reads | `oltp_read_only` | 223.53ms | 154.40ms | 0.7× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 252.31ms | 303.16ms | 1.2× | 4.0% | PASS |
| file_writes | `oltp_insert` | 37.60ms | 42.62ms | 1.1× | 12.8% | PASS |
| file_writes | `oltp_update_index` | 169.68ms | 167.14ms | 1.0× | 5.0% | PASS |
| file_writes | `oltp_update_non_index` | 145.97ms | 112.27ms | 0.8× | 10.5% | PASS |
| file_writes | `oltp_delete_insert` | 138.92ms | 126.97ms | 0.9× | 8.3% | PASS |
| file_writes | `oltp_write_only` | 99.04ms | 89.02ms | 0.9× | 6.2% | PASS |
| file_writes | `types_delete_insert` | 96.25ms | 82.77ms | 0.9× | 24.4% | PASS |
| file_writes | `oltp_read_write` | 171.48ms | 177.30ms | 1.0× | 12.9% | PASS |
| ac_reads | `oltp_point_select` | 52.16ms | 47.51ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_range_select` | 19.99ms | 19.60ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_sum_range` | 17.49ms | 18.55ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 3.42ms | 3.45ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 4.28ms | 4.33ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 6.59ms | 6.95ms | 1.1× | 1.6% | PASS |
| ac_reads | `select_random_points` | 27.08ms | 25.85ms | 1.0× | 1.9% | PASS |
| ac_reads | `select_random_ranges` | 8.76ms | 8.62ms | 1.0× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 8.97ms | 10.33ms | 1.2× | 1.1% | PASS |
| ac_reads | `groupby_scan` | 31.16ms | 33.45ms | 1.1× | 0.4% | PASS |
| ac_reads | `index_join` | 8.35ms | 10.71ms | 1.3× | 2.4% | PASS |
| ac_reads | `index_join_scan` | 3.77ms | 5.65ms | 1.5× | 2.3% | PASS |
| ac_reads | `types_table_scan` | 988.24ms | 774.05ms | 0.8× | 0.6% | PASS |
| ac_reads | `table_scan` | 1.23s | 835.22ms | 0.7× | 1.3% | PASS |
| ac_reads | `oltp_read_only` | 160.08ms | 157.46ms | 1.0× | 1.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.31ms | 30.50ms | 1.5× | 17.1% | PASS |
| ac_writes | `oltp_insert_ac` | 25.14ms | 51.82ms | 2.1× | 22.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.88ms | 73.77ms | 2.7× | 24.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.72ms | 47.75ms | 2.0× | 32.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 20.95ms | 60.78ms | 2.9× | 16.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.03ms | 55.33ms | 2.5× | 28.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 30.58ms | 79.99ms | 2.6× | 42.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.50ms | 68.81ms | 2.4× | 18.9% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 41s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 21.81ms | 38.00ms | 57.4% | 1.9% | PASS |
| `status_dirty_many_tables` | 24.01ms | 42.00ms | 57.2% | 1.4% | PASS |
| `diff_regular_working_one_table` | 20.43ms | 33.00ms | 61.9% | 1.2% | PASS |
| `diff_regular_working_many_tables` | 27.14ms | 50.00ms | 54.3% | 1.1% | PASS |
| `diff_stat_working_many_tables` | 26.83ms | 48.00ms | 55.9% | 0.9% | PASS |
| `diff_schema_working_many_tables` | 26.76ms | 48.00ms | 55.8% | 0.7% | PASS |
| `branch_list_many_branches` | 14.90ms | 25.00ms | 59.6% | 0.4% | PASS |
| `branch_create_delete` | 16.02ms | 27.00ms | 59.3% | 0.6% | PASS |
| `at_literal_deep_history` | 15.81ms | 28.00ms | 56.5% | 0.5% | PASS |
| `diff_literal_deep_history` | 15.87ms | 28.00ms | 56.7% | 0.5% | PASS |
| `history_literal_deep_history` | 16.43ms | 30.00ms | 54.8% | 0.4% | PASS |
| `checkout_branch_clean` | 21.34ms | 43.00ms | 49.6% | 0.9% | PASS |
| `merge_data_no_conflicts` | 17.48ms | 33.00ms | 53.0% | 0.5% | PASS |
| `merge_data_secondary_index` | 561.66ms | 944.00ms | 59.5% | 1.0% | PASS |
| `merge_schema_no_conflicts` | 14.17ms | 24.00ms | 59.1% | 0.6% | PASS |
| `merge_data_conflicts` | 19.70ms | 33.00ms | 59.7% | 0.3% | PASS |
| `merge_data_conflicts_with_resolve` | 20.45ms | 34.00ms | 60.2% | 0.3% | PASS |

Version-control ceiling result: **PASS**.

## File remote performance

Status: passed. Transport: local file-backed remote.

100,000,000 logical payload bytes; 100,000 rows; 1,000 changed rows; 5 repetitions per operation and binary.

SQL timings exclude fixture generation, copies, database open and verification. Each SQL sample uses a fresh process with the OS cache primed by setup verification. SQL client cache: 65,536 KiB. copy_fsync times shutil.copyfile plus fsync.

Throughput uses logical payload bytes; destination growth is file-size change, not transferred bytes.

Nightly median ceilings require three-attempt confirmation; copy_fsync is a control.

| Operation | Ceiling ms | Result |
|---|---:|---|
| push_initial | 2000 | PASS |
| clone_initial | 3000 | PASS |
| push_noop | 10 | PASS |
| fetch_noop | 10 | PASS |
| push_incremental | 750 | PASS |
| fetch_incremental | 300 | PASS |
| pull_fast_forward | 300 | PASS |

Timing gate: PASS after 1 attempt(s).

candidate: 37f20e9.

Fixture file bytes: base 107,968,301; delta 115,879,032.

| Operation | Binary | Median ms | Min–max ms | CPU ms | Payload MB/s | Destination growth bytes |
|---|---|---:|---:|---:|---:|---:|
| copy_fsync | candidate | 46.252 | 46.005–60.456 | 44.138 | 2162.07 | 107968301 |
| push_initial | candidate | 290.913 | 285.795–296.361 | 289.161 | 343.75 | 107956807 |
| clone_initial | candidate | 323.102 | 318.983–333.031 | 312.606 | 309.50 | 108475105 |
| push_noop | candidate | 0.326 | 0.274–0.364 | 0.194 | — | 0 |
| fetch_noop | candidate | 0.077 | 0.075–0.087 | 0.078 | — | 0 |
| push_incremental | candidate | 40.603 | 39.299–42.811 | 39.894 | 24.63 | 7909775 |
| fetch_incremental | candidate | 47.457 | 46.632–48.529 | 46.918 | 21.07 | 7910084 |
| pull_fast_forward | candidate | 47.763 | 47.327–48.533 | 46.487 | 20.94 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.57 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.44 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.57 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.57 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.57 | 10.741 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.57 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.57 | 26.497 | 8.959 | 7032 | 142 |

</details>


<details>
<summary>1 GB file remotes (observational)</summary>

Both database sizes use a fixed 1 MB scattered update and a warm OS cache. 1 GB timings have no ceiling while a baseline is collected.

### 1 GB file remote performance

Status: passed. Transport: local file-backed remote.

1,000,000,000 logical payload bytes; 1,000,000 rows; 1,000 changed rows; 3 repetitions per operation and binary.

SQL timings exclude fixture generation, copies, database open and verification. Each SQL sample uses a fresh process with the OS cache primed by setup verification. SQL client cache: 65,536 KiB. copy_fsync times shutil.copyfile plus fsync.

Throughput uses logical payload bytes; destination growth is file-size change, not transferred bytes.

No speed thresholds are enforced.

candidate: 37f20e9.

Fixture file bytes: base 1,087,718,066; delta 1,103,525,194.

| Operation | Binary | Median ms | Min–max ms | CPU ms | Payload MB/s | Destination growth bytes |
|---|---|---:|---:|---:|---:|---:|
| copy_fsync | candidate | 5561.339 | 5476.566–5605.770 | 304.714 | 179.81 | 1087718066 |
| push_initial | candidate | 8826.653 | 8710.307–8975.508 | 3604.659 | 113.29 | 1079566310 |
| clone_initial | candidate | 9071.153 | 9031.329–9112.019 | 3807.379 | 110.24 | 1102407396 |
| push_noop | candidate | 0.651 | 0.616–0.752 | 0.297 | — | 0 |
| fetch_noop | candidate | 0.141 | 0.140–0.142 | 0.143 | — | 0 |
| push_incremental | candidate | 254.894 | 253.125–355.996 | 197.610 | 3.92 | 15806003 |
| fetch_incremental | candidate | 282.526 | 280.016–426.372 | 201.884 | 3.54 | 15806513 |
| pull_fast_forward | candidate | 284.370 | 282.938–286.602 | 202.726 | 3.52 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 136.08 | 2091.457 | 1087.622 | 263395 | 20541 |
| clone_initial | candidate | 131.81 | 2178.256 | 1133.868 | 284061 | 32259 |
| push_noop | candidate | 44.45 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.45 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.39 | 46.436 | 15.928 | 10041 | 313 |
| fetch_incremental | candidate | 50.53 | 62.016 | 15.928 | 13840 | 313 |
| pull_fast_forward | candidate | 50.64 | 62.019 | 16.978 | 13856 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
