# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-15 08:46 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/49483451081)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.09× | 1.6% | **PASS** |
| Writes | 1.63× | 1.3% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.85× | 1.6% | **PASS** |
| Writes | 1.10× | 4.8% | **PASS** |
| Autocommit writes | 1.68× | 4.0% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.14× | 1.3% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.06× | 1.0% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.04× | 1.8% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.12× | 2.7% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.62× | 0.9% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.68× | 1.1% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.63× | 1.7% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.61× | 2.4% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.91× | 2.0% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.91× | 1.3% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.76× | 1.2% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.81× | 1.9% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 0.96× | 5.3% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.37× | 1.8% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.04× | 9.6% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.03× | 4.8% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.09× | 1.7% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.02× | 1.2% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 0.96× | 1.3% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.03× | 2.0% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 1.34× | 5.3% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.09× | 1.6% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 1.75× | 38.9% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 1.54× | 3.4% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 13.39ms | 15.19ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_range_select` | 5.90ms | 7.28ms | 1.2× | 2.7% | PASS |
| mem_reads | `oltp_sum_range` | 5.95ms | 7.04ms | 1.2× | 4.9% | PASS |
| mem_reads | `oltp_order_range` | 1.64ms | 1.81ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 2.25ms | 2.50ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 2.21ms | 2.85ms | 1.3× | 1.3% | PASS |
| mem_reads | `select_random_points` | 8.19ms | 7.12ms | 0.9× | 2.5% | PASS |
| mem_reads | `select_random_ranges` | 2.45ms | 2.73ms | 1.1× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 4.39ms | 6.03ms | 1.4× | 0.7% | PASS |
| mem_reads | `groupby_scan` | 19.36ms | 20.65ms | 1.1× | 0.6% | PASS |
| mem_reads | `index_join` | 3.55ms | 5.11ms | 1.4× | 1.8% | PASS |
| mem_reads | `index_join_scan` | 1.86ms | 3.06ms | 1.6× | 2.0% | PASS |
| mem_reads | `types_table_scan` | 698.17ms | 463.13ms | 0.7× | 0.3% | PASS |
| mem_reads | `table_scan` | 790.11ms | 534.41ms | 0.7× | 0.5% | PASS |
| mem_reads | `oltp_read_only` | 62.18ms | 71.05ms | 1.1× | 0.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 99.93ms | 145.01ms | 1.5× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 8.88ms | 14.66ms | 1.7× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 29.60ms | 54.28ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 19.49ms | 31.11ms | 1.6× | 2.4% | PASS |
| mem_writes | `oltp_delete_insert` | 26.18ms | 41.36ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_write_only` | 12.03ms | 24.45ms | 2.0× | 1.8% | PASS |
| mem_writes | `types_delete_insert` | 13.54ms | 17.97ms | 1.3× | 2.1% | PASS |
| mem_writes | `oltp_read_write` | 37.51ms | 56.76ms | 1.5× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 34.24ms | 20.04ms | 0.6× | 1.5% | PASS |
| file_reads | `oltp_range_select` | 8.22ms | 8.14ms | 1.0× | 5.3% | PASS |
| file_reads | `oltp_sum_range` | 8.04ms | 7.69ms | 1.0× | 3.1% | PASS |
| file_reads | `oltp_order_range` | 1.93ms | 1.92ms | 1.0× | 3.1% | PASS |
| file_reads | `oltp_distinct_range` | 2.52ms | 2.60ms | 1.0× | 2.5% | PASS |
| file_reads | `oltp_index_scan` | 4.48ms | 3.45ms | 0.8× | 2.3% | PASS |
| file_reads | `select_random_points` | 10.60ms | 8.38ms | 0.8× | 4.4% | PASS |
| file_reads | `select_random_ranges` | 4.65ms | 3.24ms | 0.7× | 2.0% | PASS |
| file_reads | `covering_index_scan` | 6.55ms | 6.55ms | 1.0× | 0.5% | PASS |
| file_reads | `groupby_scan` | 19.88ms | 20.69ms | 1.0× | 1.6% | PASS |
| file_reads | `index_join` | 4.78ms | 5.41ms | 1.1× | 1.4% | PASS |
| file_reads | `index_join_scan` | 2.15ms | 3.23ms | 1.5× | 2.3% | PASS |
| file_reads | `types_table_scan` | 699.55ms | 464.43ms | 0.7× | 0.3% | PASS |
| file_reads | `table_scan` | 791.74ms | 534.45ms | 0.7× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 91.50ms | 78.43ms | 0.9× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 139.92ms | 190.43ms | 1.4× | 2.9% | PASS |
| file_writes | `oltp_insert` | 19.71ms | 23.30ms | 1.2× | 13.7% | PASS |
| file_writes | `oltp_update_index` | 111.11ms | 106.77ms | 1.0× | 6.0% | PASS |
| file_writes | `oltp_update_non_index` | 90.26ms | 68.62ms | 0.8× | 3.0% | PASS |
| file_writes | `oltp_delete_insert` | 99.92ms | 86.11ms | 0.9× | 4.9% | PASS |
| file_writes | `oltp_write_only` | 65.20ms | 59.88ms | 0.9× | 5.7% | PASS |
| file_writes | `types_delete_insert` | 56.38ms | 39.79ms | 0.7× | 9.0% | PASS |
| file_writes | `oltp_read_write` | 92.15ms | 90.64ms | 1.0× | 4.2% | PASS |
| ac_reads | `oltp_point_select` | 20.01ms | 20.01ms | 1.0× | 2.6% | PASS |
| ac_reads | `oltp_range_select` | 6.86ms | 8.19ms | 1.2× | 5.0% | PASS |
| ac_reads | `oltp_sum_range` | 6.35ms | 7.60ms | 1.2× | 3.8% | PASS |
| ac_reads | `oltp_order_range` | 1.77ms | 1.93ms | 1.1× | 3.0% | PASS |
| ac_reads | `oltp_distinct_range` | 2.33ms | 2.60ms | 1.1× | 1.6% | PASS |
| ac_reads | `oltp_index_scan` | 2.96ms | 3.45ms | 1.2× | 2.2% | PASS |
| ac_reads | `select_random_points` | 9.06ms | 8.16ms | 0.9× | 3.3% | PASS |
| ac_reads | `select_random_ranges` | 3.25ms | 3.23ms | 1.0× | 2.7% | PASS |
| ac_reads | `covering_index_scan` | 5.08ms | 6.55ms | 1.3× | 0.6% | PASS |
| ac_reads | `groupby_scan` | 20.03ms | 20.67ms | 1.0× | 1.6% | PASS |
| ac_reads | `index_join` | 4.01ms | 5.35ms | 1.3× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 1.98ms | 3.25ms | 1.6× | 1.7% | PASS |
| ac_reads | `types_table_scan` | 699.44ms | 464.40ms | 0.7× | 0.3% | PASS |
| ac_reads | `table_scan` | 792.21ms | 534.65ms | 0.7× | 0.4% | PASS |
| ac_reads | `oltp_read_only` | 71.69ms | 78.40ms | 1.1× | 0.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 33.89ms | 38.60ms | 1.1× | 7.6% | PASS |
| ac_writes | `oltp_insert_ac` | 36.09ms | 47.11ms | 1.3× | 4.4% | PASS |
| ac_writes | `oltp_update_index_ac` | 37.84ms | 57.83ms | 1.5× | 5.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 34.61ms | 44.55ms | 1.3× | 6.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 33.97ms | 46.95ms | 1.4× | 5.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 33.26ms | 45.57ms | 1.4× | 3.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 31.46ms | 41.28ms | 1.3× | 6.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 36.15ms | 52.55ms | 1.5× | 3.8% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.96ms | 24.31ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_range_select` | 12.39ms | 11.51ms | 0.9× | 1.0% | PASS |
| mem_reads | `oltp_sum_range` | 12.56ms | 11.06ms | 0.9× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 2.51ms | 2.46ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.11ms | 3.16ms | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_index_scan` | 2.87ms | 4.45ms | 1.5× | 1.9% | PASS |
| mem_reads | `select_random_points` | 18.23ms | 16.73ms | 0.9× | 1.1% | PASS |
| mem_reads | `select_random_ranges` | 4.83ms | 4.44ms | 0.9× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 4.82ms | 7.01ms | 1.5× | 0.8% | PASS |
| mem_reads | `groupby_scan` | 23.76ms | 24.23ms | 1.0× | 0.4% | PASS |
| mem_reads | `index_join` | 9.40ms | 7.55ms | 0.8× | 2.0% | PASS |
| mem_reads | `index_join_scan` | 2.75ms | 5.33ms | 1.9× | 2.4% | PASS |
| mem_reads | `types_table_scan` | 771.70ms | 582.13ms | 0.8× | 0.6% | PASS |
| mem_reads | `table_scan` | 896.56ms | 653.70ms | 0.7× | 1.2% | PASS |
| mem_reads | `oltp_read_only` | 94.63ms | 95.70ms | 1.0× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 147.63ms | 198.62ms | 1.3× | 0.3% | PASS |
| mem_writes | `oltp_insert` | 11.71ms | 24.51ms | 2.1× | 1.2% | PASS |
| mem_writes | `oltp_update_index` | 49.95ms | 101.02ms | 2.0× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 35.65ms | 58.01ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 40.23ms | 71.25ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_write_only` | 20.97ms | 41.43ms | 2.0× | 0.9% | PASS |
| mem_writes | `types_delete_insert` | 29.00ms | 34.71ms | 1.2× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 69.97ms | 96.50ms | 1.4× | 1.3% | PASS |
| file_reads | `oltp_point_select` | 47.55ms | 30.20ms | 0.6× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 14.44ms | 12.16ms | 0.8× | 1.0% | PASS |
| file_reads | `oltp_sum_range` | 14.04ms | 11.46ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_order_range` | 2.71ms | 2.51ms | 0.9× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 3.37ms | 3.22ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_index_scan` | 5.05ms | 4.80ms | 0.9× | 2.2% | PASS |
| file_reads | `select_random_points` | 19.87ms | 16.95ms | 0.9× | 2.0% | PASS |
| file_reads | `select_random_ranges` | 6.94ms | 4.95ms | 0.7× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 7.08ms | 7.60ms | 1.1× | 0.5% | PASS |
| file_reads | `groupby_scan` | 23.82ms | 24.41ms | 1.0× | 0.4% | PASS |
| file_reads | `index_join` | 10.75ms | 7.86ms | 0.7× | 2.8% | PASS |
| file_reads | `index_join_scan` | 2.89ms | 5.23ms | 1.8× | 3.7% | PASS |
| file_reads | `types_table_scan` | 782.11ms | 583.44ms | 0.7× | 0.7% | PASS |
| file_reads | `table_scan` | 870.35ms | 653.51ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_read_only` | 127.38ms | 103.02ms | 0.8× | 1.3% | PASS |
| file_writes | `oltp_bulk_insert` | 162.43ms | 210.65ms | 1.3× | 1.1% | PASS |
| file_writes | `oltp_insert` | 15.34ms | 28.15ms | 1.8× | 1.7% | PASS |
| file_writes | `oltp_update_index` | 64.94ms | 107.31ms | 1.7× | 2.6% | PASS |
| file_writes | `oltp_update_non_index` | 50.51ms | 65.99ms | 1.3× | 1.9% | PASS |
| file_writes | `oltp_delete_insert` | 58.12ms | 78.54ms | 1.4× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 35.06ms | 48.39ms | 1.4× | 1.9% | PASS |
| file_writes | `types_delete_insert` | 43.67ms | 40.88ms | 0.9× | 1.9% | PASS |
| file_writes | `oltp_read_write` | 82.41ms | 101.35ms | 1.2× | 1.4% | PASS |
| ac_reads | `oltp_point_select` | 32.45ms | 29.68ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_range_select` | 13.17ms | 12.09ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_sum_range` | 13.20ms | 11.57ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_order_range` | 2.63ms | 2.54ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 3.28ms | 3.25ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 3.75ms | 5.13ms | 1.4× | 1.2% | PASS |
| ac_reads | `select_random_points` | 20.07ms | 17.67ms | 0.9× | 1.3% | PASS |
| ac_reads | `select_random_ranges` | 5.89ms | 5.05ms | 0.9× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 5.62ms | 7.70ms | 1.4× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 23.94ms | 24.54ms | 1.0× | 0.5% | PASS |
| ac_reads | `index_join` | 10.54ms | 8.34ms | 0.8× | 1.9% | PASS |
| ac_reads | `index_join_scan` | 3.09ms | 5.88ms | 1.9× | 1.5% | PASS |
| ac_reads | `types_table_scan` | 782.19ms | 584.12ms | 0.7× | 1.3% | PASS |
| ac_reads | `table_scan` | 872.81ms | 654.25ms | 0.7× | 0.8% | PASS |
| ac_reads | `oltp_read_only` | 113.10ms | 107.59ms | 1.0× | 1.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.36ms | 13.01ms | 1.4× | 1.3% | PASS |
| ac_writes | `oltp_insert_ac` | 10.59ms | 19.27ms | 1.8× | 1.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.88ms | 32.16ms | 3.0× | 1.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.03ms | 16.94ms | 1.9× | 1.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.42ms | 25.92ms | 2.5× | 1.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.18ms | 23.88ms | 2.3× | 1.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.45ms | 17.20ms | 1.8× | 1.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.79ms | 28.58ms | 2.1× | 1.1% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.46ms | 28.54ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_range_select` | 15.12ms | 12.61ms | 0.8× | 3.1% | PASS |
| mem_reads | `oltp_sum_range` | 12.52ms | 11.88ms | 0.9× | 2.8% | PASS |
| mem_reads | `oltp_order_range` | 2.77ms | 2.73ms | 1.0× | 1.8% | PASS |
| mem_reads | `oltp_distinct_range` | 3.64ms | 3.55ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.17ms | 4.85ms | 1.5× | 2.0% | PASS |
| mem_reads | `select_random_points` | 16.42ms | 15.66ms | 1.0× | 1.1% | PASS |
| mem_reads | `select_random_ranges` | 5.30ms | 4.87ms | 0.9× | 1.8% | PASS |
| mem_reads | `covering_index_scan` | 6.02ms | 8.06ms | 1.3× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 28.93ms | 29.14ms | 1.0× | 1.4% | PASS |
| mem_reads | `index_join` | 8.79ms | 8.08ms | 0.9× | 2.6% | PASS |
| mem_reads | `index_join_scan` | 3.05ms | 5.33ms | 1.7× | 1.5% | PASS |
| mem_reads | `types_table_scan` | 994.81ms | 791.88ms | 0.8× | 2.1% | PASS |
| mem_reads | `table_scan` | 1.15s | 890.04ms | 0.8× | 0.8% | PASS |
| mem_reads | `oltp_read_only` | 123.70ms | 113.21ms | 0.9× | 2.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 189.15ms | 256.46ms | 1.4× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 14.71ms | 30.19ms | 2.1× | 1.8% | PASS |
| mem_writes | `oltp_update_index` | 52.72ms | 103.07ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_update_non_index` | 40.72ms | 63.66ms | 1.6× | 1.8% | PASS |
| mem_writes | `oltp_delete_insert` | 43.76ms | 76.99ms | 1.8× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 24.30ms | 46.71ms | 1.9× | 1.2% | PASS |
| mem_writes | `types_delete_insert` | 33.24ms | 38.77ms | 1.2× | 1.3% | PASS |
| mem_writes | `oltp_read_write` | 86.16ms | 109.20ms | 1.3× | 2.7% | PASS |
| file_reads | `oltp_point_select` | 100.33ms | 45.69ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 22.49ms | 14.30ms | 0.6× | 2.3% | PASS |
| file_reads | `oltp_sum_range` | 19.96ms | 13.43ms | 0.7× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 3.67ms | 3.01ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_distinct_range` | 4.55ms | 3.86ms | 0.8× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 10.59ms | 6.93ms | 0.7× | 0.7% | PASS |
| file_reads | `select_random_points` | 25.57ms | 18.21ms | 0.7× | 2.3% | PASS |
| file_reads | `select_random_ranges` | 12.90ms | 6.77ms | 0.5× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 13.71ms | 10.34ms | 0.8× | 0.9% | PASS |
| file_reads | `groupby_scan` | 30.43ms | 29.86ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 14.48ms | 10.37ms | 0.7× | 2.0% | PASS |
| file_reads | `index_join_scan` | 4.08ms | 6.00ms | 1.5× | 3.5% | PASS |
| file_reads | `types_table_scan` | 1.03s | 838.01ms | 0.8× | 2.2% | PASS |
| file_reads | `table_scan` | 1.14s | 875.35ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_read_only` | 227.26ms | 137.51ms | 0.6× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 258.49ms | 318.90ms | 1.2× | 5.9% | PASS |
| file_writes | `oltp_insert` | 28.17ms | 51.24ms | 1.8× | 9.1% | PASS |
| file_writes | `oltp_update_index` | 167.84ms | 199.59ms | 1.2× | 8.8% | PASS |
| file_writes | `oltp_update_non_index` | 141.60ms | 128.08ms | 0.9× | 4.4% | PASS |
| file_writes | `oltp_delete_insert` | 169.84ms | 148.34ms | 0.9× | 10.8% | PASS |
| file_writes | `oltp_write_only` | 112.70ms | 99.71ms | 0.9× | 14.6% | PASS |
| file_writes | `types_delete_insert` | 120.48ms | 82.30ms | 0.7× | 13.4% | PASS |
| file_writes | `oltp_read_write` | 176.42ms | 163.62ms | 0.9× | 10.2% | PASS |
| ac_reads | `oltp_point_select` | 51.63ms | 45.11ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 16.92ms | 14.05ms | 0.8× | 2.1% | PASS |
| ac_reads | `oltp_sum_range` | 15.47ms | 13.39ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 3.26ms | 3.02ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 4.06ms | 3.83ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 5.99ms | 6.88ms | 1.1× | 1.1% | PASS |
| ac_reads | `select_random_points` | 20.35ms | 17.89ms | 0.9× | 1.9% | PASS |
| ac_reads | `select_random_ranges` | 8.06ms | 6.70ms | 0.8× | 1.3% | PASS |
| ac_reads | `covering_index_scan` | 8.77ms | 10.03ms | 1.1× | 1.1% | PASS |
| ac_reads | `groupby_scan` | 29.05ms | 29.12ms | 1.0× | 1.0% | PASS |
| ac_reads | `index_join` | 11.06ms | 9.61ms | 0.9× | 2.6% | PASS |
| ac_reads | `index_join_scan` | 3.64ms | 5.80ms | 1.6× | 2.3% | PASS |
| ac_reads | `types_table_scan` | 983.93ms | 787.17ms | 0.8× | 3.7% | PASS |
| ac_reads | `table_scan` | 1.09s | 843.11ms | 0.8× | 2.5% | PASS |
| ac_reads | `oltp_read_only` | 152.23ms | 135.23ms | 0.9× | 2.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 35.30ms | 41.93ms | 1.2× | 47.8% | PASS |
| ac_writes | `oltp_insert_ac` | 38.69ms | 65.22ms | 1.7× | 36.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 32.79ms | 79.33ms | 2.4× | 33.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 29.76ms | 42.19ms | 1.4× | 29.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 31.24ms | 60.03ms | 1.9× | 32.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 33.17ms | 71.28ms | 2.1× | 41.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 28.08ms | 65.93ms | 2.3× | 48.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 41.71ms | 79.37ms | 1.9× | 42.9% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.50ms | 27.19ms | 1.1× | 2.5% | PASS |
| mem_reads | `oltp_range_select` | 13.84ms | 14.30ms | 1.0× | 2.7% | PASS |
| mem_reads | `oltp_sum_range` | 12.90ms | 13.85ms | 1.1× | 2.8% | PASS |
| mem_reads | `oltp_order_range` | 2.57ms | 2.68ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 3.25ms | 3.40ms | 1.0× | 2.3% | PASS |
| mem_reads | `oltp_index_scan` | 3.62ms | 5.16ms | 1.4× | 4.5% | PASS |
| mem_reads | `select_random_points` | 20.42ms | 20.53ms | 1.0× | 2.4% | PASS |
| mem_reads | `select_random_ranges` | 5.35ms | 5.79ms | 1.1× | 2.1% | PASS |
| mem_reads | `covering_index_scan` | 4.66ms | 6.95ms | 1.5× | 2.9% | PASS |
| mem_reads | `groupby_scan` | 24.42ms | 25.34ms | 1.0× | 1.3% | PASS |
| mem_reads | `index_join` | 5.58ms | 8.06ms | 1.4× | 5.5% | PASS |
| mem_reads | `index_join_scan` | 3.45ms | 5.64ms | 1.6× | 4.7% | PASS |
| mem_reads | `types_table_scan` | 860.73ms | 572.52ms | 0.7× | 3.5% | PASS |
| mem_reads | `table_scan` | 1.11s | 656.76ms | 0.6× | 3.6% | PASS |
| mem_reads | `oltp_read_only` | 94.17ms | 102.68ms | 1.1× | 1.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 170.66ms | 225.58ms | 1.3× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 13.36ms | 24.44ms | 1.8× | 1.9% | PASS |
| mem_writes | `oltp_update_index` | 53.81ms | 97.12ms | 1.8× | 2.5% | PASS |
| mem_writes | `oltp_update_non_index` | 42.21ms | 61.68ms | 1.5× | 2.1% | PASS |
| mem_writes | `oltp_delete_insert` | 39.94ms | 71.55ms | 1.8× | 2.4% | PASS |
| mem_writes | `oltp_write_only` | 21.61ms | 41.55ms | 1.9× | 2.9% | PASS |
| mem_writes | `types_delete_insert` | 25.77ms | 34.02ms | 1.3× | 3.3% | PASS |
| mem_writes | `oltp_read_write` | 70.07ms | 98.26ms | 1.4× | 5.4% | PASS |
| file_reads | `oltp_point_select` | 87.26ms | 44.71ms | 0.5× | 2.2% | PASS |
| file_reads | `oltp_range_select` | 20.27ms | 15.94ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_sum_range` | 19.28ms | 15.70ms | 0.8× | 2.2% | PASS |
| file_reads | `oltp_order_range` | 3.43ms | 3.02ms | 0.9× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 4.01ms | 3.63ms | 0.9× | 1.5% | PASS |
| file_reads | `oltp_index_scan` | 10.36ms | 6.83ms | 0.7× | 1.9% | PASS |
| file_reads | `select_random_points` | 28.42ms | 23.76ms | 0.8× | 2.3% | PASS |
| file_reads | `select_random_ranges` | 12.11ms | 7.87ms | 0.7× | 2.1% | PASS |
| file_reads | `covering_index_scan` | 12.10ms | 9.59ms | 0.8× | 1.8% | PASS |
| file_reads | `groupby_scan` | 26.06ms | 26.54ms | 1.0× | 1.4% | PASS |
| file_reads | `index_join` | 9.74ms | 10.12ms | 1.0× | 3.5% | PASS |
| file_reads | `index_join_scan` | 4.13ms | 5.64ms | 1.4× | 9.1% | PASS |
| file_reads | `types_table_scan` | 916.68ms | 602.96ms | 0.7× | 2.0% | PASS |
| file_reads | `table_scan` | 1.17s | 692.09ms | 0.6× | 1.8% | PASS |
| file_reads | `oltp_read_only` | 197.38ms | 133.84ms | 0.7× | 1.8% | PASS |
| file_writes | `oltp_bulk_insert` | 222.59ms | 276.72ms | 1.2× | 2.2% | PASS |
| file_writes | `oltp_insert` | 23.37ms | 36.88ms | 1.6× | 16.8% | PASS |
| file_writes | `oltp_update_index` | 158.78ms | 152.83ms | 1.0× | 3.4% | PASS |
| file_writes | `oltp_update_non_index` | 131.98ms | 103.01ms | 0.8× | 3.9% | PASS |
| file_writes | `oltp_delete_insert` | 133.01ms | 122.29ms | 0.9× | 4.8% | PASS |
| file_writes | `oltp_write_only` | 92.11ms | 87.58ms | 1.0× | 6.9% | PASS |
| file_writes | `types_delete_insert` | 81.44ms | 77.67ms | 1.0× | 7.9% | PASS |
| file_writes | `oltp_read_write` | 142.49ms | 148.52ms | 1.0× | 4.9% | PASS |
| ac_reads | `oltp_point_select` | 46.42ms | 45.25ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_range_select` | 16.76ms | 16.49ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_sum_range` | 15.66ms | 16.32ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_order_range` | 3.06ms | 3.06ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.58ms | 3.59ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_index_scan` | 6.42ms | 7.17ms | 1.1× | 1.4% | PASS |
| ac_reads | `select_random_points` | 24.25ms | 23.61ms | 1.0× | 2.9% | PASS |
| ac_reads | `select_random_ranges` | 7.75ms | 7.73ms | 1.0× | 1.9% | PASS |
| ac_reads | `covering_index_scan` | 7.80ms | 9.71ms | 1.2× | 3.0% | PASS |
| ac_reads | `groupby_scan` | 25.27ms | 25.75ms | 1.0× | 1.2% | PASS |
| ac_reads | `index_join` | 7.62ms | 10.09ms | 1.3× | 5.5% | PASS |
| ac_reads | `index_join_scan` | 3.43ms | 5.19ms | 1.5× | 3.7% | PASS |
| ac_reads | `types_table_scan` | 809.48ms | 553.53ms | 0.7× | 1.7% | PASS |
| ac_reads | `table_scan` | 1.04s | 641.41ms | 0.6× | 3.8% | PASS |
| ac_reads | `oltp_read_only` | 129.66ms | 127.84ms | 1.0× | 2.1% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.14ms | 28.47ms | 1.3× | 2.7% | PASS |
| ac_writes | `oltp_insert_ac` | 26.31ms | 38.38ms | 1.5× | 3.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.98ms | 51.78ms | 1.9× | 3.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.79ms | 32.92ms | 1.5× | 2.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.28ms | 40.58ms | 1.6× | 3.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.69ms | 40.04ms | 1.6× | 4.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 27.23ms | 39.28ms | 1.4× | 4.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.48ms | 45.90ms | 1.6× | 2.4% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 50s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 22.70ms | 38.00ms | 59.7% | 1.3% | PASS |
| `status_dirty_many_tables` | 25.26ms | 42.00ms | 60.2% | 0.8% | PASS |
| `diff_regular_working_one_table` | 21.81ms | 33.00ms | 66.1% | 1.0% | PASS |
| `diff_regular_working_many_tables` | 28.16ms | 50.00ms | 56.3% | 0.8% | PASS |
| `diff_stat_working_many_tables` | 28.56ms | 48.00ms | 59.5% | 1.0% | PASS |
| `diff_schema_working_many_tables` | 28.89ms | 48.00ms | 60.2% | 1.4% | PASS |
| `branch_list_many_branches` | 16.14ms | 25.00ms | 64.6% | 1.5% | PASS |
| `branch_create_delete` | 17.18ms | 27.00ms | 63.6% | 1.1% | PASS |
| `at_literal_deep_history` | 16.84ms | 28.00ms | 60.1% | 1.4% | PASS |
| `diff_literal_deep_history` | 16.94ms | 28.00ms | 60.5% | 1.3% | PASS |
| `history_literal_deep_history` | 17.31ms | 30.00ms | 57.7% | 0.9% | PASS |
| `checkout_branch_clean` | 22.77ms | 43.00ms | 53.0% | 1.3% | PASS |
| `merge_data_no_conflicts` | 18.81ms | 33.00ms | 57.0% | 1.5% | PASS |
| `merge_data_secondary_index` | 627.61ms | 944.00ms | 66.5% | 0.9% | PASS |
| `merge_schema_no_conflicts` | 14.87ms | 24.00ms | 62.0% | 2.0% | PASS |
| `merge_data_conflicts` | 20.50ms | 33.00ms | 62.1% | 0.8% | PASS |
| `merge_data_conflicts_with_resolve` | 21.02ms | 34.00ms | 61.8% | 0.7% | PASS |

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
| copy_fsync | candidate | 50.088 | 45.328–61.039 | 46.519 | 1996.49 | 107968301 |
| push_initial | candidate | 299.979 | 296.968–309.316 | 298.612 | 333.36 | 107956807 |
| clone_initial | candidate | 334.616 | 333.291–335.483 | 325.151 | 298.85 | 108475105 |
| push_noop | candidate | 0.369 | 0.341–0.432 | 0.196 | — | 0 |
| fetch_noop | candidate | 0.079 | 0.076–0.088 | 0.080 | — | 0 |
| push_incremental | candidate | 42.136 | 41.001–43.899 | 41.146 | 23.73 | 7909775 |
| fetch_incremental | candidate | 48.262 | 47.758–48.905 | 47.110 | 20.72 | 7910084 |
| pull_fast_forward | candidate | 49.683 | 49.129–50.023 | 48.244 | 20.13 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.49 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.40 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.77 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.77 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.77 | 10.741 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.77 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.77 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 2651.988 | 2643.230–2659.989 | 388.829 | 377.08 | 1087718066 |
| push_initial | candidate | 7286.011 | 7261.442–7299.031 | 5102.527 | 137.25 | 1079566310 |
| clone_initial | candidate | 5503.426 | 5496.977–5554.277 | 5256.394 | 181.70 | 1102407396 |
| push_noop | candidate | 0.694 | 0.691–0.914 | 0.372 | — | 0 |
| fetch_noop | candidate | 0.176 | 0.174–0.183 | 0.182 | — | 0 |
| push_incremental | candidate | 257.221 | 257.048–260.072 | 251.286 | 3.89 | 15806003 |
| fetch_incremental | candidate | 265.704 | 260.631–267.779 | 258.800 | 3.76 | 15806513 |
| pull_fast_forward | candidate | 267.108 | 266.607–267.633 | 260.697 | 3.74 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 136.01 | 2091.553 | 1087.622 | 263419 | 20541 |
| clone_initial | candidate | 131.48 | 2178.351 | 1133.868 | 284085 | 32259 |
| push_noop | candidate | 44.46 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.46 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.32 | 46.537 | 15.928 | 10066 | 313 |
| fetch_incremental | candidate | 50.44 | 62.121 | 15.928 | 13866 | 313 |
| pull_fast_forward | candidate | 50.43 | 62.124 | 16.978 | 13882 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
