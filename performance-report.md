# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-05 20:07 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/47552980014)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.10× | 1.7% | **PASS** |
| Writes | 1.65× | 1.4% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.86× | 1.8% | **PASS** |
| Writes | 1.25× | 1.7% | **PASS** |
| Autocommit writes | 1.95× | 2.5% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.14× | 2.6% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.05× | 1.3% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.08× | 2.0% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.13× | 0.9% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.59× | 2.3% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.67× | 1.1% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.76× | 1.6% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.58× | 1.4% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.77× | 1.9% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.91× | 1.5% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.81× | 2.1% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.97× | 1.2% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 0.94× | 3.5% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.38× | 1.7% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.31× | 1.5% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.36× | 1.6% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.03× | 1.9% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.02× | 1.3% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.01× | 1.4% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.10× | 1.9% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 1.61× | 27.8% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.10× | 1.5% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 2.03× | 4.2% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.07× | 1.3% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 13.94ms | 16.53ms | 1.2× | 3.6% | PASS |
| mem_reads | `oltp_range_select` | 5.63ms | 6.47ms | 1.1× | 5.3% | PASS |
| mem_reads | `oltp_sum_range` | 5.46ms | 6.37ms | 1.2× | 3.9% | PASS |
| mem_reads | `oltp_order_range` | 1.61ms | 1.78ms | 1.1× | 2.6% | PASS |
| mem_reads | `oltp_distinct_range` | 2.05ms | 2.21ms | 1.1× | 2.2% | PASS |
| mem_reads | `oltp_index_scan` | 2.23ms | 2.94ms | 1.3× | 4.4% | PASS |
| mem_reads | `select_random_points` | 7.68ms | 7.66ms | 1.0× | 6.6% | PASS |
| mem_reads | `select_random_ranges` | 2.50ms | 2.78ms | 1.1× | 4.3% | PASS |
| mem_reads | `covering_index_scan` | 3.88ms | 5.21ms | 1.3× | 2.4% | PASS |
| mem_reads | `groupby_scan` | 16.63ms | 17.35ms | 1.0× | 1.2% | PASS |
| mem_reads | `index_join` | 3.37ms | 4.60ms | 1.4× | 1.9% | PASS |
| mem_reads | `index_join_scan` | 2.30ms | 4.01ms | 1.7× | 3.7% | PASS |
| mem_reads | `types_table_scan` | 646.26ms | 402.44ms | 0.6× | 0.9% | PASS |
| mem_reads | `table_scan` | 729.53ms | 469.50ms | 0.6× | 1.1% | PASS |
| mem_reads | `oltp_read_only` | 53.11ms | 60.10ms | 1.1× | 1.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 104.30ms | 153.71ms | 1.5× | 1.8% | PASS |
| mem_writes | `oltp_insert` | 9.06ms | 15.50ms | 1.7× | 2.3% | PASS |
| mem_writes | `oltp_update_index` | 28.97ms | 51.85ms | 1.8× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 20.38ms | 32.31ms | 1.6× | 1.9% | PASS |
| mem_writes | `oltp_delete_insert` | 26.55ms | 41.35ms | 1.6× | 3.2% | PASS |
| mem_writes | `oltp_write_only` | 13.80ms | 26.43ms | 1.9× | 2.8% | PASS |
| mem_writes | `types_delete_insert` | 15.50ms | 17.25ms | 1.1× | 2.2% | PASS |
| mem_writes | `oltp_read_write` | 34.61ms | 53.52ms | 1.5× | 2.6% | PASS |
| file_reads | `oltp_point_select` | 65.29ms | 29.97ms | 0.5× | 1.5% | PASS |
| file_reads | `oltp_range_select` | 11.28ms | 8.14ms | 0.7× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 10.96ms | 7.85ms | 0.7× | 1.4% | PASS |
| file_reads | `oltp_order_range` | 2.17ms | 1.92ms | 0.9× | 1.9% | PASS |
| file_reads | `oltp_distinct_range` | 2.65ms | 2.42ms | 0.9× | 2.3% | PASS |
| file_reads | `oltp_index_scan` | 8.27ms | 4.98ms | 0.6× | 3.5% | PASS |
| file_reads | `select_random_points` | 15.48ms | 10.50ms | 0.7× | 3.1% | PASS |
| file_reads | `select_random_ranges` | 8.42ms | 4.51ms | 0.5× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 10.31ms | 7.77ms | 0.8× | 1.9% | PASS |
| file_reads | `groupby_scan` | 19.17ms | 19.40ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 7.13ms | 7.14ms | 1.0× | 4.0% | PASS |
| file_reads | `index_join_scan` | 3.06ms | 4.36ms | 1.4× | 4.8% | PASS |
| file_reads | `types_table_scan` | 653.95ms | 406.87ms | 0.6× | 1.3% | PASS |
| file_reads | `table_scan` | 777.71ms | 488.38ms | 0.6× | 1.6% | PASS |
| file_reads | `oltp_read_only` | 138.05ms | 85.41ms | 0.6× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 150.65ms | 209.43ms | 1.4× | 2.5% | PASS |
| file_writes | `oltp_insert` | 19.79ms | 27.51ms | 1.4× | 1.2% | PASS |
| file_writes | `oltp_update_index` | 124.62ms | 115.08ms | 0.9× | 3.7% | PASS |
| file_writes | `oltp_update_non_index` | 101.51ms | 78.93ms | 0.8× | 3.3% | PASS |
| file_writes | `oltp_delete_insert` | 108.33ms | 89.75ms | 0.8× | 2.7% | PASS |
| file_writes | `oltp_write_only` | 83.84ms | 62.32ms | 0.7× | 3.6% | PASS |
| file_writes | `types_delete_insert` | 61.11ms | 40.34ms | 0.7× | 6.2% | PASS |
| file_writes | `oltp_read_write` | 111.18ms | 92.13ms | 0.8× | 5.1% | PASS |
| ac_reads | `oltp_point_select` | 32.61ms | 30.94ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_range_select` | 8.31ms | 8.49ms | 1.0× | 2.3% | PASS |
| ac_reads | `oltp_sum_range` | 8.06ms | 8.38ms | 1.0× | 2.7% | PASS |
| ac_reads | `oltp_order_range` | 1.93ms | 2.01ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_distinct_range` | 2.47ms | 2.56ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 4.73ms | 5.14ms | 1.1× | 1.8% | PASS |
| ac_reads | `select_random_points` | 12.06ms | 10.62ms | 0.9× | 3.1% | PASS |
| ac_reads | `select_random_ranges` | 4.75ms | 4.41ms | 0.9× | 1.6% | PASS |
| ac_reads | `covering_index_scan` | 6.37ms | 7.54ms | 1.2× | 2.6% | PASS |
| ac_reads | `groupby_scan` | 17.33ms | 17.83ms | 1.0× | 1.1% | PASS |
| ac_reads | `index_join` | 5.05ms | 6.72ms | 1.3× | 4.5% | PASS |
| ac_reads | `index_join_scan` | 2.61ms | 4.22ms | 1.6× | 4.7% | PASS |
| ac_reads | `types_table_scan` | 672.21ms | 418.38ms | 0.6× | 1.3% | PASS |
| ac_reads | `table_scan` | 811.04ms | 501.51ms | 0.6× | 1.9% | PASS |
| ac_reads | `oltp_read_only` | 86.44ms | 85.45ms | 1.0× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.93ms | 32.71ms | 1.4× | 23.2% | PASS |
| ac_writes | `oltp_insert_ac` | 36.51ms | 48.98ms | 1.3× | 23.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 35.66ms | 72.56ms | 2.0× | 27.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 29.76ms | 45.92ms | 1.5× | 34.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 37.89ms | 57.39ms | 1.5× | 28.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 40.50ms | 63.54ms | 1.6× | 33.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 26.76ms | 49.10ms | 1.8× | 28.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 34.20ms | 63.31ms | 1.9× | 26.6% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.81ms | 25.35ms | 0.9× | 1.4% | PASS |
| mem_reads | `oltp_range_select` | 12.80ms | 11.72ms | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_sum_range` | 12.88ms | 11.23ms | 0.9× | 1.3% | PASS |
| mem_reads | `oltp_order_range` | 2.55ms | 2.53ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.19ms | 3.25ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.96ms | 4.83ms | 1.6× | 1.1% | PASS |
| mem_reads | `select_random_points` | 20.08ms | 17.97ms | 0.9× | 1.5% | PASS |
| mem_reads | `select_random_ranges` | 4.98ms | 4.59ms | 0.9× | 1.9% | PASS |
| mem_reads | `covering_index_scan` | 4.82ms | 7.18ms | 1.5× | 0.5% | PASS |
| mem_reads | `groupby_scan` | 24.09ms | 24.66ms | 1.0× | 0.4% | PASS |
| mem_reads | `index_join` | 9.99ms | 8.31ms | 0.8× | 1.2% | PASS |
| mem_reads | `index_join_scan` | 2.86ms | 5.85ms | 2.0× | 1.8% | PASS |
| mem_reads | `types_table_scan` | 864.74ms | 606.45ms | 0.7× | 6.6% | PASS |
| mem_reads | `table_scan` | 1.14s | 681.85ms | 0.6× | 3.5% | PASS |
| mem_reads | `oltp_read_only` | 108.48ms | 103.50ms | 1.0× | 1.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 147.85ms | 200.73ms | 1.4× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 11.68ms | 25.20ms | 2.2× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 51.92ms | 103.20ms | 2.0× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 37.63ms | 59.86ms | 1.6× | 1.3% | PASS |
| mem_writes | `oltp_delete_insert` | 41.96ms | 73.82ms | 1.8× | 0.7% | PASS |
| mem_writes | `oltp_write_only` | 22.18ms | 43.58ms | 2.0× | 1.1% | PASS |
| mem_writes | `types_delete_insert` | 30.23ms | 35.65ms | 1.2× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 75.29ms | 100.48ms | 1.3× | 1.4% | PASS |
| file_reads | `oltp_point_select` | 48.54ms | 30.64ms | 0.6× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 15.09ms | 12.34ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 15.59ms | 12.00ms | 0.8× | 1.9% | PASS |
| file_reads | `oltp_order_range` | 2.82ms | 2.62ms | 0.9× | 1.8% | PASS |
| file_reads | `oltp_distinct_range` | 3.54ms | 3.37ms | 1.0× | 2.0% | PASS |
| file_reads | `oltp_index_scan` | 5.28ms | 5.39ms | 1.0× | 1.3% | PASS |
| file_reads | `select_random_points` | 22.79ms | 18.45ms | 0.8× | 1.4% | PASS |
| file_reads | `select_random_ranges` | 7.25ms | 5.20ms | 0.7× | 1.6% | PASS |
| file_reads | `covering_index_scan` | 7.16ms | 7.79ms | 1.1× | 0.8% | PASS |
| file_reads | `groupby_scan` | 24.45ms | 24.87ms | 1.0× | 0.5% | PASS |
| file_reads | `index_join` | 11.40ms | 8.50ms | 0.7× | 1.8% | PASS |
| file_reads | `index_join_scan` | 3.15ms | 5.80ms | 1.8× | 2.7% | PASS |
| file_reads | `types_table_scan` | 790.09ms | 587.04ms | 0.7× | 1.5% | PASS |
| file_reads | `table_scan` | 911.06ms | 659.07ms | 0.7× | 3.2% | PASS |
| file_reads | `oltp_read_only` | 136.18ms | 107.85ms | 0.8× | 1.2% | PASS |
| file_writes | `oltp_bulk_insert` | 163.66ms | 212.43ms | 1.3× | 0.7% | PASS |
| file_writes | `oltp_insert` | 15.74ms | 29.29ms | 1.9× | 1.6% | PASS |
| file_writes | `oltp_update_index` | 70.01ms | 114.55ms | 1.6× | 1.8% | PASS |
| file_writes | `oltp_update_non_index` | 54.04ms | 69.79ms | 1.3× | 2.8% | PASS |
| file_writes | `oltp_delete_insert` | 60.40ms | 81.53ms | 1.3× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 36.23ms | 50.16ms | 1.4× | 1.7% | PASS |
| file_writes | `types_delete_insert` | 44.54ms | 41.27ms | 0.9× | 2.6% | PASS |
| file_writes | `oltp_read_write` | 84.18ms | 102.74ms | 1.2× | 1.7% | PASS |
| ac_reads | `oltp_point_select` | 32.62ms | 29.82ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 13.37ms | 12.12ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_sum_range` | 13.45ms | 11.61ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 2.64ms | 2.57ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_distinct_range` | 3.32ms | 3.31ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_index_scan` | 3.79ms | 5.21ms | 1.4× | 1.3% | PASS |
| ac_reads | `select_random_points` | 19.86ms | 17.56ms | 0.9× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 5.87ms | 5.07ms | 0.9× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 5.73ms | 7.78ms | 1.4× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 24.22ms | 24.83ms | 1.0× | 0.5% | PASS |
| ac_reads | `index_join` | 10.80ms | 8.47ms | 0.8× | 1.8% | PASS |
| ac_reads | `index_join_scan` | 3.08ms | 5.73ms | 1.9× | 3.5% | PASS |
| ac_reads | `types_table_scan` | 786.95ms | 588.59ms | 0.7× | 1.0% | PASS |
| ac_reads | `table_scan` | 907.07ms | 661.82ms | 0.7× | 2.6% | PASS |
| ac_reads | `oltp_read_only` | 114.49ms | 108.53ms | 0.9× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.31ms | 12.99ms | 1.4× | 1.4% | PASS |
| ac_writes | `oltp_insert_ac` | 10.53ms | 19.21ms | 1.8× | 1.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 11.11ms | 32.46ms | 2.9× | 1.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.04ms | 16.81ms | 1.9× | 1.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.29ms | 25.64ms | 2.5× | 2.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.28ms | 23.95ms | 2.3× | 1.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.40ms | 17.13ms | 1.8× | 2.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.63ms | 28.52ms | 2.1× | 1.1% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 37.20ms | 39.32ms | 1.1× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 17.52ms | 15.78ms | 0.9× | 2.0% | PASS |
| mem_reads | `oltp_sum_range` | 15.55ms | 15.37ms | 1.0× | 2.6% | PASS |
| mem_reads | `oltp_order_range` | 3.33ms | 3.38ms | 1.0× | 1.8% | PASS |
| mem_reads | `oltp_distinct_range` | 4.47ms | 4.45ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_index_scan` | 4.14ms | 6.64ms | 1.6× | 2.5% | PASS |
| mem_reads | `select_random_points` | 22.66ms | 21.92ms | 1.0× | 3.1% | PASS |
| mem_reads | `select_random_ranges` | 6.84ms | 6.66ms | 1.0× | 1.9% | PASS |
| mem_reads | `covering_index_scan` | 7.82ms | 11.38ms | 1.5× | 1.4% | PASS |
| mem_reads | `groupby_scan` | 34.76ms | 34.45ms | 1.0× | 1.3% | PASS |
| mem_reads | `index_join` | 10.74ms | 10.80ms | 1.0× | 2.9% | PASS |
| mem_reads | `index_join_scan` | 3.77ms | 6.33ms | 1.7× | 2.5% | PASS |
| mem_reads | `types_table_scan` | 1.13s | 912.45ms | 0.8× | 1.4% | PASS |
| mem_reads | `table_scan` | 1.25s | 1.01s | 0.8× | 1.7% | PASS |
| mem_reads | `oltp_read_only` | 142.97ms | 142.06ms | 1.0× | 2.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 246.32ms | 343.46ms | 1.4× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 18.63ms | 38.96ms | 2.1× | 1.2% | PASS |
| mem_writes | `oltp_update_index` | 66.11ms | 139.87ms | 2.1× | 2.0% | PASS |
| mem_writes | `oltp_update_non_index` | 49.04ms | 85.33ms | 1.7× | 2.1% | PASS |
| mem_writes | `oltp_delete_insert` | 53.02ms | 100.05ms | 1.9× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 27.96ms | 59.48ms | 2.1× | 1.8% | PASS |
| mem_writes | `types_delete_insert` | 38.44ms | 50.73ms | 1.3× | 1.3% | PASS |
| mem_writes | `oltp_read_write` | 96.72ms | 138.72ms | 1.4× | 2.3% | PASS |
| file_reads | `oltp_point_select` | 105.78ms | 55.60ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 24.05ms | 17.22ms | 0.7× | 2.1% | PASS |
| file_reads | `oltp_sum_range` | 22.93ms | 16.96ms | 0.7× | 2.4% | PASS |
| file_reads | `oltp_order_range` | 4.34ms | 3.64ms | 0.8× | 2.1% | PASS |
| file_reads | `oltp_distinct_range` | 5.50ms | 4.71ms | 0.9× | 2.2% | PASS |
| file_reads | `oltp_index_scan` | 11.15ms | 8.41ms | 0.8× | 1.8% | PASS |
| file_reads | `select_random_points` | 30.09ms | 23.65ms | 0.8× | 2.7% | PASS |
| file_reads | `select_random_ranges` | 13.98ms | 8.56ms | 0.6× | 1.6% | PASS |
| file_reads | `covering_index_scan` | 15.23ms | 13.23ms | 0.9× | 1.3% | PASS |
| file_reads | `groupby_scan` | 35.40ms | 34.47ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 14.68ms | 11.74ms | 0.8× | 1.9% | PASS |
| file_reads | `index_join_scan` | 4.73ms | 6.53ms | 1.4× | 2.1% | PASS |
| file_reads | `types_table_scan` | 1.05s | 884.06ms | 0.8× | 2.1% | PASS |
| file_reads | `table_scan` | 1.21s | 990.43ms | 0.8× | 2.6% | PASS |
| file_reads | `oltp_read_only` | 252.91ms | 170.17ms | 0.7× | 1.9% | PASS |
| file_writes | `oltp_bulk_insert` | 268.19ms | 358.82ms | 1.3× | 1.1% | PASS |
| file_writes | `oltp_insert` | 25.87ms | 44.29ms | 1.7× | 1.5% | PASS |
| file_writes | `oltp_update_index` | 97.97ms | 156.28ms | 1.6× | 1.2% | PASS |
| file_writes | `oltp_update_non_index` | 89.72ms | 99.71ms | 1.1× | 11.2% | PASS |
| file_writes | `oltp_delete_insert` | 88.97ms | 117.62ms | 1.3× | 2.0% | PASS |
| file_writes | `oltp_write_only` | 58.43ms | 74.25ms | 1.3× | 1.3% | PASS |
| file_writes | `types_delete_insert` | 64.80ms | 61.68ms | 1.0× | 1.7% | PASS |
| file_writes | `oltp_read_write` | 129.70ms | 152.27ms | 1.2× | 1.6% | PASS |
| ac_reads | `oltp_point_select` | 59.15ms | 56.17ms | 0.9× | 2.0% | PASS |
| ac_reads | `oltp_range_select` | 19.36ms | 17.20ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_sum_range` | 17.59ms | 16.60ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_order_range` | 3.93ms | 3.61ms | 0.9× | 2.7% | PASS |
| ac_reads | `oltp_distinct_range` | 4.97ms | 4.70ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_index_scan` | 6.76ms | 8.45ms | 1.2× | 1.4% | PASS |
| ac_reads | `select_random_points` | 25.26ms | 23.98ms | 0.9× | 2.3% | PASS |
| ac_reads | `select_random_ranges` | 9.37ms | 8.57ms | 0.9× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 10.74ms | 13.26ms | 1.2× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 35.24ms | 34.52ms | 1.0× | 1.0% | PASS |
| ac_reads | `index_join` | 12.40ms | 11.84ms | 1.0× | 1.7% | PASS |
| ac_reads | `index_join_scan` | 4.23ms | 6.55ms | 1.6× | 2.1% | PASS |
| ac_reads | `types_table_scan` | 1.07s | 886.52ms | 0.8× | 1.4% | PASS |
| ac_reads | `table_scan` | 1.15s | 974.27ms | 0.8× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 174.43ms | 167.36ms | 1.0× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.55ms | 33.15ms | 1.5× | 4.1% | PASS |
| ac_writes | `oltp_insert_ac` | 23.77ms | 49.73ms | 2.1× | 2.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.21ms | 67.61ms | 2.6× | 4.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.31ms | 41.04ms | 1.9× | 4.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.67ms | 52.96ms | 2.1× | 5.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.65ms | 51.99ms | 2.2× | 4.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.62ms | 40.35ms | 1.9× | 4.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.29ms | 59.05ms | 1.9× | 4.1% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.25ms | 23.95ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_range_select` | 13.98ms | 15.17ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_sum_range` | 13.26ms | 13.82ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_order_range` | 2.62ms | 2.75ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_distinct_range` | 3.32ms | 3.50ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.19ms | 4.14ms | 1.3× | 2.1% | PASS |
| mem_reads | `select_random_points` | 20.36ms | 20.99ms | 1.0× | 0.8% | PASS |
| mem_reads | `select_random_ranges` | 4.99ms | 5.67ms | 1.1× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 4.78ms | 6.69ms | 1.4× | 0.5% | PASS |
| mem_reads | `groupby_scan` | 25.00ms | 27.11ms | 1.1× | 0.4% | PASS |
| mem_reads | `index_join` | 5.55ms | 7.67ms | 1.4× | 1.9% | PASS |
| mem_reads | `index_join_scan` | 2.65ms | 4.49ms | 1.7× | 3.2% | PASS |
| mem_reads | `types_table_scan` | 771.10ms | 556.70ms | 0.7× | 0.3% | PASS |
| mem_reads | `table_scan` | 885.82ms | 632.89ms | 0.7× | 1.6% | PASS |
| mem_reads | `oltp_read_only` | 96.38ms | 110.67ms | 1.1× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 151.04ms | 188.14ms | 1.2× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 12.32ms | 20.24ms | 1.6× | 0.5% | PASS |
| mem_writes | `oltp_update_index` | 44.43ms | 77.55ms | 1.7× | 1.9% | PASS |
| mem_writes | `oltp_update_non_index` | 32.40ms | 50.02ms | 1.5× | 1.3% | PASS |
| mem_writes | `oltp_delete_insert` | 32.98ms | 57.46ms | 1.7× | 1.7% | PASS |
| mem_writes | `oltp_write_only` | 18.05ms | 33.23ms | 1.8× | 1.8% | PASS |
| mem_writes | `types_delete_insert` | 20.87ms | 29.69ms | 1.4× | 0.9% | PASS |
| mem_writes | `oltp_read_write` | 63.82ms | 90.98ms | 1.4× | 1.4% | PASS |
| file_reads | `oltp_point_select` | 42.62ms | 28.81ms | 0.7× | 0.6% | PASS |
| file_reads | `oltp_range_select` | 15.63ms | 15.59ms | 1.0× | 1.9% | PASS |
| file_reads | `oltp_sum_range` | 14.90ms | 14.21ms | 1.0× | 1.8% | PASS |
| file_reads | `oltp_order_range` | 2.79ms | 2.78ms | 1.0× | 1.8% | PASS |
| file_reads | `oltp_distinct_range` | 3.37ms | 3.51ms | 1.0× | 2.1% | PASS |
| file_reads | `oltp_index_scan` | 5.29ms | 4.45ms | 0.8× | 2.3% | PASS |
| file_reads | `select_random_points` | 22.58ms | 21.22ms | 0.9× | 1.7% | PASS |
| file_reads | `select_random_ranges` | 7.23ms | 6.23ms | 0.9× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 7.04ms | 7.24ms | 1.0× | 0.5% | PASS |
| file_reads | `groupby_scan` | 25.35ms | 27.13ms | 1.1× | 0.4% | PASS |
| file_reads | `index_join` | 6.76ms | 7.82ms | 1.2× | 1.2% | PASS |
| file_reads | `index_join_scan` | 2.86ms | 4.49ms | 1.6× | 4.3% | PASS |
| file_reads | `types_table_scan` | 775.23ms | 559.74ms | 0.7× | 0.3% | PASS |
| file_reads | `table_scan` | 864.47ms | 632.77ms | 0.7× | 1.0% | PASS |
| file_reads | `oltp_read_only` | 128.86ms | 117.92ms | 0.9× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 160.79ms | 198.26ms | 1.2× | 0.7% | PASS |
| file_writes | `oltp_insert` | 15.65ms | 23.98ms | 1.5× | 1.3% | PASS |
| file_writes | `oltp_update_index` | 58.44ms | 85.83ms | 1.5× | 1.8% | PASS |
| file_writes | `oltp_update_non_index` | 44.34ms | 55.16ms | 1.2× | 1.3% | PASS |
| file_writes | `oltp_delete_insert` | 45.18ms | 63.45ms | 1.4× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 28.53ms | 40.56ms | 1.4× | 1.7% | PASS |
| file_writes | `types_delete_insert` | 28.80ms | 35.04ms | 1.2× | 1.6% | PASS |
| file_writes | `oltp_read_write` | 74.15ms | 97.00ms | 1.3× | 1.8% | PASS |
| ac_reads | `oltp_point_select` | 27.36ms | 28.01ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_range_select` | 13.68ms | 15.48ms | 1.1× | 3.1% | PASS |
| ac_reads | `oltp_sum_range` | 12.85ms | 14.10ms | 1.1× | 3.5% | PASS |
| ac_reads | `oltp_order_range` | 2.57ms | 2.77ms | 1.1× | 2.5% | PASS |
| ac_reads | `oltp_distinct_range` | 3.27ms | 3.52ms | 1.1× | 2.7% | PASS |
| ac_reads | `oltp_index_scan` | 3.70ms | 4.31ms | 1.2× | 2.6% | PASS |
| ac_reads | `select_random_points` | 19.92ms | 20.38ms | 1.0× | 1.9% | PASS |
| ac_reads | `select_random_ranges` | 5.41ms | 5.94ms | 1.1× | 2.8% | PASS |
| ac_reads | `covering_index_scan` | 5.51ms | 7.20ms | 1.3× | 0.5% | PASS |
| ac_reads | `groupby_scan` | 25.13ms | 27.09ms | 1.1× | 0.3% | PASS |
| ac_reads | `index_join` | 5.94ms | 7.74ms | 1.3× | 1.4% | PASS |
| ac_reads | `index_join_scan` | 2.99ms | 4.90ms | 1.6× | 2.3% | PASS |
| ac_reads | `types_table_scan` | 774.97ms | 558.06ms | 0.7× | 0.4% | PASS |
| ac_reads | `table_scan` | 882.17ms | 633.05ms | 0.7× | 1.4% | PASS |
| ac_reads | `oltp_read_only` | 109.61ms | 118.66ms | 1.1× | 0.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.69ms | 12.71ms | 1.5× | 1.3% | PASS |
| ac_writes | `oltp_insert_ac` | 9.74ms | 20.27ms | 2.1× | 1.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.49ms | 28.05ms | 2.7× | 1.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.92ms | 16.05ms | 1.8× | 1.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.57ms | 21.93ms | 2.3× | 1.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.68ms | 21.23ms | 2.2× | 1.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.49ms | 16.49ms | 1.9× | 1.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.99ms | 26.79ms | 2.1× | 2.1% | PASS |

</details>

</details>

## Version-control latency

Wall time: 13m 44s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 33.38ms | 38.00ms | 87.8% | 1.6% | PASS |
| `status_dirty_many_tables` | 37.95ms | 42.00ms | 90.3% | 1.8% | PASS |
| `diff_regular_working_one_table` | 32.43ms | 33.00ms | 98.3% | 2.0% | PASS |
| `diff_regular_working_many_tables` | 42.66ms | 50.00ms | 85.3% | 1.7% | PASS |
| `diff_stat_working_many_tables` | 42.90ms | 48.00ms | 89.4% | 1.6% | PASS |
| `diff_schema_working_many_tables` | 43.03ms | 48.00ms | 89.6% | 1.8% | PASS |
| `branch_list_many_branches` | 25.29ms | 25.00ms | 101.2% | 1.6% | FAIL |
| `branch_create_delete` | 27.64ms | 27.00ms | 102.4% | 2.3% | FAIL |
| `at_literal_deep_history` | 27.16ms | 28.00ms | 97.0% | 1.6% | PASS |
| `diff_literal_deep_history` | 27.27ms | 28.00ms | 97.4% | 1.9% | PASS |
| `history_literal_deep_history` | 28.50ms | 30.00ms | 95.0% | 1.6% | PASS |
| `checkout_branch_clean` | 34.76ms | 43.00ms | 80.8% | 1.8% | PASS |
| `merge_data_no_conflicts` | 30.59ms | 33.00ms | 92.7% | 2.1% | PASS |
| `merge_data_secondary_index` | 894.02ms | 944.00ms | 94.7% | 0.7% | PASS |
| `merge_schema_no_conflicts` | 23.07ms | 24.00ms | 96.1% | 1.2% | PASS |
| `merge_data_conflicts` | 31.95ms | 33.00ms | 96.8% | 1.2% | PASS |
| `merge_data_conflicts_with_resolve` | 32.95ms | 34.00ms | 96.9% | 1.3% | PASS |

Version-control ceiling result: **FAIL**.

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
| copy_fsync | candidate | 61.553 | 60.689–63.334 | 40.397 | 1624.62 | 107968301 |
| push_initial | candidate | 507.776 | 505.399–519.271 | 493.486 | 196.94 | 107956807 |
| clone_initial | candidate | 539.801 | 535.810–541.270 | 514.502 | 185.25 | 108475105 |
| push_noop | candidate | 0.633 | 0.587–0.696 | 0.351 | — | 0 |
| fetch_noop | candidate | 0.160 | 0.147–0.191 | 0.166 | — | 0 |
| push_incremental | candidate | 65.179 | 64.817–66.077 | 62.898 | 15.34 | 7909775 |
| fetch_incremental | candidate | 77.600 | 77.055–78.711 | 75.141 | 12.89 | 7910084 |
| pull_fast_forward | candidate | 80.618 | 78.120–83.377 | 76.734 | 12.40 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.46 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.32 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.74 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.74 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.74 | 10.741 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.74 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.74 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 5830.493 | 5389.265–5842.760 | 318.623 | 171.51 | 1087718066 |
| push_initial | candidate | 7359.250 | 7346.952–7581.129 | 3681.407 | 135.88 | 1079566310 |
| clone_initial | candidate | 7489.592 | 7402.022–8259.569 | 3835.421 | 133.52 | 1102407396 |
| push_noop | candidate | 0.708 | 0.657–0.724 | 0.310 | — | 0 |
| fetch_noop | candidate | 0.135 | 0.112–0.146 | 0.140 | — | 0 |
| push_incremental | candidate | 282.005 | 276.550–305.851 | 210.917 | 3.55 | 15806003 |
| fetch_incremental | candidate | 258.058 | 253.270–261.672 | 188.873 | 3.88 | 15806513 |
| pull_fast_forward | candidate | 254.933 | 249.145–269.082 | 190.030 | 3.92 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.36 | 2091.535 | 1087.622 | 263414 | 20541 |
| clone_initial | candidate | 132.10 | 2178.333 | 1133.868 | 284080 | 32259 |
| push_noop | candidate | 44.35 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.35 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.30 | 46.161 | 15.928 | 9974 | 313 |
| fetch_incremental | candidate | 50.48 | 61.741 | 15.928 | 13773 | 313 |
| pull_fast_forward | candidate | 50.60 | 61.744 | 16.978 | 13789 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
