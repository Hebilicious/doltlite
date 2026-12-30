# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-30 19:06 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/52799905473)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.10× | 1.3% | **PASS** |
| Writes | 1.63× | 1.4% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.83× | 1.2% | **PASS** |
| Writes | 1.13× | 4.6% | **PASS** |
| Autocommit writes | 2.25× | 9.2% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.10× | 1.9% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.09× | 1.5% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.09× | 1.2% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.13× | 1.2% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.52× | 1.9% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.78× | 1.4% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.67× | 1.3% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.56× | 1.2% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.76× | 1.2% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.82× | 1.5% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.92× | 1.3% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.83× | 0.9% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 0.94× | 7.0% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.16× | 4.1% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.42× | 1.7% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.00× | 4.6% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.01× | 0.9% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.01× | 1.6% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.03× | 1.1% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.04× | 0.8% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.38× | 23.4% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.02× | 7.0% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 2.09× | 1.6% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.51× | 25.0% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.28ms | 22.40ms | 1.2× | 1.8% | PASS |
| mem_reads | `oltp_range_select` | 8.95ms | 9.25ms | 1.0× | 2.0% | PASS |
| mem_reads | `oltp_sum_range` | 8.15ms | 8.63ms | 1.1× | 2.3% | PASS |
| mem_reads | `oltp_order_range` | 2.17ms | 2.31ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_distinct_range` | 3.04ms | 3.16ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 3.13ms | 3.98ms | 1.3× | 2.4% | PASS |
| mem_reads | `select_random_points` | 10.69ms | 9.40ms | 0.9× | 3.6% | PASS |
| mem_reads | `select_random_ranges` | 3.63ms | 3.69ms | 1.0× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 5.88ms | 7.67ms | 1.3× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 25.01ms | 26.79ms | 1.1× | 0.8% | PASS |
| mem_reads | `index_join` | 4.50ms | 6.23ms | 1.4× | 1.9% | PASS |
| mem_reads | `index_join_scan` | 2.74ms | 4.54ms | 1.7× | 3.5% | PASS |
| mem_reads | `types_table_scan` | 852.00ms | 650.08ms | 0.8× | 1.6% | PASS |
| mem_reads | `table_scan` | 1.03s | 743.14ms | 0.7× | 3.1% | PASS |
| mem_reads | `oltp_read_only` | 86.73ms | 90.93ms | 1.0× | 2.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 140.88ms | 207.06ms | 1.5× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 12.21ms | 20.14ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 40.57ms | 70.69ms | 1.7× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 30.25ms | 43.59ms | 1.4× | 1.6% | PASS |
| mem_writes | `oltp_delete_insert` | 38.77ms | 60.06ms | 1.5× | 2.2% | PASS |
| mem_writes | `oltp_write_only` | 19.30ms | 34.60ms | 1.8× | 2.6% | PASS |
| mem_writes | `types_delete_insert` | 20.55ms | 24.28ms | 1.2× | 2.2% | PASS |
| mem_writes | `oltp_read_write` | 60.49ms | 81.29ms | 1.3× | 3.2% | PASS |
| file_reads | `oltp_point_select` | 90.77ms | 39.84ms | 0.4× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 17.29ms | 11.65ms | 0.7× | 1.2% | PASS |
| file_reads | `oltp_sum_range` | 16.05ms | 10.82ms | 0.7× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 3.05ms | 2.61ms | 0.9× | 0.7% | PASS |
| file_reads | `oltp_distinct_range` | 3.88ms | 3.44ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 10.65ms | 6.24ms | 0.6× | 1.1% | PASS |
| file_reads | `select_random_points` | 19.74ms | 12.13ms | 0.6× | 1.5% | PASS |
| file_reads | `select_random_ranges` | 10.99ms | 5.55ms | 0.5× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 13.60ms | 9.88ms | 0.7× | 1.4% | PASS |
| file_reads | `groupby_scan` | 26.47ms | 27.38ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 8.70ms | 8.05ms | 0.9× | 1.7% | PASS |
| file_reads | `index_join_scan` | 3.57ms | 4.90ms | 1.4× | 3.7% | PASS |
| file_reads | `types_table_scan` | 908.08ms | 668.33ms | 0.7× | 1.2% | PASS |
| file_reads | `table_scan` | 1.07s | 750.20ms | 0.7× | 1.5% | PASS |
| file_reads | `oltp_read_only` | 188.92ms | 115.93ms | 0.6× | 1.2% | PASS |
| file_writes | `oltp_bulk_insert` | 192.26ms | 259.52ms | 1.3× | 7.7% | PASS |
| file_writes | `oltp_insert` | 28.70ms | 31.52ms | 1.1× | 6.0% | PASS |
| file_writes | `oltp_update_index` | 145.13ms | 135.10ms | 0.9× | 6.3% | PASS |
| file_writes | `oltp_update_non_index` | 126.83ms | 94.55ms | 0.7× | 12.8% | PASS |
| file_writes | `oltp_delete_insert` | 125.56ms | 107.54ms | 0.9× | 8.1% | PASS |
| file_writes | `oltp_write_only` | 90.80ms | 77.14ms | 0.8× | 6.2% | PASS |
| file_writes | `types_delete_insert` | 74.74ms | 54.28ms | 0.7× | 9.8% | PASS |
| file_writes | `oltp_read_write` | 128.80ms | 119.32ms | 0.9× | 6.3% | PASS |
| ac_reads | `oltp_point_select` | 43.71ms | 39.67ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 11.75ms | 11.22ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_sum_range` | 10.42ms | 10.45ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_order_range` | 2.58ms | 2.59ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 3.39ms | 3.43ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_index_scan` | 5.81ms | 5.99ms | 1.0× | 0.9% | PASS |
| ac_reads | `select_random_points` | 13.27ms | 11.23ms | 0.8× | 1.3% | PASS |
| ac_reads | `select_random_ranges` | 6.22ms | 5.51ms | 0.9× | 0.7% | PASS |
| ac_reads | `covering_index_scan` | 8.76ms | 9.74ms | 1.1× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 25.58ms | 27.25ms | 1.1× | 1.0% | PASS |
| ac_reads | `index_join` | 6.17ms | 7.62ms | 1.2× | 0.9% | PASS |
| ac_reads | `index_join_scan` | 3.09ms | 4.65ms | 1.5× | 1.9% | PASS |
| ac_reads | `types_table_scan` | 842.02ms | 651.85ms | 0.8× | 0.5% | PASS |
| ac_reads | `table_scan` | 953.85ms | 726.68ms | 0.8× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 114.66ms | 112.98ms | 1.0× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.65ms | 31.43ms | 1.8× | 13.5% | PASS |
| ac_writes | `oltp_insert_ac` | 23.33ms | 48.91ms | 2.1× | 37.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.52ms | 81.56ms | 3.3× | 47.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 18.30ms | 43.31ms | 2.4× | 24.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.09ms | 55.74ms | 2.5× | 24.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 20.06ms | 52.69ms | 2.6× | 22.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.08ms | 40.98ms | 2.1× | 18.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.11ms | 60.77ms | 2.3× | 18.3% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 34.82ms | 36.88ms | 1.1× | 2.8% | PASS |
| mem_reads | `oltp_range_select` | 16.37ms | 15.17ms | 0.9× | 2.4% | PASS |
| mem_reads | `oltp_sum_range` | 14.68ms | 14.76ms | 1.0× | 2.4% | PASS |
| mem_reads | `oltp_order_range` | 3.18ms | 3.26ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 4.33ms | 4.36ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.87ms | 6.01ms | 1.6× | 1.3% | PASS |
| mem_reads | `select_random_points` | 21.14ms | 21.06ms | 1.0× | 3.2% | PASS |
| mem_reads | `select_random_ranges` | 6.43ms | 6.49ms | 1.0× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 7.63ms | 10.94ms | 1.4× | 1.1% | PASS |
| mem_reads | `groupby_scan` | 34.63ms | 34.26ms | 1.0× | 1.0% | PASS |
| mem_reads | `index_join` | 10.32ms | 9.46ms | 0.9× | 2.2% | PASS |
| mem_reads | `index_join_scan` | 3.64ms | 6.22ms | 1.7× | 2.4% | PASS |
| mem_reads | `types_table_scan` | 1.05s | 873.45ms | 0.8× | 0.9% | PASS |
| mem_reads | `table_scan` | 1.19s | 973.54ms | 0.8× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 136.29ms | 138.73ms | 1.0× | 1.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 239.06ms | 336.15ms | 1.4× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 17.71ms | 37.94ms | 2.1× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 63.84ms | 134.94ms | 2.1× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 47.55ms | 83.81ms | 1.8× | 2.1% | PASS |
| mem_writes | `oltp_delete_insert` | 53.25ms | 100.50ms | 1.9× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 27.48ms | 59.00ms | 2.1× | 1.4% | PASS |
| mem_writes | `types_delete_insert` | 38.75ms | 51.15ms | 1.3× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 96.26ms | 137.68ms | 1.4× | 1.6% | PASS |
| file_reads | `oltp_point_select` | 104.74ms | 54.95ms | 0.5× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 24.02ms | 17.25ms | 0.7× | 2.7% | PASS |
| file_reads | `oltp_sum_range` | 22.44ms | 16.96ms | 0.8× | 1.8% | PASS |
| file_reads | `oltp_order_range` | 4.13ms | 3.58ms | 0.9× | 2.3% | PASS |
| file_reads | `oltp_distinct_range` | 5.25ms | 4.69ms | 0.9× | 1.9% | PASS |
| file_reads | `oltp_index_scan` | 11.00ms | 8.21ms | 0.7× | 1.4% | PASS |
| file_reads | `select_random_points` | 30.55ms | 23.98ms | 0.8× | 2.6% | PASS |
| file_reads | `select_random_ranges` | 13.78ms | 8.60ms | 0.6× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 14.89ms | 13.28ms | 0.9× | 1.3% | PASS |
| file_reads | `groupby_scan` | 35.80ms | 34.52ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 14.56ms | 11.28ms | 0.8× | 2.2% | PASS |
| file_reads | `index_join_scan` | 4.65ms | 6.54ms | 1.4× | 2.2% | PASS |
| file_reads | `types_table_scan` | 1.05s | 877.02ms | 0.8× | 0.9% | PASS |
| file_reads | `table_scan` | 1.19s | 975.21ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_read_only` | 242.87ms | 166.82ms | 0.7× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 264.67ms | 354.95ms | 1.3× | 0.9% | PASS |
| file_writes | `oltp_insert` | 25.90ms | 44.15ms | 1.7× | 2.2% | PASS |
| file_writes | `oltp_update_index` | 131.97ms | 156.50ms | 1.2× | 8.6% | PASS |
| file_writes | `oltp_update_non_index` | 102.09ms | 100.44ms | 1.0× | 12.8% | PASS |
| file_writes | `oltp_delete_insert` | 97.68ms | 118.73ms | 1.2× | 2.1% | PASS |
| file_writes | `oltp_write_only` | 86.26ms | 74.42ms | 0.9× | 9.8% | PASS |
| file_writes | `types_delete_insert` | 72.94ms | 63.98ms | 0.9× | 1.4% | PASS |
| file_writes | `oltp_read_write` | 146.77ms | 153.20ms | 1.0× | 6.1% | PASS |
| ac_reads | `oltp_point_select` | 59.09ms | 55.11ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 20.10ms | 17.38ms | 0.9× | 2.0% | PASS |
| ac_reads | `oltp_sum_range` | 17.98ms | 17.10ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_order_range` | 3.69ms | 3.59ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_distinct_range` | 4.78ms | 4.68ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_index_scan` | 6.54ms | 8.26ms | 1.3× | 1.7% | PASS |
| ac_reads | `select_random_points` | 26.12ms | 23.98ms | 0.9× | 2.2% | PASS |
| ac_reads | `select_random_ranges` | 9.28ms | 8.59ms | 0.9× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 10.34ms | 13.26ms | 1.3× | 1.3% | PASS |
| ac_reads | `groupby_scan` | 35.41ms | 34.55ms | 1.0× | 0.9% | PASS |
| ac_reads | `index_join` | 12.38ms | 11.31ms | 0.9× | 2.8% | PASS |
| ac_reads | `index_join_scan` | 4.20ms | 6.61ms | 1.6× | 1.6% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 875.84ms | 0.8× | 0.7% | PASS |
| ac_reads | `table_scan` | 1.19s | 975.89ms | 0.8× | 1.3% | PASS |
| ac_reads | `oltp_read_only` | 174.28ms | 166.89ms | 1.0× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 24.22ms | 35.40ms | 1.5× | 8.2% | PASS |
| ac_writes | `oltp_insert_ac` | 26.43ms | 46.10ms | 1.7× | 6.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.25ms | 72.17ms | 2.6× | 7.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.03ms | 43.30ms | 1.9× | 7.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.97ms | 59.46ms | 2.4× | 5.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.53ms | 56.14ms | 2.2× | 5.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.91ms | 43.55ms | 1.9× | 7.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.07ms | 64.60ms | 2.0× | 5.0% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.16ms | 23.73ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_range_select` | 11.41ms | 11.11ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_sum_range` | 11.33ms | 10.58ms | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_order_range` | 2.40ms | 2.44ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.07ms | 3.16ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 2.91ms | 4.67ms | 1.6× | 1.2% | PASS |
| mem_reads | `select_random_points` | 17.59ms | 16.45ms | 0.9× | 1.5% | PASS |
| mem_reads | `select_random_ranges` | 4.68ms | 4.43ms | 0.9× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 4.82ms | 7.08ms | 1.5× | 0.6% | PASS |
| mem_reads | `groupby_scan` | 23.39ms | 24.27ms | 1.0× | 0.4% | PASS |
| mem_reads | `index_join` | 9.49ms | 8.16ms | 0.9× | 1.2% | PASS |
| mem_reads | `index_join_scan` | 2.74ms | 5.39ms | 2.0× | 1.8% | PASS |
| mem_reads | `types_table_scan` | 766.78ms | 583.10ms | 0.8× | 0.7% | PASS |
| mem_reads | `table_scan` | 864.48ms | 649.06ms | 0.8× | 1.0% | PASS |
| mem_reads | `oltp_read_only` | 95.71ms | 96.86ms | 1.0× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 145.95ms | 196.65ms | 1.3× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 11.82ms | 23.88ms | 2.0× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 45.70ms | 91.77ms | 2.0× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 33.73ms | 54.71ms | 1.6× | 1.8% | PASS |
| mem_writes | `oltp_delete_insert` | 38.18ms | 68.24ms | 1.8× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 20.19ms | 39.18ms | 1.9× | 1.6% | PASS |
| mem_writes | `types_delete_insert` | 26.52ms | 32.80ms | 1.2× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 66.78ms | 93.29ms | 1.4× | 1.8% | PASS |
| file_reads | `oltp_point_select` | 47.94ms | 29.60ms | 0.6× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 13.87ms | 11.86ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 13.12ms | 11.07ms | 0.8× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 2.66ms | 2.55ms | 1.0× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 3.32ms | 3.27ms | 1.0× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 5.21ms | 5.32ms | 1.0× | 1.0% | PASS |
| file_reads | `select_random_points` | 21.27ms | 17.59ms | 0.8× | 1.7% | PASS |
| file_reads | `select_random_ranges` | 7.13ms | 5.08ms | 0.7× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 7.13ms | 7.74ms | 1.1× | 0.7% | PASS |
| file_reads | `groupby_scan` | 23.61ms | 24.47ms | 1.0× | 0.4% | PASS |
| file_reads | `index_join` | 11.04ms | 8.64ms | 0.8× | 2.2% | PASS |
| file_reads | `index_join_scan` | 3.08ms | 5.59ms | 1.8× | 3.5% | PASS |
| file_reads | `types_table_scan` | 776.63ms | 586.05ms | 0.8× | 0.8% | PASS |
| file_reads | `table_scan` | 871.68ms | 643.22ms | 0.7× | 1.0% | PASS |
| file_reads | `oltp_read_only` | 131.15ms | 105.17ms | 0.8× | 1.7% | PASS |
| file_writes | `oltp_bulk_insert` | 157.78ms | 206.31ms | 1.3× | 0.9% | PASS |
| file_writes | `oltp_insert` | 15.38ms | 28.21ms | 1.8× | 1.5% | PASS |
| file_writes | `oltp_update_index` | 62.68ms | 107.61ms | 1.7× | 2.0% | PASS |
| file_writes | `oltp_update_non_index` | 46.89ms | 63.98ms | 1.4× | 1.8% | PASS |
| file_writes | `oltp_delete_insert` | 53.98ms | 79.22ms | 1.5× | 1.9% | PASS |
| file_writes | `oltp_write_only` | 32.93ms | 47.73ms | 1.4× | 1.4% | PASS |
| file_writes | `types_delete_insert` | 39.01ms | 39.17ms | 1.0× | 1.6% | PASS |
| file_writes | `oltp_read_write` | 80.17ms | 100.54ms | 1.3× | 1.7% | PASS |
| ac_reads | `oltp_point_select` | 31.95ms | 29.32ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 12.32ms | 11.71ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_sum_range` | 12.26ms | 11.20ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_order_range` | 2.55ms | 2.54ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_distinct_range` | 3.20ms | 3.24ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 3.83ms | 5.24ms | 1.4× | 1.8% | PASS |
| ac_reads | `select_random_points` | 19.28ms | 17.10ms | 0.9× | 1.4% | PASS |
| ac_reads | `select_random_ranges` | 5.68ms | 4.98ms | 0.9× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 5.64ms | 7.70ms | 1.4× | 0.6% | PASS |
| ac_reads | `groupby_scan` | 23.41ms | 24.37ms | 1.0× | 0.5% | PASS |
| ac_reads | `index_join` | 10.46ms | 8.66ms | 0.8× | 1.9% | PASS |
| ac_reads | `index_join_scan` | 3.05ms | 5.71ms | 1.9× | 3.8% | PASS |
| ac_reads | `types_table_scan` | 774.12ms | 585.28ms | 0.8× | 0.7% | PASS |
| ac_reads | `table_scan` | 878.84ms | 644.51ms | 0.7× | 1.0% | PASS |
| ac_reads | `oltp_read_only` | 103.87ms | 102.05ms | 1.0× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.27ms | 12.87ms | 1.4× | 0.8% | PASS |
| ac_writes | `oltp_insert_ac` | 10.33ms | 22.16ms | 2.1× | 1.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.68ms | 31.09ms | 2.9× | 1.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.06ms | 16.64ms | 1.8× | 1.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.30ms | 24.07ms | 2.3× | 1.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.16ms | 23.46ms | 2.3× | 1.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.45ms | 17.08ms | 1.8× | 1.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.84ms | 28.68ms | 2.1× | 1.7% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.76ms | 29.72ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_range_select` | 15.54ms | 17.00ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_sum_range` | 14.26ms | 16.23ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_order_range` | 3.01ms | 3.20ms | 1.1× | 0.7% | PASS |
| mem_reads | `oltp_distinct_range` | 3.87ms | 4.05ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.69ms | 4.80ms | 1.3× | 2.5% | PASS |
| mem_reads | `select_random_points` | 21.72ms | 22.09ms | 1.0× | 1.6% | PASS |
| mem_reads | `select_random_ranges` | 6.00ms | 6.47ms | 1.1× | 1.2% | PASS |
| mem_reads | `covering_index_scan` | 5.94ms | 7.98ms | 1.3× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 30.33ms | 32.73ms | 1.1× | 0.8% | PASS |
| mem_reads | `index_join` | 6.19ms | 8.64ms | 1.4× | 2.2% | PASS |
| mem_reads | `index_join_scan` | 3.25ms | 5.23ms | 1.6× | 1.8% | PASS |
| mem_reads | `types_table_scan` | 855.88ms | 719.73ms | 0.8× | 0.7% | PASS |
| mem_reads | `table_scan` | 1.03s | 797.79ms | 0.8× | 1.4% | PASS |
| mem_reads | `oltp_read_only` | 116.86ms | 129.16ms | 1.1× | 1.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 194.74ms | 246.52ms | 1.3× | 1.1% | PASS |
| mem_writes | `oltp_insert` | 15.15ms | 25.61ms | 1.7× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 53.13ms | 91.18ms | 1.7× | 1.3% | PASS |
| mem_writes | `oltp_update_non_index` | 41.37ms | 61.03ms | 1.5× | 0.7% | PASS |
| mem_writes | `oltp_delete_insert` | 39.45ms | 67.62ms | 1.7× | 0.6% | PASS |
| mem_writes | `oltp_write_only` | 22.33ms | 40.89ms | 1.8× | 1.3% | PASS |
| mem_writes | `types_delete_insert` | 26.16ms | 34.98ms | 1.3× | 1.7% | PASS |
| mem_writes | `oltp_read_write` | 75.76ms | 108.81ms | 1.4× | 1.2% | PASS |
| file_reads | `oltp_point_select` | 95.99ms | 46.04ms | 0.5× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 23.02ms | 18.84ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_sum_range` | 21.57ms | 18.09ms | 0.8× | 1.4% | PASS |
| file_reads | `oltp_order_range` | 3.78ms | 3.42ms | 0.9× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 4.67ms | 4.30ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 10.71ms | 6.73ms | 0.6× | 0.9% | PASS |
| file_reads | `select_random_points` | 28.95ms | 23.75ms | 0.8× | 1.2% | PASS |
| file_reads | `select_random_ranges` | 13.01ms | 8.29ms | 0.6× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 13.35ms | 10.06ms | 0.8× | 0.8% | PASS |
| file_reads | `groupby_scan` | 30.93ms | 32.97ms | 1.1× | 0.9% | PASS |
| file_reads | `index_join` | 10.06ms | 9.70ms | 1.0× | 0.8% | PASS |
| file_reads | `index_join_scan` | 4.00ms | 5.27ms | 1.3× | 1.3% | PASS |
| file_reads | `types_table_scan` | 852.14ms | 715.51ms | 0.8× | 0.3% | PASS |
| file_reads | `table_scan` | 972.24ms | 786.79ms | 0.8× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 217.19ms | 152.20ms | 0.7× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 251.35ms | 301.46ms | 1.2× | 2.1% | PASS |
| file_writes | `oltp_insert` | 29.68ms | 43.81ms | 1.5× | 3.9% | PASS |
| file_writes | `oltp_update_index` | 165.27ms | 158.87ms | 1.0× | 3.6% | PASS |
| file_writes | `oltp_update_non_index` | 139.82ms | 109.25ms | 0.8× | 2.0% | PASS |
| file_writes | `oltp_delete_insert` | 139.93ms | 123.57ms | 0.9× | 5.4% | PASS |
| file_writes | `oltp_write_only` | 101.62ms | 88.85ms | 0.9× | 6.7% | PASS |
| file_writes | `types_delete_insert` | 90.43ms | 79.63ms | 0.9× | 14.3% | PASS |
| file_writes | `oltp_read_write` | 162.60ms | 157.18ms | 1.0× | 10.1% | PASS |
| ac_reads | `oltp_point_select` | 49.50ms | 45.78ms | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_range_select` | 18.59ms | 18.87ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_sum_range` | 16.86ms | 18.01ms | 1.1× | 0.9% | PASS |
| ac_reads | `oltp_order_range` | 3.37ms | 3.43ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_distinct_range` | 4.22ms | 4.30ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_index_scan` | 6.38ms | 6.72ms | 1.1× | 0.8% | PASS |
| ac_reads | `select_random_points` | 24.31ms | 23.73ms | 1.0× | 0.7% | PASS |
| ac_reads | `select_random_ranges` | 8.49ms | 8.28ms | 1.0× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 8.74ms | 10.06ms | 1.2× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 30.51ms | 32.93ms | 1.1× | 0.5% | PASS |
| ac_reads | `index_join` | 7.87ms | 9.76ms | 1.2× | 1.1% | PASS |
| ac_reads | `index_join_scan` | 3.62ms | 5.28ms | 1.5× | 1.7% | PASS |
| ac_reads | `types_table_scan` | 852.37ms | 716.39ms | 0.8× | 0.4% | PASS |
| ac_reads | `table_scan` | 975.19ms | 788.16ms | 0.8× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 151.01ms | 152.74ms | 1.0× | 0.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.35ms | 32.08ms | 1.7× | 33.3% | PASS |
| ac_writes | `oltp_insert_ac` | 21.23ms | 53.91ms | 2.5× | 22.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.22ms | 77.94ms | 2.9× | 28.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 18.74ms | 44.79ms | 2.4× | 27.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.36ms | 62.86ms | 2.9× | 37.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 20.01ms | 55.23ms | 2.8× | 13.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.18ms | 43.45ms | 2.4× | 10.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 25.92ms | 68.53ms | 2.6× | 11.4% | PASS |

</details>

</details>

## Version-control latency

Wall time: 5m 31s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 21.35ms | 38.00ms | 56.2% | 1.7% | PASS |
| `status_dirty_many_tables` | 23.67ms | 42.00ms | 56.4% | 2.1% | PASS |
| `diff_regular_working_one_table` | 20.81ms | 33.00ms | 63.1% | 2.0% | PASS |
| `diff_regular_working_many_tables` | 25.96ms | 50.00ms | 51.9% | 1.6% | PASS |
| `diff_stat_working_many_tables` | 25.79ms | 48.00ms | 53.7% | 1.4% | PASS |
| `diff_schema_working_many_tables` | 26.07ms | 48.00ms | 54.3% | 1.5% | PASS |
| `branch_list_many_branches` | 16.40ms | 25.00ms | 65.6% | 2.6% | PASS |
| `branch_create_delete` | 18.36ms | 27.00ms | 68.0% | 1.7% | PASS |
| `at_literal_deep_history` | 17.70ms | 28.00ms | 63.2% | 1.8% | PASS |
| `diff_literal_deep_history` | 17.66ms | 28.00ms | 63.1% | 1.6% | PASS |
| `history_literal_deep_history` | 18.49ms | 30.00ms | 61.6% | 1.8% | PASS |
| `checkout_branch_clean` | 21.86ms | 43.00ms | 50.8% | 1.3% | PASS |
| `merge_data_no_conflicts` | 19.82ms | 33.00ms | 60.0% | 1.8% | PASS |
| `merge_data_secondary_index` | 640.85ms | 944.00ms | 67.9% | 3.2% | PASS |
| `merge_schema_no_conflicts` | 14.81ms | 24.00ms | 61.7% | 1.1% | PASS |
| `merge_data_conflicts` | 21.46ms | 33.00ms | 65.0% | 0.6% | PASS |
| `merge_data_conflicts_with_resolve` | 21.78ms | 34.00ms | 64.1% | 2.1% | PASS |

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
| copy_fsync | candidate | 443.436 | 389.090–525.970 | 31.458 | 225.51 | 107968301 |
| push_initial | candidate | 671.911 | 666.579–679.115 | 311.356 | 148.83 | 107956807 |
| clone_initial | candidate | 688.479 | 681.270–701.417 | 327.390 | 145.25 | 108475105 |
| push_noop | candidate | 0.541 | 0.531–0.578 | 0.264 | — | 0 |
| fetch_noop | candidate | 0.121 | 0.103–0.123 | 0.122 | — | 0 |
| push_incremental | candidate | 59.159 | 53.360–72.306 | 41.480 | 16.90 | 7909775 |
| fetch_incremental | candidate | 64.918 | 62.949–69.347 | 50.016 | 15.40 | 7910084 |
| pull_fast_forward | candidate | 70.204 | 67.163–71.203 | 49.412 | 14.24 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.54 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.43 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.72 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.72 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.72 | 10.738 | 7.910 | 1374 | 125 |
| fetch_incremental | candidate | 41.72 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.72 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 5797.230 | 5693.047–5821.707 | 372.927 | 172.50 | 1087718066 |
| push_initial | candidate | 8214.620 | 8119.944–8237.998 | 3962.182 | 121.73 | 1079566310 |
| clone_initial | candidate | 8399.029 | 8387.014–8421.409 | 4202.981 | 119.06 | 1102407396 |
| push_noop | candidate | 1.068 | 1.019–1.112 | 0.355 | — | 0 |
| fetch_noop | candidate | 0.098 | 0.097–0.116 | 0.100 | — | 0 |
| push_incremental | candidate | 287.668 | 283.171–296.633 | 225.521 | 3.48 | 15806003 |
| fetch_incremental | candidate | 310.776 | 307.092–321.553 | 232.941 | 3.22 | 15806513 |
| pull_fast_forward | candidate | 300.654 | 298.336–322.499 | 237.636 | 3.33 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 136.48 | 2091.433 | 1087.622 | 263389 | 20541 |
| clone_initial | candidate | 131.59 | 2178.231 | 1133.868 | 284055 | 32259 |
| push_noop | candidate | 44.34 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.34 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.25 | 46.116 | 15.928 | 9963 | 313 |
| fetch_incremental | candidate | 50.60 | 61.696 | 15.928 | 13762 | 313 |
| pull_fast_forward | candidate | 50.50 | 61.699 | 16.978 | 13778 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
