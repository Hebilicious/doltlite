# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-11-29 19:36 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261122.23.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/46293290884)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.10× | 1.2% | **PASS** |
| Writes | 1.63× | 1.2% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.89× | 1.2% | **PASS** |
| Writes | 1.27× | 2.3% | **PASS** |
| Autocommit writes | 2.18× | 1.9% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.12× | 1.7% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.06× | 1.2% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.09× | 1.2% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.14× | 1.0% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.56× | 2.1% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.66× | 0.9% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.69× | 1.4% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.61× | 0.9% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.77× | 1.1% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.91× | 1.0% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.92× | 1.6% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.97× | 1.1% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 0.94× | 7.0% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.36× | 2.3% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.43× | 2.3% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.37× | 1.6% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.00× | 1.1% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.01× | 1.7% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.03× | 1.7% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.09× | 0.9% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.45× | 9.0% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.12× | 1.7% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 2.09× | 1.8% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.08× | 1.7% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 18.73ms | 22.25ms | 1.2× | 1.2% | PASS |
| mem_reads | `oltp_range_select` | 8.90ms | 9.31ms | 1.0× | 2.2% | PASS |
| mem_reads | `oltp_sum_range` | 7.70ms | 8.62ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 2.20ms | 2.36ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_distinct_range` | 3.07ms | 3.23ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.14ms | 4.15ms | 1.3× | 1.7% | PASS |
| mem_reads | `select_random_points` | 10.68ms | 9.73ms | 0.9× | 1.9% | PASS |
| mem_reads | `select_random_ranges` | 3.72ms | 3.77ms | 1.0× | 1.7% | PASS |
| mem_reads | `covering_index_scan` | 5.90ms | 7.81ms | 1.3× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 25.30ms | 26.90ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 4.57ms | 6.59ms | 1.4× | 2.9% | PASS |
| mem_reads | `index_join_scan` | 2.71ms | 4.66ms | 1.7× | 2.7% | PASS |
| mem_reads | `types_table_scan` | 863.31ms | 656.62ms | 0.8× | 1.0% | PASS |
| mem_reads | `table_scan` | 1.02s | 746.41ms | 0.7× | 1.8% | PASS |
| mem_reads | `oltp_read_only` | 85.85ms | 91.59ms | 1.1× | 2.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 140.66ms | 210.01ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 12.32ms | 20.62ms | 1.7× | 1.3% | PASS |
| mem_writes | `oltp_update_index` | 41.88ms | 74.59ms | 1.8× | 1.8% | PASS |
| mem_writes | `oltp_update_non_index` | 30.65ms | 44.87ms | 1.5× | 2.4% | PASS |
| mem_writes | `oltp_delete_insert` | 37.87ms | 58.67ms | 1.5× | 2.4% | PASS |
| mem_writes | `oltp_write_only` | 18.80ms | 35.40ms | 1.9× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 20.43ms | 24.65ms | 1.2× | 2.3% | PASS |
| mem_writes | `oltp_read_write` | 54.92ms | 78.31ms | 1.4× | 3.0% | PASS |
| file_reads | `oltp_point_select` | 89.66ms | 39.24ms | 0.4× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 16.44ms | 11.26ms | 0.7× | 1.5% | PASS |
| file_reads | `oltp_sum_range` | 15.44ms | 10.58ms | 0.7× | 1.4% | PASS |
| file_reads | `oltp_order_range` | 3.03ms | 2.61ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 3.88ms | 3.45ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 10.45ms | 6.11ms | 0.6× | 1.1% | PASS |
| file_reads | `select_random_points` | 17.49ms | 11.28ms | 0.6× | 2.2% | PASS |
| file_reads | `select_random_ranges` | 10.87ms | 5.51ms | 0.5× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 13.20ms | 9.70ms | 0.7× | 1.1% | PASS |
| file_reads | `groupby_scan` | 26.07ms | 27.14ms | 1.0× | 0.8% | PASS |
| file_reads | `index_join` | 8.48ms | 7.71ms | 0.9× | 1.3% | PASS |
| file_reads | `index_join_scan` | 3.49ms | 4.70ms | 1.3× | 1.9% | PASS |
| file_reads | `types_table_scan` | 846.64ms | 653.24ms | 0.8× | 0.9% | PASS |
| file_reads | `table_scan` | 971.46ms | 733.10ms | 0.8× | 1.5% | PASS |
| file_reads | `oltp_read_only` | 184.64ms | 114.16ms | 0.6× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 190.18ms | 261.43ms | 1.4× | 3.6% | PASS |
| file_writes | `oltp_insert` | 27.80ms | 31.41ms | 1.1× | 4.1% | PASS |
| file_writes | `oltp_update_index` | 139.39ms | 129.65ms | 0.9× | 3.1% | PASS |
| file_writes | `oltp_update_non_index` | 118.76ms | 84.51ms | 0.7× | 11.6% | PASS |
| file_writes | `oltp_delete_insert` | 121.43ms | 102.94ms | 0.8× | 12.9% | PASS |
| file_writes | `oltp_write_only` | 89.76ms | 75.31ms | 0.8× | 5.9% | PASS |
| file_writes | `types_delete_insert` | 76.38ms | 60.67ms | 0.8× | 8.2% | PASS |
| file_writes | `oltp_read_write` | 130.75ms | 121.40ms | 0.9× | 9.8% | PASS |
| ac_reads | `oltp_point_select` | 42.71ms | 39.22ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 11.85ms | 11.32ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_sum_range` | 10.78ms | 10.59ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 2.63ms | 2.61ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_distinct_range` | 3.42ms | 3.45ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_index_scan` | 5.91ms | 6.10ms | 1.0× | 1.0% | PASS |
| ac_reads | `select_random_points` | 13.78ms | 11.51ms | 0.8× | 1.7% | PASS |
| ac_reads | `select_random_ranges` | 6.29ms | 5.53ms | 0.9× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 8.75ms | 9.79ms | 1.1× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 25.68ms | 27.17ms | 1.1× | 0.8% | PASS |
| ac_reads | `index_join` | 6.37ms | 8.01ms | 1.3× | 1.4% | PASS |
| ac_reads | `index_join_scan` | 3.18ms | 4.95ms | 1.6× | 2.9% | PASS |
| ac_reads | `types_table_scan` | 913.48ms | 675.21ms | 0.7× | 1.3% | PASS |
| ac_reads | `table_scan` | 1.07s | 759.35ms | 0.7× | 0.7% | PASS |
| ac_reads | `oltp_read_only` | 118.87ms | 114.59ms | 1.0× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 16.27ms | 27.77ms | 1.7× | 5.5% | PASS |
| ac_writes | `oltp_insert_ac` | 18.54ms | 42.76ms | 2.3× | 5.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 19.84ms | 64.38ms | 3.2× | 7.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.66ms | 41.07ms | 2.3× | 13.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 18.45ms | 50.73ms | 2.8× | 11.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 18.69ms | 49.30ms | 2.6× | 9.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 16.85ms | 39.07ms | 2.3× | 8.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 23.16ms | 57.48ms | 2.5× | 11.5% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.83ms | 24.32ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_range_select` | 12.03ms | 11.34ms | 0.9× | 1.8% | PASS |
| mem_reads | `oltp_sum_range` | 12.15ms | 10.79ms | 0.9× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 2.54ms | 2.51ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.22ms | 3.27ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 2.92ms | 4.67ms | 1.6× | 1.4% | PASS |
| mem_reads | `select_random_points` | 17.57ms | 16.44ms | 0.9× | 2.1% | PASS |
| mem_reads | `select_random_ranges` | 4.82ms | 4.40ms | 0.9× | 1.2% | PASS |
| mem_reads | `covering_index_scan` | 4.81ms | 6.75ms | 1.4× | 0.6% | PASS |
| mem_reads | `groupby_scan` | 23.27ms | 23.99ms | 1.0× | 0.8% | PASS |
| mem_reads | `index_join` | 8.66ms | 6.87ms | 0.8× | 3.9% | PASS |
| mem_reads | `index_join_scan` | 2.82ms | 5.56ms | 2.0× | 2.4% | PASS |
| mem_reads | `types_table_scan` | 778.09ms | 580.22ms | 0.7× | 0.7% | PASS |
| mem_reads | `table_scan` | 891.03ms | 647.85ms | 0.7× | 3.6% | PASS |
| mem_reads | `oltp_read_only` | 94.37ms | 95.33ms | 1.0× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 148.16ms | 198.95ms | 1.3× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 11.71ms | 24.04ms | 2.1× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 47.92ms | 96.21ms | 2.0× | 0.7% | PASS |
| mem_writes | `oltp_update_non_index` | 34.55ms | 56.57ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_delete_insert` | 39.32ms | 68.54ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 19.66ms | 37.93ms | 1.9× | 1.1% | PASS |
| mem_writes | `types_delete_insert` | 27.21ms | 32.56ms | 1.2× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 66.93ms | 92.79ms | 1.4× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 46.47ms | 29.68ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 14.41ms | 12.04ms | 0.8× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 14.02ms | 11.48ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 2.70ms | 2.53ms | 0.9× | 1.7% | PASS |
| file_reads | `oltp_distinct_range` | 3.40ms | 3.25ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 5.12ms | 5.05ms | 1.0× | 1.0% | PASS |
| file_reads | `select_random_points` | 20.39ms | 17.29ms | 0.8× | 1.3% | PASS |
| file_reads | `select_random_ranges` | 7.03ms | 4.99ms | 0.7× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 7.13ms | 7.65ms | 1.1× | 1.0% | PASS |
| file_reads | `groupby_scan` | 24.01ms | 24.59ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 10.48ms | 7.59ms | 0.7× | 1.7% | PASS |
| file_reads | `index_join_scan` | 3.06ms | 5.43ms | 1.8× | 3.1% | PASS |
| file_reads | `types_table_scan` | 776.98ms | 583.46ms | 0.8× | 0.7% | PASS |
| file_reads | `table_scan` | 899.22ms | 653.12ms | 0.7× | 0.9% | PASS |
| file_reads | `oltp_read_only` | 126.28ms | 102.57ms | 0.8× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 164.37ms | 213.14ms | 1.3× | 1.2% | PASS |
| file_writes | `oltp_insert` | 15.39ms | 28.35ms | 1.8× | 1.9% | PASS |
| file_writes | `oltp_update_index` | 66.86ms | 107.15ms | 1.6× | 2.2% | PASS |
| file_writes | `oltp_update_non_index` | 49.60ms | 65.17ms | 1.3× | 2.5% | PASS |
| file_writes | `oltp_delete_insert` | 56.71ms | 74.87ms | 1.3× | 2.3% | PASS |
| file_writes | `oltp_write_only` | 34.86ms | 47.69ms | 1.4× | 3.1% | PASS |
| file_writes | `types_delete_insert` | 44.88ms | 39.86ms | 0.9× | 4.1% | PASS |
| file_writes | `oltp_read_write` | 80.38ms | 98.48ms | 1.2× | 2.0% | PASS |
| ac_reads | `oltp_point_select` | 32.54ms | 29.81ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 13.39ms | 12.11ms | 0.9× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 12.78ms | 11.34ms | 0.9× | 2.5% | PASS |
| ac_reads | `oltp_order_range` | 2.60ms | 2.52ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_distinct_range` | 3.29ms | 3.26ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 3.62ms | 4.84ms | 1.3× | 1.7% | PASS |
| ac_reads | `select_random_points` | 18.58ms | 16.93ms | 0.9× | 2.3% | PASS |
| ac_reads | `select_random_ranges` | 5.51ms | 4.84ms | 0.9× | 2.2% | PASS |
| ac_reads | `covering_index_scan` | 5.59ms | 7.35ms | 1.3× | 0.5% | PASS |
| ac_reads | `groupby_scan` | 23.52ms | 24.22ms | 1.0× | 0.5% | PASS |
| ac_reads | `index_join` | 9.39ms | 7.22ms | 0.8× | 2.7% | PASS |
| ac_reads | `index_join_scan` | 2.65ms | 4.94ms | 1.9× | 4.6% | PASS |
| ac_reads | `types_table_scan` | 778.53ms | 581.94ms | 0.7× | 0.8% | PASS |
| ac_reads | `table_scan` | 899.00ms | 651.98ms | 0.7× | 1.7% | PASS |
| ac_reads | `oltp_read_only` | 104.83ms | 102.35ms | 1.0× | 0.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.21ms | 12.90ms | 1.4× | 1.2% | PASS |
| ac_writes | `oltp_insert_ac` | 10.23ms | 18.75ms | 1.8× | 1.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.64ms | 31.55ms | 3.0× | 2.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.88ms | 16.78ms | 1.9× | 1.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.14ms | 25.57ms | 2.5× | 1.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.96ms | 23.62ms | 2.4× | 1.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.44ms | 17.38ms | 1.8× | 1.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 14.00ms | 29.52ms | 2.1× | 6.0% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.74ms | 24.20ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_range_select` | 11.57ms | 11.21ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_sum_range` | 11.46ms | 10.68ms | 0.9× | 1.2% | PASS |
| mem_reads | `oltp_order_range` | 2.40ms | 2.45ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.08ms | 3.20ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 2.91ms | 4.67ms | 1.6× | 1.5% | PASS |
| mem_reads | `select_random_points` | 17.77ms | 16.68ms | 0.9× | 0.8% | PASS |
| mem_reads | `select_random_ranges` | 4.72ms | 4.48ms | 0.9× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 4.83ms | 7.14ms | 1.5× | 0.6% | PASS |
| mem_reads | `groupby_scan` | 23.52ms | 24.40ms | 1.0× | 0.4% | PASS |
| mem_reads | `index_join` | 9.90ms | 8.47ms | 0.9× | 1.5% | PASS |
| mem_reads | `index_join_scan` | 2.74ms | 5.52ms | 2.0× | 2.0% | PASS |
| mem_reads | `types_table_scan` | 775.35ms | 587.58ms | 0.8× | 1.1% | PASS |
| mem_reads | `table_scan` | 875.57ms | 649.89ms | 0.7× | 1.3% | PASS |
| mem_reads | `oltp_read_only` | 96.16ms | 97.88ms | 1.0× | 1.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 146.89ms | 198.23ms | 1.3× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 11.82ms | 24.87ms | 2.1× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 48.66ms | 99.22ms | 2.0× | 1.3% | PASS |
| mem_writes | `oltp_update_non_index` | 34.48ms | 55.91ms | 1.6× | 1.2% | PASS |
| mem_writes | `oltp_delete_insert` | 38.56ms | 69.64ms | 1.8× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 20.55ms | 40.01ms | 1.9× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 26.98ms | 33.97ms | 1.3× | 1.7% | PASS |
| mem_writes | `oltp_read_write` | 68.09ms | 95.03ms | 1.4× | 1.8% | PASS |
| file_reads | `oltp_point_select` | 48.02ms | 29.82ms | 0.6× | 1.6% | PASS |
| file_reads | `oltp_range_select` | 13.82ms | 11.83ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 13.77ms | 11.35ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_order_range` | 2.68ms | 2.54ms | 1.0× | 1.9% | PASS |
| file_reads | `oltp_distinct_range` | 3.34ms | 3.28ms | 1.0× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 5.24ms | 5.34ms | 1.0× | 1.7% | PASS |
| file_reads | `select_random_points` | 20.99ms | 17.40ms | 0.8× | 1.5% | PASS |
| file_reads | `select_random_ranges` | 7.14ms | 5.08ms | 0.7× | 1.6% | PASS |
| file_reads | `covering_index_scan` | 7.17ms | 7.79ms | 1.1× | 0.7% | PASS |
| file_reads | `groupby_scan` | 23.77ms | 24.65ms | 1.0× | 0.4% | PASS |
| file_reads | `index_join` | 11.14ms | 8.75ms | 0.8× | 2.0% | PASS |
| file_reads | `index_join_scan` | 3.07ms | 5.59ms | 1.8× | 3.0% | PASS |
| file_reads | `types_table_scan` | 785.45ms | 592.89ms | 0.8× | 1.4% | PASS |
| file_reads | `table_scan` | 952.74ms | 663.93ms | 0.7× | 7.2% | PASS |
| file_reads | `oltp_read_only` | 134.18ms | 107.02ms | 0.8× | 2.2% | PASS |
| file_writes | `oltp_bulk_insert` | 159.24ms | 209.75ms | 1.3× | 1.0% | PASS |
| file_writes | `oltp_insert` | 15.39ms | 28.71ms | 1.9× | 0.9% | PASS |
| file_writes | `oltp_update_index` | 63.62ms | 109.67ms | 1.7× | 2.3% | PASS |
| file_writes | `oltp_update_non_index` | 48.80ms | 65.41ms | 1.3× | 2.8% | PASS |
| file_writes | `oltp_delete_insert` | 55.44ms | 80.78ms | 1.5× | 2.1% | PASS |
| file_writes | `oltp_write_only` | 33.56ms | 48.21ms | 1.4× | 2.4% | PASS |
| file_writes | `types_delete_insert` | 39.68ms | 40.35ms | 1.0× | 2.8% | PASS |
| file_writes | `oltp_read_write` | 81.65ms | 101.80ms | 1.2× | 2.6% | PASS |
| ac_reads | `oltp_point_select` | 32.60ms | 29.92ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_range_select` | 12.56ms | 11.88ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_sum_range` | 12.56ms | 11.34ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 2.57ms | 2.57ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_distinct_range` | 3.26ms | 3.28ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 3.92ms | 5.35ms | 1.4× | 1.9% | PASS |
| ac_reads | `select_random_points` | 19.95ms | 17.57ms | 0.9× | 2.1% | PASS |
| ac_reads | `select_random_ranges` | 5.71ms | 5.11ms | 0.9× | 1.8% | PASS |
| ac_reads | `covering_index_scan` | 5.73ms | 7.78ms | 1.4× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 23.50ms | 24.46ms | 1.0× | 0.5% | PASS |
| ac_reads | `index_join` | 10.47ms | 8.57ms | 0.8× | 2.4% | PASS |
| ac_reads | `index_join_scan` | 3.00ms | 5.62ms | 1.9× | 2.7% | PASS |
| ac_reads | `types_table_scan` | 782.48ms | 588.45ms | 0.8× | 0.8% | PASS |
| ac_reads | `table_scan` | 884.13ms | 651.29ms | 0.7× | 2.1% | PASS |
| ac_reads | `oltp_read_only` | 106.47ms | 104.55ms | 1.0× | 1.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.28ms | 12.86ms | 1.4× | 1.1% | PASS |
| ac_writes | `oltp_insert_ac` | 10.44ms | 22.64ms | 2.2× | 1.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.70ms | 30.82ms | 2.9× | 2.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.97ms | 16.78ms | 1.9× | 1.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.25ms | 23.89ms | 2.3× | 1.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.07ms | 23.12ms | 2.3× | 2.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.75ms | 17.62ms | 1.8× | 3.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.58ms | 27.90ms | 2.1× | 2.0% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 22.21ms | 24.85ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_range_select` | 14.59ms | 15.41ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_sum_range` | 13.97ms | 14.12ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_order_range` | 2.70ms | 2.83ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 3.40ms | 3.56ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.27ms | 4.50ms | 1.4× | 1.4% | PASS |
| mem_reads | `select_random_points` | 21.50ms | 22.00ms | 1.0× | 1.0% | PASS |
| mem_reads | `select_random_ranges` | 5.18ms | 6.01ms | 1.2× | 0.8% | PASS |
| mem_reads | `covering_index_scan` | 4.78ms | 6.97ms | 1.5× | 0.8% | PASS |
| mem_reads | `groupby_scan` | 25.20ms | 27.15ms | 1.1× | 0.5% | PASS |
| mem_reads | `index_join` | 5.75ms | 8.44ms | 1.5× | 1.0% | PASS |
| mem_reads | `index_join_scan` | 2.89ms | 4.87ms | 1.7× | 3.5% | PASS |
| mem_reads | `types_table_scan` | 780.25ms | 558.53ms | 0.7× | 0.6% | PASS |
| mem_reads | `table_scan` | 894.63ms | 635.96ms | 0.7× | 3.2% | PASS |
| mem_reads | `oltp_read_only` | 104.56ms | 112.72ms | 1.1× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 151.56ms | 192.54ms | 1.3× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 12.38ms | 20.93ms | 1.7× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 45.86ms | 82.02ms | 1.8× | 1.7% | PASS |
| mem_writes | `oltp_update_non_index` | 32.85ms | 51.16ms | 1.6× | 1.0% | PASS |
| mem_writes | `oltp_delete_insert` | 33.48ms | 58.73ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_write_only` | 18.41ms | 34.38ms | 1.9× | 0.8% | PASS |
| mem_writes | `types_delete_insert` | 21.10ms | 30.73ms | 1.5× | 1.2% | PASS |
| mem_writes | `oltp_read_write` | 64.63ms | 93.39ms | 1.4× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 43.54ms | 29.57ms | 0.7× | 0.6% | PASS |
| file_reads | `oltp_range_select` | 16.67ms | 16.00ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 16.23ms | 14.75ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 2.93ms | 2.92ms | 1.0× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 3.58ms | 3.62ms | 1.0× | 2.4% | PASS |
| file_reads | `oltp_index_scan` | 5.51ms | 5.08ms | 0.9× | 1.1% | PASS |
| file_reads | `select_random_points` | 23.16ms | 22.18ms | 1.0× | 0.6% | PASS |
| file_reads | `select_random_ranges` | 7.41ms | 6.56ms | 0.9× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 7.05ms | 7.46ms | 1.1× | 1.0% | PASS |
| file_reads | `groupby_scan` | 25.36ms | 27.12ms | 1.1× | 0.4% | PASS |
| file_reads | `index_join` | 7.04ms | 8.52ms | 1.2× | 0.8% | PASS |
| file_reads | `index_join_scan` | 3.17ms | 5.06ms | 1.6× | 1.7% | PASS |
| file_reads | `types_table_scan` | 775.17ms | 555.85ms | 0.7× | 0.4% | PASS |
| file_reads | `table_scan` | 870.08ms | 631.03ms | 0.7× | 1.8% | PASS |
| file_reads | `oltp_read_only` | 135.85ms | 120.10ms | 0.9× | 1.4% | PASS |
| file_writes | `oltp_bulk_insert` | 161.81ms | 200.78ms | 1.2× | 0.6% | PASS |
| file_writes | `oltp_insert` | 15.76ms | 24.40ms | 1.5× | 1.6% | PASS |
| file_writes | `oltp_update_index` | 59.48ms | 89.10ms | 1.5× | 1.0% | PASS |
| file_writes | `oltp_update_non_index` | 46.46ms | 57.49ms | 1.2× | 1.7% | PASS |
| file_writes | `oltp_delete_insert` | 46.85ms | 66.90ms | 1.4× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 29.84ms | 42.40ms | 1.4× | 2.3% | PASS |
| file_writes | `types_delete_insert` | 28.88ms | 36.35ms | 1.3× | 1.8% | PASS |
| file_writes | `oltp_read_write` | 76.40ms | 100.41ms | 1.3× | 0.8% | PASS |
| ac_reads | `oltp_point_select` | 28.55ms | 29.41ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 14.66ms | 15.73ms | 1.1× | 1.0% | PASS |
| ac_reads | `oltp_sum_range` | 14.12ms | 14.43ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_order_range` | 2.82ms | 2.88ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_distinct_range` | 3.50ms | 3.61ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 4.12ms | 5.03ms | 1.2× | 1.6% | PASS |
| ac_reads | `select_random_points` | 21.90ms | 22.40ms | 1.0× | 0.7% | PASS |
| ac_reads | `select_random_ranges` | 5.97ms | 6.57ms | 1.1× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 5.64ms | 7.55ms | 1.3× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 25.40ms | 27.33ms | 1.1× | 0.5% | PASS |
| ac_reads | `index_join` | 6.42ms | 8.74ms | 1.4× | 1.9% | PASS |
| ac_reads | `index_join_scan` | 3.15ms | 5.11ms | 1.6× | 2.1% | PASS |
| ac_reads | `types_table_scan` | 782.28ms | 558.41ms | 0.7× | 0.4% | PASS |
| ac_reads | `table_scan` | 898.69ms | 635.09ms | 0.7× | 2.9% | PASS |
| ac_reads | `oltp_read_only` | 117.04ms | 120.63ms | 1.0× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.81ms | 13.01ms | 1.5× | 1.0% | PASS |
| ac_writes | `oltp_insert_ac` | 9.95ms | 21.09ms | 2.1× | 2.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.79ms | 28.77ms | 2.7× | 1.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.96ms | 16.40ms | 1.8× | 1.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.61ms | 22.39ms | 2.3× | 1.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.75ms | 21.72ms | 2.2× | 1.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.53ms | 16.53ms | 1.9× | 1.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.11ms | 27.01ms | 2.1× | 1.8% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 53s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 23.08ms | 38.00ms | 60.7% | 1.5% | PASS |
| `status_dirty_many_tables` | 25.37ms | 42.00ms | 60.4% | 0.8% | PASS |
| `diff_regular_working_one_table` | 21.84ms | 33.00ms | 66.2% | 1.1% | PASS |
| `diff_regular_working_many_tables` | 28.94ms | 50.00ms | 57.9% | 0.8% | PASS |
| `diff_stat_working_many_tables` | 29.02ms | 48.00ms | 60.5% | 1.1% | PASS |
| `diff_schema_working_many_tables` | 29.02ms | 48.00ms | 60.5% | 1.4% | PASS |
| `branch_list_many_branches` | 16.12ms | 25.00ms | 64.5% | 1.6% | PASS |
| `branch_create_delete` | 17.14ms | 27.00ms | 63.5% | 1.3% | PASS |
| `at_literal_deep_history` | 16.96ms | 28.00ms | 60.6% | 1.3% | PASS |
| `diff_literal_deep_history` | 17.11ms | 28.00ms | 61.1% | 1.3% | PASS |
| `history_literal_deep_history` | 17.63ms | 30.00ms | 58.8% | 1.0% | PASS |
| `checkout_branch_clean` | 22.75ms | 43.00ms | 52.9% | 0.9% | PASS |
| `merge_data_no_conflicts` | 18.85ms | 33.00ms | 57.1% | 1.2% | PASS |
| `merge_data_secondary_index` | 645.82ms | 944.00ms | 68.4% | 1.1% | PASS |
| `merge_schema_no_conflicts` | 15.31ms | 24.00ms | 63.8% | 1.1% | PASS |
| `merge_data_conflicts` | 21.26ms | 33.00ms | 64.4% | 1.1% | PASS |
| `merge_data_conflicts_with_resolve` | 21.98ms | 34.00ms | 64.6% | 1.1% | PASS |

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
| copy_fsync | candidate | 48.584 | 47.554–61.853 | 45.244 | 2058.29 | 107968301 |
| push_initial | candidate | 306.500 | 304.491–323.049 | 304.769 | 326.26 | 107956807 |
| clone_initial | candidate | 340.569 | 316.823–344.454 | 330.741 | 293.63 | 108475105 |
| push_noop | candidate | 0.374 | 0.362–0.409 | 0.205 | — | 0 |
| fetch_noop | candidate | 0.088 | 0.081–0.091 | 0.088 | — | 0 |
| push_incremental | candidate | 45.399 | 43.105–45.646 | 43.202 | 22.03 | 7909775 |
| fetch_incremental | candidate | 50.640 | 49.460–50.991 | 48.994 | 19.75 | 7910084 |
| pull_fast_forward | candidate | 51.489 | 50.306–52.215 | 49.951 | 19.42 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.59 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.39 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.62 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.62 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.62 | 10.741 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.62 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.62 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 3951.425 | 3222.845–4159.116 | 568.040 | 253.07 | 1087718066 |
| push_initial | candidate | 5796.806 | 5783.874–6355.122 | 3134.696 | 172.51 | 1079566310 |
| clone_initial | candidate | 4400.792 | 4379.897–4723.793 | 3438.087 | 227.23 | 1102407396 |
| push_noop | candidate | 0.445 | 0.419–0.462 | 0.197 | — | 0 |
| fetch_noop | candidate | 0.081 | 0.079–0.085 | 0.082 | — | 0 |
| push_incremental | candidate | 183.445 | 183.369–185.936 | 181.740 | 5.45 | 15806003 |
| fetch_incremental | candidate | 191.580 | 190.942–192.716 | 188.917 | 5.22 | 15806513 |
| pull_fast_forward | candidate | 192.631 | 191.394–194.942 | 188.658 | 5.19 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.79 | 2091.665 | 1087.622 | 263446 | 20541 |
| clone_initial | candidate | 131.70 | 2178.463 | 1133.868 | 284112 | 32259 |
| push_noop | candidate | 44.06 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.06 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.39 | 46.452 | 15.928 | 10045 | 313 |
| fetch_incremental | candidate | 50.49 | 62.032 | 15.928 | 13844 | 313 |
| pull_fast_forward | candidate | 50.54 | 62.035 | 16.978 | 13860 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
