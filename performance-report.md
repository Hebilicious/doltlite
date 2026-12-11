# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-11 04:05 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/48701101476)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.10× | 1.1% | **PASS** |
| Writes | 1.62× | 1.0% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.93× | 1.2% | **PASS** |
| Writes | 1.37× | 1.8% | **PASS** |
| Autocommit writes | 2.09× | 1.5% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.13× | 1.3% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.06× | 1.5% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.08× | 1.1% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.14× | 0.8% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.56× | 1.0% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.65× | 1.3% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.66× | 1.1% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.63× | 0.9% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.92× | 1.3% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.91× | 1.2% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.92× | 1.3% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.97× | 0.9% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.33× | 1.9% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.36× | 1.9% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.41× | 1.4% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.36× | 1.9% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.06× | 1.3% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.01× | 1.7% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.03× | 1.3% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.10× | 1.0% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.11× | 1.3% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.08× | 1.7% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 2.10× | 1.8% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.05× | 1.4% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.77ms | 17.82ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_range_select` | 8.00ms | 8.59ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_sum_range` | 7.42ms | 8.27ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_order_range` | 2.02ms | 2.14ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 2.68ms | 2.89ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_index_scan` | 2.84ms | 3.73ms | 1.3× | 1.8% | PASS |
| mem_reads | `select_random_points` | 10.75ms | 9.63ms | 0.9× | 1.4% | PASS |
| mem_reads | `select_random_ranges` | 3.21ms | 3.32ms | 1.0× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 4.80ms | 6.79ms | 1.4× | 0.7% | PASS |
| mem_reads | `groupby_scan` | 21.31ms | 22.68ms | 1.1× | 0.5% | PASS |
| mem_reads | `index_join` | 4.25ms | 6.34ms | 1.5× | 1.7% | PASS |
| mem_reads | `index_join_scan` | 2.40ms | 4.30ms | 1.8× | 3.1% | PASS |
| mem_reads | `types_table_scan` | 759.76ms | 503.76ms | 0.7× | 0.3% | PASS |
| mem_reads | `table_scan` | 860.11ms | 581.37ms | 0.7× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 69.56ms | 78.26ms | 1.1× | 0.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 108.03ms | 156.74ms | 1.5× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 9.72ms | 15.95ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 34.50ms | 60.28ms | 1.7× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 21.95ms | 34.04ms | 1.6× | 1.5% | PASS |
| mem_writes | `oltp_delete_insert` | 30.65ms | 46.47ms | 1.5× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 14.87ms | 27.33ms | 1.8× | 1.2% | PASS |
| mem_writes | `types_delete_insert` | 16.42ms | 20.30ms | 1.2× | 1.0% | PASS |
| mem_writes | `oltp_read_write` | 45.40ms | 68.16ms | 1.5× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 38.06ms | 23.09ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 10.44ms | 9.33ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_sum_range` | 9.77ms | 9.03ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 2.29ms | 2.26ms | 1.0× | 2.0% | PASS |
| file_reads | `oltp_distinct_range` | 2.94ms | 2.98ms | 1.0× | 2.8% | PASS |
| file_reads | `oltp_index_scan` | 5.09ms | 4.46ms | 0.9× | 1.7% | PASS |
| file_reads | `select_random_points` | 13.09ms | 10.41ms | 0.8× | 1.4% | PASS |
| file_reads | `select_random_ranges` | 5.38ms | 3.80ms | 0.7× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 7.06ms | 7.30ms | 1.0× | 0.7% | PASS |
| file_reads | `groupby_scan` | 21.81ms | 22.77ms | 1.0× | 1.1% | PASS |
| file_reads | `index_join` | 5.52ms | 6.67ms | 1.2× | 1.3% | PASS |
| file_reads | `index_join_scan` | 2.68ms | 4.40ms | 1.6× | 3.0% | PASS |
| file_reads | `types_table_scan` | 762.01ms | 504.05ms | 0.7× | 0.4% | PASS |
| file_reads | `table_scan` | 907.76ms | 580.38ms | 0.6× | 3.0% | PASS |
| file_reads | `oltp_read_only` | 106.01ms | 89.64ms | 0.8× | 1.3% | PASS |
| file_writes | `oltp_bulk_insert` | 117.72ms | 169.97ms | 1.4× | 0.7% | PASS |
| file_writes | `oltp_insert` | 13.21ms | 19.14ms | 1.4× | 1.9% | PASS |
| file_writes | `oltp_update_index` | 49.36ms | 73.61ms | 1.5× | 2.1% | PASS |
| file_writes | `oltp_update_non_index` | 34.17ms | 40.44ms | 1.2× | 2.0% | PASS |
| file_writes | `oltp_delete_insert` | 41.30ms | 54.06ms | 1.3× | 2.2% | PASS |
| file_writes | `oltp_write_only` | 25.95ms | 36.13ms | 1.4× | 2.6% | PASS |
| file_writes | `types_delete_insert` | 24.00ms | 25.30ms | 1.1× | 1.6% | PASS |
| file_writes | `oltp_read_write` | 56.41ms | 75.08ms | 1.3× | 1.7% | PASS |
| ac_reads | `oltp_point_select` | 23.12ms | 22.93ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_range_select` | 9.09ms | 9.27ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_sum_range` | 8.24ms | 8.88ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 2.17ms | 2.23ms | 1.0× | 2.6% | PASS |
| ac_reads | `oltp_distinct_range` | 2.85ms | 2.96ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 3.71ms | 4.36ms | 1.2× | 1.7% | PASS |
| ac_reads | `select_random_points` | 11.87ms | 10.29ms | 0.9× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 3.97ms | 3.82ms | 1.0× | 1.6% | PASS |
| ac_reads | `covering_index_scan` | 5.63ms | 7.30ms | 1.3× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 21.77ms | 22.67ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 4.79ms | 6.54ms | 1.4× | 1.4% | PASS |
| ac_reads | `index_join_scan` | 2.60ms | 4.42ms | 1.7× | 2.6% | PASS |
| ac_reads | `types_table_scan` | 760.48ms | 503.71ms | 0.7× | 0.5% | PASS |
| ac_reads | `table_scan` | 865.72ms | 579.79ms | 0.7× | 0.8% | PASS |
| ac_reads | `oltp_read_only` | 83.92ms | 87.71ms | 1.0× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.42ms | 13.11ms | 1.6× | 1.0% | PASS |
| ac_writes | `oltp_insert_ac` | 9.55ms | 19.43ms | 2.0× | 1.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.50ms | 28.88ms | 2.7× | 2.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.58ms | 16.15ms | 1.9× | 1.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.96ms | 23.33ms | 2.3× | 3.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.66ms | 21.88ms | 2.3× | 2.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.42ms | 16.57ms | 2.0× | 1.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.03ms | 25.56ms | 2.1× | 1.0% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.87ms | 24.24ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_range_select` | 12.02ms | 11.27ms | 0.9× | 3.5% | PASS |
| mem_reads | `oltp_sum_range` | 11.93ms | 10.61ms | 0.9× | 1.9% | PASS |
| mem_reads | `oltp_order_range` | 2.43ms | 2.40ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 3.08ms | 3.13ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.80ms | 4.22ms | 1.5× | 1.5% | PASS |
| mem_reads | `select_random_points` | 16.91ms | 15.99ms | 0.9× | 3.0% | PASS |
| mem_reads | `select_random_ranges` | 4.66ms | 4.28ms | 0.9× | 1.6% | PASS |
| mem_reads | `covering_index_scan` | 4.80ms | 6.79ms | 1.4× | 0.6% | PASS |
| mem_reads | `groupby_scan` | 23.59ms | 24.14ms | 1.0× | 0.5% | PASS |
| mem_reads | `index_join` | 9.45ms | 7.42ms | 0.8× | 1.7% | PASS |
| mem_reads | `index_join_scan` | 2.64ms | 5.27ms | 2.0× | 1.8% | PASS |
| mem_reads | `types_table_scan` | 779.41ms | 583.44ms | 0.7× | 0.7% | PASS |
| mem_reads | `table_scan` | 896.49ms | 652.53ms | 0.7× | 1.0% | PASS |
| mem_reads | `oltp_read_only` | 91.83ms | 93.88ms | 1.0× | 0.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 146.04ms | 194.55ms | 1.3× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 11.52ms | 23.00ms | 2.0× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 45.25ms | 89.25ms | 2.0× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 32.98ms | 53.81ms | 1.6× | 1.4% | PASS |
| mem_writes | `oltp_delete_insert` | 38.84ms | 67.93ms | 1.7× | 1.0% | PASS |
| mem_writes | `oltp_write_only` | 19.95ms | 38.24ms | 1.9× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 28.08ms | 33.11ms | 1.2× | 1.6% | PASS |
| mem_writes | `oltp_read_write` | 68.10ms | 93.22ms | 1.4× | 2.5% | PASS |
| file_reads | `oltp_point_select` | 47.82ms | 30.36ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 14.63ms | 12.23ms | 0.8× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 14.33ms | 11.59ms | 0.8× | 2.0% | PASS |
| file_reads | `oltp_order_range` | 2.75ms | 2.54ms | 0.9× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 3.39ms | 3.25ms | 1.0× | 1.2% | PASS |
| file_reads | `oltp_index_scan` | 5.12ms | 5.06ms | 1.0× | 1.4% | PASS |
| file_reads | `select_random_points` | 21.35ms | 17.61ms | 0.8× | 1.0% | PASS |
| file_reads | `select_random_ranges` | 7.02ms | 5.00ms | 0.7× | 0.7% | PASS |
| file_reads | `covering_index_scan` | 7.12ms | 7.75ms | 1.1× | 0.7% | PASS |
| file_reads | `groupby_scan` | 24.24ms | 24.72ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 11.26ms | 8.44ms | 0.7× | 2.2% | PASS |
| file_reads | `index_join_scan` | 3.19ms | 5.76ms | 1.8× | 3.1% | PASS |
| file_reads | `types_table_scan` | 783.28ms | 583.77ms | 0.7× | 0.9% | PASS |
| file_reads | `table_scan` | 898.90ms | 654.83ms | 0.7× | 3.0% | PASS |
| file_reads | `oltp_read_only` | 128.31ms | 104.10ms | 0.8× | 0.8% | PASS |
| file_writes | `oltp_bulk_insert` | 163.76ms | 212.00ms | 1.3× | 1.5% | PASS |
| file_writes | `oltp_insert` | 15.71ms | 29.25ms | 1.9× | 2.2% | PASS |
| file_writes | `oltp_update_index` | 74.20ms | 120.75ms | 1.6× | 2.0% | PASS |
| file_writes | `oltp_update_non_index` | 57.32ms | 72.08ms | 1.3× | 1.5% | PASS |
| file_writes | `oltp_delete_insert` | 65.07ms | 87.90ms | 1.4× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 39.38ms | 53.70ms | 1.4× | 2.7% | PASS |
| file_writes | `types_delete_insert` | 48.01ms | 45.03ms | 0.9× | 3.5% | PASS |
| file_writes | `oltp_read_write` | 94.83ms | 111.14ms | 1.2× | 1.8% | PASS |
| ac_reads | `oltp_point_select` | 35.31ms | 31.21ms | 0.9× | 1.8% | PASS |
| ac_reads | `oltp_range_select` | 14.35ms | 12.63ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_sum_range` | 14.75ms | 12.27ms | 0.8× | 2.0% | PASS |
| ac_reads | `oltp_order_range` | 2.78ms | 2.65ms | 1.0× | 3.2% | PASS |
| ac_reads | `oltp_distinct_range` | 3.36ms | 3.37ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_index_scan` | 3.99ms | 5.40ms | 1.4× | 1.5% | PASS |
| ac_reads | `select_random_points` | 22.00ms | 18.82ms | 0.9× | 1.4% | PASS |
| ac_reads | `select_random_ranges` | 6.19ms | 5.29ms | 0.9× | 2.0% | PASS |
| ac_reads | `covering_index_scan` | 5.83ms | 7.86ms | 1.3× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 24.29ms | 24.90ms | 1.0× | 0.6% | PASS |
| ac_reads | `index_join` | 11.44ms | 8.73ms | 0.8× | 2.6% | PASS |
| ac_reads | `index_join_scan` | 3.04ms | 5.64ms | 1.9× | 2.7% | PASS |
| ac_reads | `types_table_scan` | 781.18ms | 582.71ms | 0.7× | 0.8% | PASS |
| ac_reads | `table_scan` | 872.89ms | 652.59ms | 0.7× | 1.1% | PASS |
| ac_reads | `oltp_read_only` | 103.35ms | 101.91ms | 1.0× | 0.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.29ms | 12.89ms | 1.4× | 0.6% | PASS |
| ac_writes | `oltp_insert_ac` | 10.46ms | 18.89ms | 1.8× | 1.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.74ms | 31.27ms | 2.9× | 1.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.98ms | 16.54ms | 1.8× | 1.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.20ms | 25.22ms | 2.5× | 1.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.02ms | 23.17ms | 2.3× | 2.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.41ms | 17.14ms | 1.8× | 1.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.26ms | 28.21ms | 2.1× | 1.6% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.76ms | 24.31ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_range_select` | 11.43ms | 11.18ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_sum_range` | 11.35ms | 10.61ms | 0.9× | 0.8% | PASS |
| mem_reads | `oltp_order_range` | 2.36ms | 2.40ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_distinct_range` | 3.04ms | 3.13ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 2.87ms | 4.54ms | 1.6× | 1.3% | PASS |
| mem_reads | `select_random_points` | 17.26ms | 16.10ms | 0.9× | 1.0% | PASS |
| mem_reads | `select_random_ranges` | 4.66ms | 4.40ms | 0.9× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 4.82ms | 7.01ms | 1.5× | 0.7% | PASS |
| mem_reads | `groupby_scan` | 23.32ms | 24.13ms | 1.0× | 0.4% | PASS |
| mem_reads | `index_join` | 9.41ms | 8.11ms | 0.9× | 1.3% | PASS |
| mem_reads | `index_join_scan` | 2.76ms | 5.56ms | 2.0× | 1.7% | PASS |
| mem_reads | `types_table_scan` | 769.79ms | 584.57ms | 0.8× | 0.5% | PASS |
| mem_reads | `table_scan` | 863.66ms | 648.00ms | 0.8× | 1.4% | PASS |
| mem_reads | `oltp_read_only` | 96.01ms | 97.44ms | 1.0× | 1.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 146.39ms | 197.52ms | 1.3× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 11.77ms | 23.60ms | 2.0× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 45.52ms | 89.86ms | 2.0× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 32.57ms | 52.73ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 36.80ms | 64.77ms | 1.8× | 0.9% | PASS |
| mem_writes | `oltp_write_only` | 19.78ms | 38.31ms | 1.9× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 26.31ms | 32.49ms | 1.2× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 66.07ms | 91.97ms | 1.4× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 47.18ms | 29.32ms | 0.6× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 13.66ms | 11.78ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_sum_range` | 13.37ms | 11.21ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 2.65ms | 2.54ms | 1.0× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 3.31ms | 3.27ms | 1.0× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 5.19ms | 5.27ms | 1.0× | 1.5% | PASS |
| file_reads | `select_random_points` | 21.01ms | 17.36ms | 0.8× | 1.4% | PASS |
| file_reads | `select_random_ranges` | 7.03ms | 5.01ms | 0.7× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 7.12ms | 7.72ms | 1.1× | 0.7% | PASS |
| file_reads | `groupby_scan` | 23.64ms | 24.42ms | 1.0× | 0.4% | PASS |
| file_reads | `index_join` | 10.79ms | 8.47ms | 0.8× | 1.5% | PASS |
| file_reads | `index_join_scan` | 3.03ms | 5.51ms | 1.8× | 2.6% | PASS |
| file_reads | `types_table_scan` | 772.82ms | 586.43ms | 0.8× | 0.5% | PASS |
| file_reads | `table_scan` | 880.67ms | 649.22ms | 0.7× | 1.9% | PASS |
| file_reads | `oltp_read_only` | 125.55ms | 102.12ms | 0.8× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 158.42ms | 206.93ms | 1.3× | 0.8% | PASS |
| file_writes | `oltp_insert` | 15.40ms | 28.08ms | 1.8× | 1.6% | PASS |
| file_writes | `oltp_update_index` | 64.47ms | 109.67ms | 1.7× | 1.9% | PASS |
| file_writes | `oltp_update_non_index` | 49.79ms | 66.55ms | 1.3× | 1.7% | PASS |
| file_writes | `oltp_delete_insert` | 57.14ms | 83.32ms | 1.5× | 0.8% | PASS |
| file_writes | `oltp_write_only` | 35.63ms | 50.52ms | 1.4× | 1.4% | PASS |
| file_writes | `types_delete_insert` | 41.12ms | 41.48ms | 1.0× | 1.5% | PASS |
| file_writes | `oltp_read_write` | 89.30ms | 108.01ms | 1.2× | 1.4% | PASS |
| ac_reads | `oltp_point_select` | 33.84ms | 30.70ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_range_select` | 13.13ms | 12.12ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 12.91ms | 11.58ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_order_range` | 2.63ms | 2.60ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.23ms | 3.30ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_index_scan` | 3.98ms | 5.40ms | 1.4× | 1.5% | PASS |
| ac_reads | `select_random_points` | 20.26ms | 17.71ms | 0.9× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 5.75ms | 5.09ms | 0.9× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 5.73ms | 7.78ms | 1.4× | 0.6% | PASS |
| ac_reads | `groupby_scan` | 23.58ms | 24.55ms | 1.0× | 0.6% | PASS |
| ac_reads | `index_join` | 10.41ms | 8.52ms | 0.8× | 1.3% | PASS |
| ac_reads | `index_join_scan` | 2.98ms | 5.53ms | 1.9× | 3.0% | PASS |
| ac_reads | `types_table_scan` | 768.71ms | 583.22ms | 0.8× | 0.4% | PASS |
| ac_reads | `table_scan` | 875.46ms | 644.91ms | 0.7× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 103.43ms | 101.34ms | 1.0× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.37ms | 13.06ms | 1.4× | 1.8% | PASS |
| ac_writes | `oltp_insert_ac` | 10.57ms | 22.96ms | 2.2× | 1.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 11.01ms | 32.27ms | 2.9× | 2.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.07ms | 16.95ms | 1.9× | 1.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.38ms | 23.90ms | 2.3× | 1.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.12ms | 23.30ms | 2.3× | 1.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.48ms | 17.26ms | 1.8× | 1.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.89ms | 28.34ms | 2.0× | 2.1% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 22.84ms | 25.49ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_range_select` | 14.96ms | 15.69ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_sum_range` | 14.39ms | 14.30ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_order_range` | 2.76ms | 2.88ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.45ms | 3.60ms | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_index_scan` | 3.37ms | 4.65ms | 1.4× | 1.6% | PASS |
| mem_reads | `select_random_points` | 22.21ms | 22.82ms | 1.0× | 0.7% | PASS |
| mem_reads | `select_random_ranges` | 5.24ms | 6.06ms | 1.2× | 0.8% | PASS |
| mem_reads | `covering_index_scan` | 4.80ms | 7.08ms | 1.5× | 0.6% | PASS |
| mem_reads | `groupby_scan` | 25.29ms | 27.20ms | 1.1× | 0.3% | PASS |
| mem_reads | `index_join` | 5.87ms | 8.71ms | 1.5× | 1.1% | PASS |
| mem_reads | `index_join_scan` | 2.96ms | 5.05ms | 1.7× | 3.4% | PASS |
| mem_reads | `types_table_scan` | 783.60ms | 563.69ms | 0.7× | 0.8% | PASS |
| mem_reads | `table_scan` | 906.37ms | 641.47ms | 0.7× | 2.4% | PASS |
| mem_reads | `oltp_read_only` | 105.89ms | 113.86ms | 1.1× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 151.34ms | 193.14ms | 1.3× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 12.49ms | 21.66ms | 1.7× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 47.89ms | 88.08ms | 1.8× | 0.9% | PASS |
| mem_writes | `oltp_update_non_index` | 34.42ms | 54.47ms | 1.6× | 1.0% | PASS |
| mem_writes | `oltp_delete_insert` | 34.76ms | 62.49ms | 1.8× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 19.15ms | 36.18ms | 1.9× | 0.9% | PASS |
| mem_writes | `types_delete_insert` | 21.57ms | 31.72ms | 1.5× | 1.0% | PASS |
| mem_writes | `oltp_read_write` | 67.42ms | 96.60ms | 1.4× | 0.6% | PASS |
| file_reads | `oltp_point_select` | 43.31ms | 29.38ms | 0.7× | 0.5% | PASS |
| file_reads | `oltp_range_select` | 16.45ms | 15.92ms | 1.0× | 0.9% | PASS |
| file_reads | `oltp_sum_range` | 15.79ms | 14.59ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_order_range` | 2.92ms | 2.89ms | 1.0× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 3.59ms | 3.63ms | 1.0× | 2.5% | PASS |
| file_reads | `oltp_index_scan` | 5.52ms | 5.02ms | 0.9× | 1.2% | PASS |
| file_reads | `select_random_points` | 23.28ms | 22.21ms | 1.0× | 0.8% | PASS |
| file_reads | `select_random_ranges` | 7.40ms | 6.46ms | 0.9× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 7.12ms | 7.54ms | 1.1× | 0.5% | PASS |
| file_reads | `groupby_scan` | 25.58ms | 27.34ms | 1.1× | 0.4% | PASS |
| file_reads | `index_join` | 7.15ms | 8.92ms | 1.2× | 1.4% | PASS |
| file_reads | `index_join_scan` | 3.27ms | 5.26ms | 1.6× | 3.0% | PASS |
| file_reads | `types_table_scan` | 778.93ms | 561.64ms | 0.7× | 0.6% | PASS |
| file_reads | `table_scan` | 900.72ms | 638.59ms | 0.7× | 3.6% | PASS |
| file_reads | `oltp_read_only` | 131.42ms | 118.85ms | 0.9× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 160.50ms | 199.09ms | 1.2× | 0.7% | PASS |
| file_writes | `oltp_insert` | 15.72ms | 24.49ms | 1.6× | 1.8% | PASS |
| file_writes | `oltp_update_index` | 58.70ms | 87.12ms | 1.5× | 2.0% | PASS |
| file_writes | `oltp_update_non_index` | 42.81ms | 54.13ms | 1.3× | 2.1% | PASS |
| file_writes | `oltp_delete_insert` | 44.14ms | 62.31ms | 1.4× | 2.8% | PASS |
| file_writes | `oltp_write_only` | 28.24ms | 39.63ms | 1.4× | 3.3% | PASS |
| file_writes | `types_delete_insert` | 28.47ms | 34.57ms | 1.2× | 1.7% | PASS |
| file_writes | `oltp_read_write` | 74.44ms | 97.11ms | 1.3× | 1.6% | PASS |
| ac_reads | `oltp_point_select` | 27.93ms | 28.70ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 14.00ms | 15.56ms | 1.1× | 2.4% | PASS |
| ac_reads | `oltp_sum_range` | 14.29ms | 14.47ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 2.79ms | 2.87ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_distinct_range` | 3.50ms | 3.60ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 4.07ms | 4.96ms | 1.2× | 1.6% | PASS |
| ac_reads | `select_random_points` | 21.33ms | 21.89ms | 1.0× | 0.9% | PASS |
| ac_reads | `select_random_ranges` | 5.80ms | 6.35ms | 1.1× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 5.56ms | 7.34ms | 1.3× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 25.17ms | 27.12ms | 1.1× | 0.3% | PASS |
| ac_reads | `index_join` | 6.33ms | 8.44ms | 1.3× | 1.9% | PASS |
| ac_reads | `index_join_scan` | 3.08ms | 5.01ms | 1.6× | 2.2% | PASS |
| ac_reads | `types_table_scan` | 770.42ms | 557.62ms | 0.7× | 0.3% | PASS |
| ac_reads | `table_scan` | 889.30ms | 633.26ms | 0.7× | 0.9% | PASS |
| ac_reads | `oltp_read_only` | 105.98ms | 117.16ms | 1.1× | 0.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.76ms | 12.66ms | 1.4× | 0.6% | PASS |
| ac_writes | `oltp_insert_ac` | 9.79ms | 20.21ms | 2.1× | 1.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.42ms | 27.67ms | 2.7× | 1.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.90ms | 16.01ms | 1.8× | 1.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.53ms | 21.73ms | 2.3× | 1.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.70ms | 21.06ms | 2.2× | 2.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.59ms | 16.43ms | 1.9× | 1.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.76ms | 26.43ms | 2.1× | 1.6% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 51s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 22.62ms | 38.00ms | 59.5% | 1.6% | PASS |
| `status_dirty_many_tables` | 25.07ms | 42.00ms | 59.7% | 0.8% | PASS |
| `diff_regular_working_one_table` | 21.52ms | 33.00ms | 65.2% | 1.2% | PASS |
| `diff_regular_working_many_tables` | 28.01ms | 50.00ms | 56.0% | 0.8% | PASS |
| `diff_stat_working_many_tables` | 27.91ms | 48.00ms | 58.1% | 0.8% | PASS |
| `diff_schema_working_many_tables` | 28.30ms | 48.00ms | 59.0% | 1.1% | PASS |
| `branch_list_many_branches` | 15.97ms | 25.00ms | 63.9% | 1.3% | PASS |
| `branch_create_delete` | 17.20ms | 27.00ms | 63.7% | 1.3% | PASS |
| `at_literal_deep_history` | 16.99ms | 28.00ms | 60.7% | 1.1% | PASS |
| `diff_literal_deep_history` | 17.14ms | 28.00ms | 61.2% | 0.9% | PASS |
| `history_literal_deep_history` | 17.65ms | 30.00ms | 58.8% | 1.0% | PASS |
| `checkout_branch_clean` | 22.57ms | 43.00ms | 52.5% | 0.9% | PASS |
| `merge_data_no_conflicts` | 18.51ms | 33.00ms | 56.1% | 1.0% | PASS |
| `merge_data_secondary_index` | 629.95ms | 944.00ms | 66.7% | 0.6% | PASS |
| `merge_schema_no_conflicts` | 15.08ms | 24.00ms | 62.8% | 1.2% | PASS |
| `merge_data_conflicts` | 20.60ms | 33.00ms | 62.4% | 0.8% | PASS |
| `merge_data_conflicts_with_resolve` | 21.37ms | 34.00ms | 62.8% | 0.6% | PASS |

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
| copy_fsync | candidate | 46.162 | 45.902–61.589 | 44.315 | 2166.28 | 107968301 |
| push_initial | candidate | 304.315 | 301.713–313.300 | 303.348 | 328.61 | 107956807 |
| clone_initial | candidate | 338.347 | 333.751–342.217 | 325.695 | 295.55 | 108475105 |
| push_noop | candidate | 0.363 | 0.308–0.417 | 0.198 | — | 0 |
| fetch_noop | candidate | 0.082 | 0.079–0.087 | 0.083 | — | 0 |
| push_incremental | candidate | 41.970 | 41.671–45.056 | 40.867 | 23.83 | 7909775 |
| fetch_incremental | candidate | 48.457 | 48.176–49.772 | 47.342 | 20.64 | 7910084 |
| pull_fast_forward | candidate | 49.484 | 49.271–50.627 | 48.082 | 20.21 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.52 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.52 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.76 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.76 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.76 | 10.738 | 7.910 | 1374 | 125 |
| fetch_incremental | candidate | 41.76 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.76 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 5725.256 | 5716.505–5805.516 | 315.869 | 174.66 | 1087718066 |
| push_initial | candidate | 7150.554 | 7102.467–7425.679 | 3413.358 | 139.85 | 1079566310 |
| clone_initial | candidate | 7357.010 | 7219.229–7853.306 | 3635.313 | 135.92 | 1102407396 |
| push_noop | candidate | 0.653 | 0.629–0.750 | 0.278 | — | 0 |
| fetch_noop | candidate | 0.121 | 0.111–0.332 | 0.123 | — | 0 |
| push_incremental | candidate | 243.024 | 226.753–266.137 | 175.624 | 4.11 | 15806003 |
| fetch_incremental | candidate | 252.888 | 239.602–265.553 | 180.335 | 3.95 | 15806513 |
| pull_fast_forward | candidate | 255.898 | 254.032–275.839 | 185.768 | 3.91 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.88 | 2091.212 | 1087.622 | 263335 | 20541 |
| clone_initial | candidate | 131.60 | 2178.010 | 1133.868 | 284001 | 32259 |
| push_noop | candidate | 44.57 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.57 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.48 | 47.116 | 15.928 | 10207 | 313 |
| fetch_incremental | candidate | 50.47 | 62.696 | 15.928 | 14006 | 313 |
| pull_fast_forward | candidate | 50.55 | 62.699 | 16.978 | 14022 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
