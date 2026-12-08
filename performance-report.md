# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-08 23:20 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/48165966023)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.09× | 1.3% | **PASS** |
| Writes | 1.63× | 1.5% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.85× | 1.5% | **PASS** |
| Writes | 1.25× | 2.0% | **PASS** |
| Autocommit writes | 2.08× | 2.3% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.12× | 1.3% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.07× | 1.0% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.02× | 2.0% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.15× | 1.0% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.62× | 1.2% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.67× | 1.4% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.62× | 2.4% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.62× | 1.8% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.78× | 1.9% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.91× | 1.4% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.75× | 1.2% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.97× | 1.6% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.23× | 1.3% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.37× | 2.0% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.06× | 7.6% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.35× | 1.7% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.03× | 1.4% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.02× | 2.0% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 0.95× | 1.4% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.10× | 1.4% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.35× | 2.9% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.08× | 1.8% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 1.80× | 17.3% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.11× | 1.6% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.43ms | 28.50ms | 1.2× | 1.1% | PASS |
| mem_reads | `oltp_range_select` | 10.88ms | 11.90ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_sum_range` | 9.74ms | 10.92ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 2.76ms | 2.97ms | 1.1× | 2.0% | PASS |
| mem_reads | `oltp_distinct_range` | 3.87ms | 4.06ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_index_scan` | 3.96ms | 4.97ms | 1.3× | 2.1% | PASS |
| mem_reads | `select_random_points` | 12.96ms | 11.80ms | 0.9× | 1.6% | PASS |
| mem_reads | `select_random_ranges` | 4.62ms | 4.71ms | 1.0× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 7.61ms | 9.93ms | 1.3× | 1.0% | PASS |
| mem_reads | `groupby_scan` | 32.34ms | 34.08ms | 1.1× | 0.9% | PASS |
| mem_reads | `index_join` | 5.76ms | 7.96ms | 1.4× | 1.3% | PASS |
| mem_reads | `index_join_scan` | 3.33ms | 5.93ms | 1.8× | 2.3% | PASS |
| mem_reads | `types_table_scan` | 1.08s | 835.15ms | 0.8× | 0.4% | PASS |
| mem_reads | `table_scan` | 1.22s | 940.18ms | 0.8× | 0.4% | PASS |
| mem_reads | `oltp_read_only` | 103.81ms | 114.88ms | 1.1× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 182.54ms | 269.09ms | 1.5× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 15.69ms | 26.60ms | 1.7× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 51.94ms | 93.98ms | 1.8× | 0.9% | PASS |
| mem_writes | `oltp_update_non_index` | 36.52ms | 57.85ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 45.72ms | 74.17ms | 1.6× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 23.09ms | 45.44ms | 2.0× | 1.2% | PASS |
| mem_writes | `types_delete_insert` | 25.25ms | 32.08ms | 1.3× | 1.3% | PASS |
| mem_writes | `oltp_read_write` | 65.10ms | 99.62ms | 1.5× | 1.6% | PASS |
| file_reads | `oltp_point_select` | 113.94ms | 50.18ms | 0.4× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 19.68ms | 14.26ms | 0.7× | 3.1% | PASS |
| file_reads | `oltp_sum_range` | 19.04ms | 13.38ms | 0.7× | 1.9% | PASS |
| file_reads | `oltp_order_range` | 3.76ms | 3.30ms | 0.9× | 3.2% | PASS |
| file_reads | `oltp_distinct_range` | 4.87ms | 4.38ms | 0.9× | 1.8% | PASS |
| file_reads | `oltp_index_scan` | 12.81ms | 7.54ms | 0.6× | 2.8% | PASS |
| file_reads | `select_random_points` | 21.75ms | 14.50ms | 0.7× | 3.4% | PASS |
| file_reads | `select_random_ranges` | 13.78ms | 7.05ms | 0.5× | 2.0% | PASS |
| file_reads | `covering_index_scan` | 17.14ms | 12.47ms | 0.7× | 1.0% | PASS |
| file_reads | `groupby_scan` | 33.13ms | 34.58ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 10.57ms | 9.77ms | 0.9× | 2.1% | PASS |
| file_reads | `index_join_scan` | 4.39ms | 6.25ms | 1.4× | 1.9% | PASS |
| file_reads | `types_table_scan` | 1.08s | 840.03ms | 0.8× | 0.4% | PASS |
| file_reads | `table_scan` | 1.23s | 936.63ms | 0.8× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 231.79ms | 145.71ms | 0.6× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 198.65ms | 281.29ms | 1.4× | 0.6% | PASS |
| file_writes | `oltp_insert` | 22.15ms | 29.98ms | 1.4× | 1.0% | PASS |
| file_writes | `oltp_update_index` | 79.91ms | 106.44ms | 1.3× | 1.4% | PASS |
| file_writes | `oltp_update_non_index` | 60.08ms | 64.07ms | 1.1× | 1.4% | PASS |
| file_writes | `oltp_delete_insert` | 68.54ms | 82.52ms | 1.2× | 1.2% | PASS |
| file_writes | `oltp_write_only` | 44.54ms | 55.84ms | 1.3× | 2.0% | PASS |
| file_writes | `types_delete_insert` | 41.31ms | 38.47ms | 0.9× | 2.0% | PASS |
| file_writes | `oltp_read_write` | 87.50ms | 109.25ms | 1.2× | 0.9% | PASS |
| ac_reads | `oltp_point_select` | 54.15ms | 50.22ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_range_select` | 14.30ms | 14.31ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_sum_range` | 13.04ms | 13.42ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_order_range` | 3.24ms | 3.33ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_distinct_range` | 4.27ms | 4.39ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 7.35ms | 7.58ms | 1.0× | 1.5% | PASS |
| ac_reads | `select_random_points` | 16.77ms | 14.46ms | 0.9× | 1.5% | PASS |
| ac_reads | `select_random_ranges` | 7.86ms | 7.06ms | 0.9× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 10.98ms | 12.55ms | 1.1× | 1.6% | PASS |
| ac_reads | `groupby_scan` | 32.71ms | 34.67ms | 1.1× | 0.5% | PASS |
| ac_reads | `index_join` | 7.80ms | 9.99ms | 1.3× | 2.3% | PASS |
| ac_reads | `index_join_scan` | 3.90ms | 6.26ms | 1.6× | 1.9% | PASS |
| ac_reads | `types_table_scan` | 1.09s | 843.35ms | 0.8× | 1.1% | PASS |
| ac_reads | `table_scan` | 1.25s | 944.46ms | 0.8× | 0.9% | PASS |
| ac_reads | `oltp_read_only` | 148.46ms | 146.48ms | 1.0× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 14.80ms | 26.70ms | 1.8× | 2.5% | PASS |
| ac_writes | `oltp_insert_ac` | 16.79ms | 38.22ms | 2.3× | 3.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 19.02ms | 55.02ms | 2.9× | 3.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 15.17ms | 32.69ms | 2.2× | 2.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 17.02ms | 44.46ms | 2.6× | 5.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 16.77ms | 42.85ms | 2.6× | 2.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 14.55ms | 32.91ms | 2.3× | 2.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 21.97ms | 49.86ms | 2.3× | 2.1% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.28ms | 24.75ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_range_select` | 12.48ms | 11.51ms | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_sum_range` | 12.42ms | 10.96ms | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_order_range` | 2.50ms | 2.49ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 3.17ms | 3.22ms | 1.0× | 0.6% | PASS |
| mem_reads | `oltp_index_scan` | 2.93ms | 4.67ms | 1.6× | 1.0% | PASS |
| mem_reads | `select_random_points` | 17.84ms | 16.49ms | 0.9× | 1.3% | PASS |
| mem_reads | `select_random_ranges` | 4.77ms | 4.34ms | 0.9× | 1.0% | PASS |
| mem_reads | `covering_index_scan` | 4.79ms | 6.81ms | 1.4× | 1.0% | PASS |
| mem_reads | `groupby_scan` | 23.44ms | 23.99ms | 1.0× | 0.7% | PASS |
| mem_reads | `index_join` | 9.50ms | 7.76ms | 0.8× | 2.0% | PASS |
| mem_reads | `index_join_scan` | 2.82ms | 5.59ms | 2.0× | 2.0% | PASS |
| mem_reads | `types_table_scan` | 772.88ms | 578.54ms | 0.7× | 0.7% | PASS |
| mem_reads | `table_scan` | 862.42ms | 646.34ms | 0.7× | 0.8% | PASS |
| mem_reads | `oltp_read_only` | 92.92ms | 94.10ms | 1.0× | 0.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 146.90ms | 195.91ms | 1.3× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 11.55ms | 23.59ms | 2.0× | 1.4% | PASS |
| mem_writes | `oltp_update_index` | 48.24ms | 96.96ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_update_non_index` | 34.62ms | 57.16ms | 1.7× | 1.4% | PASS |
| mem_writes | `oltp_delete_insert` | 40.38ms | 71.27ms | 1.8× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 20.73ms | 40.84ms | 2.0× | 1.8% | PASS |
| mem_writes | `types_delete_insert` | 28.53ms | 34.31ms | 1.2× | 1.6% | PASS |
| mem_writes | `oltp_read_write` | 70.28ms | 96.05ms | 1.4× | 1.5% | PASS |
| file_reads | `oltp_point_select` | 47.23ms | 29.93ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 14.35ms | 12.01ms | 0.8× | 1.4% | PASS |
| file_reads | `oltp_sum_range` | 13.79ms | 11.33ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 2.65ms | 2.48ms | 0.9× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 3.22ms | 3.13ms | 1.0× | 2.7% | PASS |
| file_reads | `oltp_index_scan` | 4.94ms | 4.60ms | 0.9× | 1.8% | PASS |
| file_reads | `select_random_points` | 19.88ms | 16.84ms | 0.8× | 2.0% | PASS |
| file_reads | `select_random_ranges` | 6.91ms | 4.92ms | 0.7× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 7.08ms | 7.68ms | 1.1× | 0.6% | PASS |
| file_reads | `groupby_scan` | 24.04ms | 24.51ms | 1.0× | 0.4% | PASS |
| file_reads | `index_join` | 11.25ms | 8.48ms | 0.8× | 1.3% | PASS |
| file_reads | `index_join_scan` | 3.18ms | 5.75ms | 1.8× | 3.4% | PASS |
| file_reads | `types_table_scan` | 778.91ms | 580.14ms | 0.7× | 1.1% | PASS |
| file_reads | `table_scan` | 1.02s | 669.10ms | 0.7× | 8.8% | PASS |
| file_reads | `oltp_read_only` | 139.13ms | 108.96ms | 0.8× | 1.3% | PASS |
| file_writes | `oltp_bulk_insert` | 161.92ms | 210.15ms | 1.3× | 0.8% | PASS |
| file_writes | `oltp_insert` | 15.22ms | 27.80ms | 1.8× | 1.8% | PASS |
| file_writes | `oltp_update_index` | 59.02ms | 95.88ms | 1.6× | 1.9% | PASS |
| file_writes | `oltp_update_non_index` | 45.44ms | 61.98ms | 1.4× | 3.3% | PASS |
| file_writes | `oltp_delete_insert` | 55.62ms | 74.21ms | 1.3× | 2.4% | PASS |
| file_writes | `oltp_write_only` | 32.98ms | 45.17ms | 1.4× | 2.6% | PASS |
| file_writes | `types_delete_insert` | 43.17ms | 40.25ms | 0.9× | 2.1% | PASS |
| file_writes | `oltp_read_write` | 81.90ms | 100.48ms | 1.2× | 1.7% | PASS |
| ac_reads | `oltp_point_select` | 32.24ms | 29.60ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_range_select` | 12.99ms | 11.96ms | 0.9× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 12.67ms | 11.39ms | 0.9× | 2.6% | PASS |
| ac_reads | `oltp_order_range` | 2.42ms | 2.39ms | 1.0× | 2.4% | PASS |
| ac_reads | `oltp_distinct_range` | 3.04ms | 3.06ms | 1.0× | 2.8% | PASS |
| ac_reads | `oltp_index_scan` | 3.41ms | 4.45ms | 1.3× | 3.4% | PASS |
| ac_reads | `select_random_points` | 18.67ms | 16.83ms | 0.9× | 2.3% | PASS |
| ac_reads | `select_random_ranges` | 5.62ms | 4.85ms | 0.9× | 2.2% | PASS |
| ac_reads | `covering_index_scan` | 5.57ms | 7.37ms | 1.3× | 1.0% | PASS |
| ac_reads | `groupby_scan` | 23.77ms | 24.38ms | 1.0× | 0.4% | PASS |
| ac_reads | `index_join` | 10.26ms | 8.04ms | 0.8× | 2.0% | PASS |
| ac_reads | `index_join_scan` | 2.99ms | 5.46ms | 1.8× | 3.8% | PASS |
| ac_reads | `types_table_scan` | 775.26ms | 576.25ms | 0.7× | 0.9% | PASS |
| ac_reads | `table_scan` | 889.98ms | 645.43ms | 0.7× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 103.86ms | 101.61ms | 1.0× | 1.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.31ms | 12.89ms | 1.4× | 1.0% | PASS |
| ac_writes | `oltp_insert_ac` | 10.47ms | 18.97ms | 1.8× | 1.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.44ms | 30.32ms | 2.9× | 2.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.87ms | 16.28ms | 1.8× | 1.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.97ms | 24.53ms | 2.5× | 1.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.01ms | 23.70ms | 2.4× | 3.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.58ms | 17.40ms | 1.8× | 1.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 14.30ms | 29.87ms | 2.1× | 2.1% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 30.65ms | 28.99ms | 0.9× | 3.5% | PASS |
| mem_reads | `oltp_range_select` | 15.36ms | 12.48ms | 0.8× | 3.1% | PASS |
| mem_reads | `oltp_sum_range` | 12.91ms | 11.67ms | 0.9× | 3.1% | PASS |
| mem_reads | `oltp_order_range` | 2.87ms | 2.78ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.73ms | 3.58ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.33ms | 5.17ms | 1.6× | 1.3% | PASS |
| mem_reads | `select_random_points` | 21.02ms | 16.92ms | 0.8× | 4.4% | PASS |
| mem_reads | `select_random_ranges` | 5.63ms | 4.99ms | 0.9× | 2.0% | PASS |
| mem_reads | `covering_index_scan` | 6.15ms | 8.49ms | 1.4× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 29.60ms | 29.48ms | 1.0× | 1.2% | PASS |
| mem_reads | `index_join` | 9.52ms | 8.52ms | 0.9× | 4.5% | PASS |
| mem_reads | `index_join_scan` | 3.19ms | 5.38ms | 1.7× | 3.6% | PASS |
| mem_reads | `types_table_scan` | 1.01s | 794.44ms | 0.8× | 2.0% | PASS |
| mem_reads | `table_scan` | 1.11s | 858.30ms | 0.8× | 1.7% | PASS |
| mem_reads | `oltp_read_only` | 123.65ms | 111.61ms | 0.9× | 3.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 189.13ms | 257.76ms | 1.4× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 14.79ms | 30.04ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_update_index` | 53.78ms | 104.24ms | 1.9× | 2.4% | PASS |
| mem_writes | `oltp_update_non_index` | 43.04ms | 64.85ms | 1.5× | 2.8% | PASS |
| mem_writes | `oltp_delete_insert` | 45.54ms | 79.23ms | 1.7× | 1.7% | PASS |
| mem_writes | `oltp_write_only` | 24.27ms | 46.70ms | 1.9× | 2.4% | PASS |
| mem_writes | `types_delete_insert` | 33.80ms | 39.07ms | 1.2× | 2.5% | PASS |
| mem_writes | `oltp_read_write` | 85.61ms | 106.64ms | 1.2× | 2.4% | PASS |
| file_reads | `oltp_point_select` | 101.08ms | 45.73ms | 0.5× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 22.09ms | 14.00ms | 0.6× | 2.6% | PASS |
| file_reads | `oltp_sum_range` | 20.47ms | 13.44ms | 0.7× | 1.9% | PASS |
| file_reads | `oltp_order_range` | 3.72ms | 3.01ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 4.56ms | 3.82ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 10.65ms | 6.89ms | 0.6× | 1.2% | PASS |
| file_reads | `select_random_points` | 26.56ms | 18.30ms | 0.7× | 1.9% | PASS |
| file_reads | `select_random_ranges` | 12.85ms | 6.67ms | 0.5× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 13.54ms | 10.13ms | 0.7× | 1.0% | PASS |
| file_reads | `groupby_scan` | 30.15ms | 29.58ms | 1.0× | 1.2% | PASS |
| file_reads | `index_join` | 13.68ms | 9.57ms | 0.7× | 2.7% | PASS |
| file_reads | `index_join_scan` | 4.05ms | 5.63ms | 1.4× | 2.2% | PASS |
| file_reads | `types_table_scan` | 1.03s | 813.15ms | 0.8× | 1.6% | PASS |
| file_reads | `table_scan` | 1.14s | 880.28ms | 0.8× | 1.0% | PASS |
| file_reads | `oltp_read_only` | 231.22ms | 139.68ms | 0.6× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 260.93ms | 318.48ms | 1.2× | 4.7% | PASS |
| file_writes | `oltp_insert` | 27.52ms | 51.68ms | 1.9× | 8.7% | PASS |
| file_writes | `oltp_update_index` | 161.56ms | 195.99ms | 1.2× | 8.0% | PASS |
| file_writes | `oltp_update_non_index` | 140.46ms | 137.26ms | 1.0× | 6.7% | PASS |
| file_writes | `oltp_delete_insert` | 169.87ms | 148.32ms | 0.9× | 9.7% | PASS |
| file_writes | `oltp_write_only` | 120.50ms | 97.79ms | 0.8× | 7.3% | PASS |
| file_writes | `types_delete_insert` | 124.09ms | 74.67ms | 0.6× | 14.8% | PASS |
| file_writes | `oltp_read_write` | 179.62ms | 158.80ms | 0.9× | 3.8% | PASS |
| ac_reads | `oltp_point_select` | 54.44ms | 45.85ms | 0.8× | 1.8% | PASS |
| ac_reads | `oltp_range_select` | 17.87ms | 14.18ms | 0.8× | 2.1% | PASS |
| ac_reads | `oltp_sum_range` | 15.94ms | 13.63ms | 0.9× | 1.9% | PASS |
| ac_reads | `oltp_order_range` | 3.25ms | 3.00ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 4.06ms | 3.82ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 6.04ms | 6.88ms | 1.1× | 1.4% | PASS |
| ac_reads | `select_random_points` | 21.65ms | 18.30ms | 0.8× | 2.1% | PASS |
| ac_reads | `select_random_ranges` | 8.14ms | 6.71ms | 0.8× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 8.83ms | 10.17ms | 1.2× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 29.84ms | 29.75ms | 1.0× | 0.9% | PASS |
| ac_reads | `index_join` | 11.39ms | 9.74ms | 0.9× | 2.6% | PASS |
| ac_reads | `index_join_scan` | 3.67ms | 5.83ms | 1.6× | 2.3% | PASS |
| ac_reads | `types_table_scan` | 1.01s | 814.97ms | 0.8× | 1.4% | PASS |
| ac_reads | `table_scan` | 1.13s | 872.01ms | 0.8× | 1.3% | PASS |
| ac_reads | `oltp_read_only` | 157.42ms | 135.95ms | 0.9× | 1.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 24.37ms | 30.77ms | 1.3× | 19.9% | PASS |
| ac_writes | `oltp_insert_ac` | 28.05ms | 48.57ms | 1.7× | 29.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.82ms | 66.83ms | 2.3× | 16.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.29ms | 39.03ms | 1.8× | 17.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 27.43ms | 49.54ms | 1.8× | 18.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.17ms | 48.76ms | 1.9× | 7.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.64ms | 38.02ms | 1.9× | 12.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.49ms | 54.53ms | 1.7× | 15.7% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.23ms | 22.77ms | 1.1× | 1.9% | PASS |
| mem_reads | `oltp_range_select` | 12.23ms | 14.74ms | 1.2× | 3.8% | PASS |
| mem_reads | `oltp_sum_range` | 11.43ms | 13.38ms | 1.2× | 3.4% | PASS |
| mem_reads | `oltp_order_range` | 2.35ms | 2.65ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 3.02ms | 3.39ms | 1.1× | 0.6% | PASS |
| mem_reads | `oltp_index_scan` | 2.92ms | 3.73ms | 1.3× | 2.4% | PASS |
| mem_reads | `select_random_points` | 19.03ms | 19.30ms | 1.0× | 1.0% | PASS |
| mem_reads | `select_random_ranges` | 4.60ms | 5.36ms | 1.2× | 3.6% | PASS |
| mem_reads | `covering_index_scan` | 4.76ms | 6.66ms | 1.4× | 0.3% | PASS |
| mem_reads | `groupby_scan` | 24.85ms | 26.93ms | 1.1× | 0.5% | PASS |
| mem_reads | `index_join` | 5.30ms | 7.37ms | 1.4× | 1.4% | PASS |
| mem_reads | `index_join_scan` | 2.45ms | 3.83ms | 1.6× | 1.6% | PASS |
| mem_reads | `types_table_scan` | 770.78ms | 556.26ms | 0.7× | 0.4% | PASS |
| mem_reads | `table_scan` | 864.40ms | 633.00ms | 0.7× | 0.8% | PASS |
| mem_reads | `oltp_read_only` | 95.28ms | 109.88ms | 1.2× | 0.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 149.95ms | 185.81ms | 1.2× | 0.3% | PASS |
| mem_writes | `oltp_insert` | 12.18ms | 20.05ms | 1.6× | 0.5% | PASS |
| mem_writes | `oltp_update_index` | 41.98ms | 75.05ms | 1.8× | 1.5% | PASS |
| mem_writes | `oltp_update_non_index` | 30.09ms | 48.00ms | 1.6× | 2.2% | PASS |
| mem_writes | `oltp_delete_insert` | 31.03ms | 54.78ms | 1.8× | 2.1% | PASS |
| mem_writes | `oltp_write_only` | 16.31ms | 31.60ms | 1.9× | 2.8% | PASS |
| mem_writes | `types_delete_insert` | 19.45ms | 29.29ms | 1.5× | 3.1% | PASS |
| mem_writes | `oltp_read_write` | 61.58ms | 89.08ms | 1.4× | 1.2% | PASS |
| file_reads | `oltp_point_select` | 42.23ms | 27.85ms | 0.7× | 1.4% | PASS |
| file_reads | `oltp_range_select` | 15.02ms | 15.39ms | 1.0× | 2.8% | PASS |
| file_reads | `oltp_sum_range` | 14.80ms | 14.11ms | 1.0× | 2.3% | PASS |
| file_reads | `oltp_order_range` | 2.74ms | 2.77ms | 1.0× | 2.8% | PASS |
| file_reads | `oltp_distinct_range` | 3.44ms | 3.53ms | 1.0× | 2.1% | PASS |
| file_reads | `oltp_index_scan` | 5.27ms | 4.44ms | 0.8× | 1.8% | PASS |
| file_reads | `select_random_points` | 22.61ms | 21.36ms | 0.9× | 1.6% | PASS |
| file_reads | `select_random_ranges` | 7.13ms | 6.05ms | 0.8× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 7.02ms | 7.21ms | 1.0× | 0.3% | PASS |
| file_reads | `groupby_scan` | 25.23ms | 27.01ms | 1.1× | 0.3% | PASS |
| file_reads | `index_join` | 6.87ms | 7.99ms | 1.2× | 1.8% | PASS |
| file_reads | `index_join_scan` | 3.15ms | 4.96ms | 1.6× | 2.4% | PASS |
| file_reads | `types_table_scan` | 772.42ms | 557.28ms | 0.7× | 0.4% | PASS |
| file_reads | `table_scan` | 866.90ms | 633.17ms | 0.7× | 1.2% | PASS |
| file_reads | `oltp_read_only` | 128.50ms | 117.56ms | 0.9× | 0.5% | PASS |
| file_writes | `oltp_bulk_insert` | 160.48ms | 196.83ms | 1.2× | 0.9% | PASS |
| file_writes | `oltp_insert` | 15.87ms | 23.78ms | 1.5× | 1.9% | PASS |
| file_writes | `oltp_update_index` | 58.36ms | 85.83ms | 1.5× | 1.6% | PASS |
| file_writes | `oltp_update_non_index` | 44.19ms | 54.80ms | 1.2× | 2.3% | PASS |
| file_writes | `oltp_delete_insert` | 44.96ms | 62.76ms | 1.4× | 1.5% | PASS |
| file_writes | `oltp_write_only` | 28.79ms | 40.72ms | 1.4× | 2.2% | PASS |
| file_writes | `types_delete_insert` | 28.83ms | 35.09ms | 1.2× | 2.1% | PASS |
| file_writes | `oltp_read_write` | 75.77ms | 98.58ms | 1.3× | 1.1% | PASS |
| ac_reads | `oltp_point_select` | 28.18ms | 28.93ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 14.07ms | 15.55ms | 1.1× | 2.3% | PASS |
| ac_reads | `oltp_sum_range` | 13.47ms | 14.20ms | 1.1× | 2.5% | PASS |
| ac_reads | `oltp_order_range` | 2.71ms | 2.81ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_distinct_range` | 3.42ms | 3.55ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_index_scan` | 4.08ms | 4.88ms | 1.2× | 2.0% | PASS |
| ac_reads | `select_random_points` | 21.55ms | 22.00ms | 1.0× | 0.8% | PASS |
| ac_reads | `select_random_ranges` | 5.88ms | 6.49ms | 1.1× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 5.57ms | 7.33ms | 1.3× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 25.11ms | 27.00ms | 1.1× | 0.4% | PASS |
| ac_reads | `index_join` | 6.23ms | 8.08ms | 1.3× | 2.0% | PASS |
| ac_reads | `index_join_scan` | 2.88ms | 4.77ms | 1.7× | 3.9% | PASS |
| ac_reads | `types_table_scan` | 773.62ms | 557.79ms | 0.7× | 0.4% | PASS |
| ac_reads | `table_scan` | 867.92ms | 632.17ms | 0.7× | 1.4% | PASS |
| ac_reads | `oltp_read_only` | 108.32ms | 117.62ms | 1.1× | 0.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.71ms | 12.62ms | 1.4× | 0.9% | PASS |
| ac_writes | `oltp_insert_ac` | 9.89ms | 20.89ms | 2.1× | 1.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.50ms | 29.26ms | 2.8× | 2.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.99ms | 16.73ms | 1.9× | 2.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.71ms | 23.11ms | 2.4× | 1.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.88ms | 22.63ms | 2.3× | 1.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.62ms | 17.28ms | 2.0× | 1.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.19ms | 27.38ms | 2.1× | 1.5% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 48s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 23.09ms | 38.00ms | 60.8% | 1.2% | PASS |
| `status_dirty_many_tables` | 25.47ms | 42.00ms | 60.6% | 1.0% | PASS |
| `diff_regular_working_one_table` | 22.04ms | 33.00ms | 66.8% | 0.8% | PASS |
| `diff_regular_working_many_tables` | 28.67ms | 50.00ms | 57.3% | 1.0% | PASS |
| `diff_stat_working_many_tables` | 27.89ms | 48.00ms | 58.1% | 0.9% | PASS |
| `diff_schema_working_many_tables` | 28.03ms | 48.00ms | 58.4% | 1.0% | PASS |
| `branch_list_many_branches` | 15.27ms | 25.00ms | 61.1% | 1.8% | PASS |
| `branch_create_delete` | 16.71ms | 27.00ms | 61.9% | 1.3% | PASS |
| `at_literal_deep_history` | 16.44ms | 28.00ms | 58.7% | 1.2% | PASS |
| `diff_literal_deep_history` | 16.39ms | 28.00ms | 58.5% | 1.1% | PASS |
| `history_literal_deep_history` | 17.14ms | 30.00ms | 57.1% | 1.1% | PASS |
| `checkout_branch_clean` | 22.30ms | 43.00ms | 51.9% | 1.1% | PASS |
| `merge_data_no_conflicts` | 18.45ms | 33.00ms | 55.9% | 1.0% | PASS |
| `merge_data_secondary_index` | 616.92ms | 944.00ms | 65.4% | 1.4% | PASS |
| `merge_schema_no_conflicts` | 14.69ms | 24.00ms | 61.2% | 1.6% | PASS |
| `merge_data_conflicts` | 20.40ms | 33.00ms | 61.8% | 0.8% | PASS |
| `merge_data_conflicts_with_resolve` | 21.32ms | 34.00ms | 62.7% | 1.9% | PASS |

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
| copy_fsync | candidate | 48.567 | 47.027–64.744 | 44.395 | 2059.01 | 107968301 |
| push_initial | candidate | 304.677 | 301.089–308.846 | 302.400 | 328.22 | 107956807 |
| clone_initial | candidate | 338.146 | 332.416–345.799 | 324.208 | 295.73 | 108475105 |
| push_noop | candidate | 0.364 | 0.335–0.436 | 0.196 | — | 0 |
| fetch_noop | candidate | 0.079 | 0.077–0.083 | 0.079 | — | 0 |
| push_incremental | candidate | 43.196 | 41.785–44.248 | 41.195 | 23.15 | 7909775 |
| fetch_incremental | candidate | 48.441 | 48.293–49.156 | 47.553 | 20.64 | 7910084 |
| pull_fast_forward | candidate | 49.413 | 48.740–50.063 | 47.617 | 20.24 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.56 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.39 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.80 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.80 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.80 | 10.743 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.80 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.80 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 2668.687 | 2651.572–2682.635 | 385.588 | 374.72 | 1087718066 |
| push_initial | candidate | 7202.527 | 7159.673–7250.466 | 5018.185 | 138.84 | 1079566310 |
| clone_initial | candidate | 5634.635 | 5575.097–5740.431 | 5305.154 | 177.47 | 1102407396 |
| push_noop | candidate | 0.741 | 0.622–0.808 | 0.365 | — | 0 |
| fetch_noop | candidate | 0.148 | 0.148–0.192 | 0.151 | — | 0 |
| push_incremental | candidate | 254.863 | 250.295–259.548 | 248.192 | 3.92 | 15806003 |
| fetch_incremental | candidate | 261.049 | 259.159–267.016 | 254.343 | 3.83 | 15806513 |
| pull_fast_forward | candidate | 264.783 | 261.625–274.129 | 256.836 | 3.78 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 136.00 | 2091.433 | 1087.622 | 263389 | 20541 |
| clone_initial | candidate | 132.10 | 2178.231 | 1133.868 | 284055 | 32259 |
| push_noop | candidate | 44.57 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.57 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.26 | 46.407 | 15.928 | 10034 | 313 |
| fetch_incremental | candidate | 50.39 | 61.987 | 15.928 | 13833 | 313 |
| pull_fast_forward | candidate | 50.43 | 61.990 | 16.978 | 13849 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
