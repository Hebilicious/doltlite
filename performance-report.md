# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-03 13:43 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/47100608186)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.10× | 1.2% | **PASS** |
| Writes | 1.66× | 1.4% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.88× | 1.3% | **PASS** |
| Writes | 1.32× | 1.8% | **PASS** |
| Autocommit writes | 2.02× | 4.9% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.13× | 1.4% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.06× | 1.0% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.08× | 1.0% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.14× | 1.5% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.64× | 1.4% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.67× | 1.3% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.65× | 1.4% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.66× | 1.6% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.81× | 1.3% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.91× | 1.4% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.92× | 0.9% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.87× | 1.6% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.20× | 2.4% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.38× | 1.6% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.41× | 1.8% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.28× | 1.8% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.04× | 1.4% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.02× | 1.3% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.03× | 1.4% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.07× | 1.5% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 1.91× | 11.2% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.08× | 2.0% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 2.10× | 2.0% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.01× | 5.7% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.63ms | 28.64ms | 1.2× | 2.6% | PASS |
| mem_reads | `oltp_range_select` | 10.85ms | 11.70ms | 1.1× | 2.5% | PASS |
| mem_reads | `oltp_sum_range` | 9.52ms | 10.92ms | 1.1× | 1.9% | PASS |
| mem_reads | `oltp_order_range` | 2.60ms | 2.87ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_distinct_range` | 3.73ms | 4.00ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 3.90ms | 5.32ms | 1.4× | 1.4% | PASS |
| mem_reads | `select_random_points` | 13.87ms | 11.59ms | 0.8× | 3.1% | PASS |
| mem_reads | `select_random_ranges` | 4.69ms | 4.93ms | 1.1× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 7.63ms | 10.65ms | 1.4× | 1.1% | PASS |
| mem_reads | `groupby_scan` | 30.30ms | 32.09ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 5.79ms | 8.73ms | 1.5× | 2.2% | PASS |
| mem_reads | `index_join_scan` | 3.38ms | 5.56ms | 1.6× | 3.2% | PASS |
| mem_reads | `types_table_scan` | 1.09s | 776.18ms | 0.7× | 0.6% | PASS |
| mem_reads | `table_scan` | 1.25s | 898.76ms | 0.7× | 0.5% | PASS |
| mem_reads | `oltp_read_only` | 111.17ms | 121.46ms | 1.1× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 178.48ms | 269.64ms | 1.5× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 15.21ms | 26.74ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 50.72ms | 92.34ms | 1.8× | 1.9% | PASS |
| mem_writes | `oltp_update_non_index` | 35.59ms | 55.63ms | 1.6× | 1.6% | PASS |
| mem_writes | `oltp_delete_insert` | 45.63ms | 74.56ms | 1.6× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 22.41ms | 44.70ms | 2.0× | 1.1% | PASS |
| mem_writes | `types_delete_insert` | 24.70ms | 32.38ms | 1.3× | 1.9% | PASS |
| mem_writes | `oltp_read_write` | 68.00ms | 102.94ms | 1.5× | 1.4% | PASS |
| file_reads | `oltp_point_select` | 93.06ms | 45.90ms | 0.5× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 18.18ms | 13.61ms | 0.7× | 1.6% | PASS |
| file_reads | `oltp_sum_range` | 17.02ms | 13.00ms | 0.8× | 1.5% | PASS |
| file_reads | `oltp_order_range` | 3.48ms | 3.16ms | 0.9× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 4.59ms | 4.27ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 11.13ms | 7.39ms | 0.7× | 1.2% | PASS |
| file_reads | `select_random_points` | 22.01ms | 13.62ms | 0.6× | 2.1% | PASS |
| file_reads | `select_random_ranges` | 11.80ms | 6.82ms | 0.6× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 14.97ms | 12.80ms | 0.9× | 1.3% | PASS |
| file_reads | `groupby_scan` | 31.26ms | 32.55ms | 1.0× | 1.2% | PASS |
| file_reads | `index_join` | 9.92ms | 10.03ms | 1.0× | 2.3% | PASS |
| file_reads | `index_join_scan` | 4.24ms | 5.79ms | 1.4× | 1.6% | PASS |
| file_reads | `types_table_scan` | 1.05s | 763.06ms | 0.7× | 1.8% | PASS |
| file_reads | `table_scan` | 1.24s | 884.62ms | 0.7× | 1.2% | PASS |
| file_reads | `oltp_read_only` | 212.31ms | 147.95ms | 0.7× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 195.32ms | 283.64ms | 1.5× | 1.4% | PASS |
| file_writes | `oltp_insert` | 23.93ms | 30.79ms | 1.3× | 2.7% | PASS |
| file_writes | `oltp_update_index` | 82.19ms | 110.14ms | 1.3× | 1.8% | PASS |
| file_writes | `oltp_update_non_index` | 61.38ms | 63.72ms | 1.0× | 2.5% | PASS |
| file_writes | `oltp_delete_insert` | 71.34ms | 84.77ms | 1.2× | 1.8% | PASS |
| file_writes | `oltp_write_only` | 49.52ms | 56.95ms | 1.2× | 3.2% | PASS |
| file_writes | `types_delete_insert` | 42.96ms | 40.70ms | 0.9× | 2.6% | PASS |
| file_writes | `oltp_read_write` | 97.37ms | 115.71ms | 1.2× | 2.4% | PASS |
| ac_reads | `oltp_point_select` | 46.94ms | 46.13ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 13.35ms | 13.51ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_sum_range` | 12.23ms | 12.86ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 2.99ms | 3.14ms | 1.1× | 2.2% | PASS |
| ac_reads | `oltp_distinct_range` | 4.10ms | 4.26ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 6.53ms | 7.31ms | 1.1× | 2.0% | PASS |
| ac_reads | `select_random_points` | 16.39ms | 13.43ms | 0.8× | 1.5% | PASS |
| ac_reads | `select_random_ranges` | 7.19ms | 6.82ms | 0.9× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 10.61ms | 12.85ms | 1.2× | 1.4% | PASS |
| ac_reads | `groupby_scan` | 30.58ms | 32.47ms | 1.1× | 0.6% | PASS |
| ac_reads | `index_join` | 7.54ms | 9.92ms | 1.3× | 2.5% | PASS |
| ac_reads | `index_join_scan` | 3.75ms | 5.77ms | 1.5× | 1.8% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 762.02ms | 0.7× | 1.0% | PASS |
| ac_reads | `table_scan` | 1.21s | 874.73ms | 0.7× | 1.5% | PASS |
| ac_reads | `oltp_read_only` | 143.46ms | 146.37ms | 1.0× | 1.1% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 30.97ms | 43.71ms | 1.4× | 14.7% | PASS |
| ac_writes | `oltp_insert_ac` | 31.19ms | 59.58ms | 1.9× | 13.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 33.66ms | 75.56ms | 2.2× | 12.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 29.32ms | 51.87ms | 1.8× | 11.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 29.94ms | 62.40ms | 2.1× | 8.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 29.66ms | 60.68ms | 2.0× | 9.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 26.75ms | 51.34ms | 1.9× | 10.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 35.85ms | 69.08ms | 1.9× | 10.0% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.15ms | 24.49ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_range_select` | 12.51ms | 11.53ms | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_sum_range` | 12.44ms | 10.97ms | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_order_range` | 2.52ms | 2.50ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 3.20ms | 3.24ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 2.94ms | 4.75ms | 1.6× | 1.4% | PASS |
| mem_reads | `select_random_points` | 18.51ms | 17.05ms | 0.9× | 1.1% | PASS |
| mem_reads | `select_random_ranges` | 4.89ms | 4.54ms | 0.9× | 0.9% | PASS |
| mem_reads | `covering_index_scan` | 4.83ms | 7.06ms | 1.5× | 0.8% | PASS |
| mem_reads | `groupby_scan` | 23.97ms | 24.44ms | 1.0× | 0.6% | PASS |
| mem_reads | `index_join` | 9.51ms | 7.74ms | 0.8× | 1.6% | PASS |
| mem_reads | `index_join_scan` | 2.78ms | 5.38ms | 1.9× | 2.0% | PASS |
| mem_reads | `types_table_scan` | 780.79ms | 582.85ms | 0.7× | 0.7% | PASS |
| mem_reads | `table_scan` | 902.88ms | 655.67ms | 0.7× | 2.0% | PASS |
| mem_reads | `oltp_read_only` | 99.48ms | 98.92ms | 1.0× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 148.31ms | 200.52ms | 1.4× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 11.74ms | 24.32ms | 2.1× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 48.34ms | 96.48ms | 2.0× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 34.34ms | 56.56ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_delete_insert` | 39.08ms | 69.05ms | 1.8× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 20.73ms | 40.42ms | 1.9× | 1.5% | PASS |
| mem_writes | `types_delete_insert` | 28.21ms | 33.80ms | 1.2× | 1.3% | PASS |
| mem_writes | `oltp_read_write` | 68.42ms | 94.94ms | 1.4× | 1.5% | PASS |
| file_reads | `oltp_point_select` | 47.60ms | 30.19ms | 0.6× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 14.51ms | 12.22ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 14.88ms | 11.73ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 2.78ms | 2.58ms | 0.9× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 3.50ms | 3.34ms | 1.0× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 5.18ms | 5.31ms | 1.0× | 1.4% | PASS |
| file_reads | `select_random_points` | 20.88ms | 17.51ms | 0.8× | 1.4% | PASS |
| file_reads | `select_random_ranges` | 7.00ms | 5.02ms | 0.7× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 7.10ms | 7.64ms | 1.1× | 0.8% | PASS |
| file_reads | `groupby_scan` | 23.86ms | 24.45ms | 1.0× | 0.4% | PASS |
| file_reads | `index_join` | 10.69ms | 7.90ms | 0.7× | 1.9% | PASS |
| file_reads | `index_join_scan` | 3.12ms | 5.70ms | 1.8× | 3.2% | PASS |
| file_reads | `types_table_scan` | 776.12ms | 585.40ms | 0.8× | 0.5% | PASS |
| file_reads | `table_scan` | 903.24ms | 656.09ms | 0.7× | 2.5% | PASS |
| file_reads | `oltp_read_only` | 131.78ms | 105.65ms | 0.8× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 162.21ms | 210.18ms | 1.3× | 0.9% | PASS |
| file_writes | `oltp_insert` | 15.36ms | 28.27ms | 1.8× | 1.7% | PASS |
| file_writes | `oltp_update_index` | 65.42ms | 107.40ms | 1.6× | 1.6% | PASS |
| file_writes | `oltp_update_non_index` | 50.53ms | 66.42ms | 1.3× | 1.6% | PASS |
| file_writes | `oltp_delete_insert` | 57.53ms | 78.54ms | 1.4× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 35.63ms | 49.56ms | 1.4× | 1.6% | PASS |
| file_writes | `types_delete_insert` | 44.63ms | 41.53ms | 0.9× | 3.1% | PASS |
| file_writes | `oltp_read_write` | 82.04ms | 101.21ms | 1.2× | 1.4% | PASS |
| ac_reads | `oltp_point_select` | 32.53ms | 29.80ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 13.25ms | 12.08ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_sum_range` | 13.17ms | 11.55ms | 0.9× | 1.7% | PASS |
| ac_reads | `oltp_order_range` | 2.61ms | 2.52ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_distinct_range` | 3.29ms | 3.27ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 3.72ms | 5.12ms | 1.4× | 1.3% | PASS |
| ac_reads | `select_random_points` | 19.90ms | 17.63ms | 0.9× | 2.2% | PASS |
| ac_reads | `select_random_ranges` | 5.73ms | 4.94ms | 0.9× | 1.3% | PASS |
| ac_reads | `covering_index_scan` | 5.59ms | 7.53ms | 1.3× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 23.56ms | 24.25ms | 1.0× | 0.5% | PASS |
| ac_reads | `index_join` | 9.73ms | 7.40ms | 0.8× | 2.4% | PASS |
| ac_reads | `index_join_scan` | 2.87ms | 5.16ms | 1.8× | 3.6% | PASS |
| ac_reads | `types_table_scan` | 773.21ms | 581.42ms | 0.8× | 0.8% | PASS |
| ac_reads | `table_scan` | 895.79ms | 652.26ms | 0.7× | 1.5% | PASS |
| ac_reads | `oltp_read_only` | 102.82ms | 101.20ms | 1.0× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.27ms | 12.84ms | 1.4× | 1.0% | PASS |
| ac_writes | `oltp_insert_ac` | 10.48ms | 18.98ms | 1.8× | 1.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 11.16ms | 32.68ms | 2.9× | 3.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.77ms | 18.06ms | 1.8× | 4.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 11.01ms | 26.91ms | 2.4× | 5.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.30ms | 24.31ms | 2.4× | 2.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.57ms | 17.61ms | 1.8× | 1.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 14.34ms | 30.29ms | 2.1× | 1.7% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.41ms | 23.95ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_range_select` | 11.51ms | 11.24ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_sum_range` | 11.31ms | 10.63ms | 0.9× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 2.40ms | 2.44ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 3.08ms | 3.16ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.88ms | 4.52ms | 1.6× | 2.0% | PASS |
| mem_reads | `select_random_points` | 17.48ms | 16.34ms | 0.9× | 1.4% | PASS |
| mem_reads | `select_random_ranges` | 4.68ms | 4.48ms | 1.0× | 1.2% | PASS |
| mem_reads | `covering_index_scan` | 4.84ms | 7.05ms | 1.5× | 1.0% | PASS |
| mem_reads | `groupby_scan` | 23.38ms | 24.19ms | 1.0× | 0.4% | PASS |
| mem_reads | `index_join` | 9.53ms | 8.17ms | 0.9× | 1.5% | PASS |
| mem_reads | `index_join_scan` | 2.74ms | 5.38ms | 2.0× | 1.5% | PASS |
| mem_reads | `types_table_scan` | 775.01ms | 587.79ms | 0.8× | 1.0% | PASS |
| mem_reads | `table_scan` | 880.16ms | 648.29ms | 0.7× | 2.3% | PASS |
| mem_reads | `oltp_read_only` | 92.39ms | 93.90ms | 1.0× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 145.81ms | 194.80ms | 1.3× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 11.85ms | 23.80ms | 2.0× | 1.4% | PASS |
| mem_writes | `oltp_update_index` | 44.86ms | 87.56ms | 2.0× | 1.5% | PASS |
| mem_writes | `oltp_update_non_index` | 32.45ms | 52.43ms | 1.6× | 1.3% | PASS |
| mem_writes | `oltp_delete_insert` | 33.86ms | 60.65ms | 1.8× | 2.0% | PASS |
| mem_writes | `oltp_write_only` | 18.65ms | 35.54ms | 1.9× | 2.3% | PASS |
| mem_writes | `types_delete_insert` | 25.58ms | 30.80ms | 1.2× | 0.7% | PASS |
| mem_writes | `oltp_read_write` | 63.90ms | 89.11ms | 1.4× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 47.07ms | 29.28ms | 0.6× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 13.60ms | 11.80ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 13.41ms | 11.25ms | 0.8× | 0.7% | PASS |
| file_reads | `oltp_order_range` | 2.66ms | 2.55ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 3.29ms | 3.23ms | 1.0× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 5.14ms | 5.20ms | 1.0× | 1.7% | PASS |
| file_reads | `select_random_points` | 20.38ms | 17.01ms | 0.8× | 1.0% | PASS |
| file_reads | `select_random_ranges` | 6.96ms | 4.90ms | 0.7× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 7.11ms | 7.58ms | 1.1× | 0.8% | PASS |
| file_reads | `groupby_scan` | 23.57ms | 24.36ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 10.88ms | 8.52ms | 0.8× | 2.4% | PASS |
| file_reads | `index_join_scan` | 3.01ms | 5.45ms | 1.8× | 1.8% | PASS |
| file_reads | `types_table_scan` | 771.70ms | 588.14ms | 0.8× | 0.5% | PASS |
| file_reads | `table_scan` | 877.59ms | 648.01ms | 0.7× | 0.6% | PASS |
| file_reads | `oltp_read_only` | 122.65ms | 100.79ms | 0.8× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 158.68ms | 206.79ms | 1.3× | 0.8% | PASS |
| file_writes | `oltp_insert` | 15.21ms | 27.92ms | 1.8× | 1.9% | PASS |
| file_writes | `oltp_update_index` | 61.52ms | 103.80ms | 1.7× | 1.6% | PASS |
| file_writes | `oltp_update_non_index` | 47.01ms | 64.09ms | 1.4× | 1.8% | PASS |
| file_writes | `oltp_delete_insert` | 54.02ms | 78.34ms | 1.5× | 2.5% | PASS |
| file_writes | `oltp_write_only` | 33.78ms | 48.52ms | 1.4× | 1.6% | PASS |
| file_writes | `types_delete_insert` | 38.87ms | 38.85ms | 1.0× | 1.8% | PASS |
| file_writes | `oltp_read_write` | 79.12ms | 99.87ms | 1.3× | 1.8% | PASS |
| ac_reads | `oltp_point_select` | 31.71ms | 29.14ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 12.37ms | 11.73ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_sum_range` | 12.37ms | 11.29ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_order_range` | 2.56ms | 2.56ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_distinct_range` | 3.23ms | 3.27ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 3.86ms | 5.29ms | 1.4× | 1.3% | PASS |
| ac_reads | `select_random_points` | 19.83ms | 17.49ms | 0.9× | 1.5% | PASS |
| ac_reads | `select_random_ranges` | 5.64ms | 5.02ms | 0.9× | 1.6% | PASS |
| ac_reads | `covering_index_scan` | 5.64ms | 7.66ms | 1.4× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 23.48ms | 24.44ms | 1.0× | 0.4% | PASS |
| ac_reads | `index_join` | 10.36ms | 8.62ms | 0.8× | 1.7% | PASS |
| ac_reads | `index_join_scan` | 3.02ms | 5.68ms | 1.9× | 2.8% | PASS |
| ac_reads | `types_table_scan` | 781.85ms | 588.51ms | 0.8× | 1.0% | PASS |
| ac_reads | `table_scan` | 887.11ms | 651.20ms | 0.7× | 1.9% | PASS |
| ac_reads | `oltp_read_only` | 102.00ms | 100.68ms | 1.0× | 1.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.26ms | 12.88ms | 1.4× | 1.3% | PASS |
| ac_writes | `oltp_insert_ac` | 10.56ms | 22.76ms | 2.2× | 1.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 11.07ms | 32.61ms | 2.9× | 2.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.04ms | 16.69ms | 1.8× | 1.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.39ms | 24.33ms | 2.3× | 1.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.43ms | 23.77ms | 2.3× | 2.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.59ms | 17.62ms | 1.8× | 2.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 14.04ms | 28.67ms | 2.0× | 2.2% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 37.17ms | 40.86ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_range_select` | 22.81ms | 22.95ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_sum_range` | 18.97ms | 21.54ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_order_range` | 3.73ms | 4.04ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 4.88ms | 5.20ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_index_scan` | 4.82ms | 6.48ms | 1.3× | 1.5% | PASS |
| mem_reads | `select_random_points` | 30.24ms | 31.76ms | 1.1× | 1.5% | PASS |
| mem_reads | `select_random_ranges` | 8.04ms | 8.77ms | 1.1× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 8.01ms | 11.37ms | 1.4× | 1.8% | PASS |
| mem_reads | `groupby_scan` | 37.38ms | 39.51ms | 1.1× | 0.6% | PASS |
| mem_reads | `index_join` | 8.30ms | 12.19ms | 1.5× | 1.9% | PASS |
| mem_reads | `index_join_scan` | 3.98ms | 6.55ms | 1.6× | 3.1% | PASS |
| mem_reads | `types_table_scan` | 1.15s | 904.49ms | 0.8× | 0.8% | PASS |
| mem_reads | `table_scan` | 1.36s | 999.35ms | 0.7× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 163.87ms | 176.18ms | 1.1× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 250.97ms | 330.02ms | 1.3× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 19.30ms | 35.10ms | 1.8× | 1.3% | PASS |
| mem_writes | `oltp_update_index` | 70.80ms | 130.83ms | 1.8× | 2.1% | PASS |
| mem_writes | `oltp_update_non_index` | 53.81ms | 85.70ms | 1.6× | 1.8% | PASS |
| mem_writes | `oltp_delete_insert` | 51.88ms | 96.41ms | 1.9× | 1.5% | PASS |
| mem_writes | `oltp_write_only` | 30.16ms | 58.18ms | 1.9× | 2.8% | PASS |
| mem_writes | `types_delete_insert` | 34.56ms | 50.79ms | 1.5× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 112.45ms | 158.68ms | 1.4× | 1.7% | PASS |
| file_reads | `oltp_point_select` | 106.40ms | 58.07ms | 0.5× | 1.3% | PASS |
| file_reads | `oltp_range_select` | 29.68ms | 24.82ms | 0.8× | 1.4% | PASS |
| file_reads | `oltp_sum_range` | 26.64ms | 23.83ms | 0.9× | 1.7% | PASS |
| file_reads | `oltp_order_range` | 4.73ms | 4.34ms | 0.9× | 1.7% | PASS |
| file_reads | `oltp_distinct_range` | 5.97ms | 5.51ms | 0.9× | 1.5% | PASS |
| file_reads | `oltp_index_scan` | 12.46ms | 8.64ms | 0.7× | 2.0% | PASS |
| file_reads | `select_random_points` | 40.34ms | 35.84ms | 0.9× | 2.6% | PASS |
| file_reads | `select_random_ranges` | 15.89ms | 11.14ms | 0.7× | 1.6% | PASS |
| file_reads | `covering_index_scan` | 15.95ms | 13.53ms | 0.8× | 1.6% | PASS |
| file_reads | `groupby_scan` | 38.30ms | 40.07ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 12.65ms | 13.48ms | 1.1× | 1.8% | PASS |
| file_reads | `index_join_scan` | 5.13ms | 7.22ms | 1.4× | 3.1% | PASS |
| file_reads | `types_table_scan` | 1.16s | 916.63ms | 0.8× | 0.6% | PASS |
| file_reads | `table_scan` | 1.39s | 1.02s | 0.7× | 0.6% | PASS |
| file_reads | `oltp_read_only` | 279.00ms | 212.58ms | 0.8× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 266.60ms | 344.55ms | 1.3× | 0.9% | PASS |
| file_writes | `oltp_insert` | 27.75ms | 40.04ms | 1.4× | 1.9% | PASS |
| file_writes | `oltp_update_index` | 106.69ms | 152.98ms | 1.4× | 1.8% | PASS |
| file_writes | `oltp_update_non_index` | 84.54ms | 95.73ms | 1.1× | 1.9% | PASS |
| file_writes | `oltp_delete_insert` | 83.02ms | 108.76ms | 1.3× | 1.5% | PASS |
| file_writes | `oltp_write_only` | 55.63ms | 69.61ms | 1.3× | 2.3% | PASS |
| file_writes | `types_delete_insert` | 52.87ms | 60.42ms | 1.1× | 1.7% | PASS |
| file_writes | `oltp_read_write` | 138.79ms | 169.27ms | 1.2× | 1.9% | PASS |
| ac_reads | `oltp_point_select` | 59.32ms | 58.53ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_range_select` | 25.02ms | 24.97ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_sum_range` | 21.63ms | 24.03ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 4.23ms | 4.35ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_distinct_range` | 5.42ms | 5.55ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_index_scan` | 7.70ms | 8.60ms | 1.1× | 1.8% | PASS |
| ac_reads | `select_random_points` | 35.51ms | 36.87ms | 1.0× | 1.9% | PASS |
| ac_reads | `select_random_ranges` | 10.83ms | 11.17ms | 1.0× | 1.0% | PASS |
| ac_reads | `covering_index_scan` | 11.09ms | 13.77ms | 1.2× | 1.5% | PASS |
| ac_reads | `groupby_scan` | 37.77ms | 40.35ms | 1.1× | 1.0% | PASS |
| ac_reads | `index_join` | 10.26ms | 13.83ms | 1.3× | 2.6% | PASS |
| ac_reads | `index_join_scan` | 4.63ms | 7.20ms | 1.6× | 2.6% | PASS |
| ac_reads | `types_table_scan` | 1.15s | 912.46ms | 0.8× | 0.6% | PASS |
| ac_reads | `table_scan` | 1.39s | 1.02s | 0.7× | 0.7% | PASS |
| ac_reads | `oltp_read_only` | 208.83ms | 213.26ms | 1.0× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.20ms | 34.30ms | 1.5× | 6.6% | PASS |
| ac_writes | `oltp_insert_ac` | 26.07ms | 52.05ms | 2.0× | 5.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.98ms | 67.34ms | 2.3× | 5.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 24.65ms | 44.51ms | 1.8× | 6.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.73ms | 55.72ms | 2.3× | 5.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.87ms | 53.31ms | 2.1× | 7.7% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.64ms | 42.50ms | 2.0× | 4.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 33.33ms | 63.96ms | 1.9× | 5.3% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 25s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 31.87ms | 38.00ms | 83.9% | 1.3% | PASS |
| `status_dirty_many_tables` | 35.86ms | 42.00ms | 85.4% | 1.0% | PASS |
| `diff_regular_working_one_table` | 30.75ms | 33.00ms | 93.2% | 0.9% | PASS |
| `diff_regular_working_many_tables` | 40.14ms | 50.00ms | 80.3% | 0.9% | PASS |
| `diff_stat_working_many_tables` | 39.95ms | 48.00ms | 83.2% | 0.8% | PASS |
| `diff_schema_working_many_tables` | 40.45ms | 48.00ms | 84.3% | 1.0% | PASS |
| `branch_list_many_branches` | 23.01ms | 25.00ms | 92.1% | 0.9% | PASS |
| `branch_create_delete` | 25.45ms | 27.00ms | 94.3% | 1.4% | PASS |
| `at_literal_deep_history` | 24.76ms | 28.00ms | 88.4% | 1.0% | PASS |
| `diff_literal_deep_history` | 24.75ms | 28.00ms | 88.4% | 1.2% | PASS |
| `history_literal_deep_history` | 25.88ms | 30.00ms | 86.3% | 0.9% | PASS |
| `checkout_branch_clean` | 32.19ms | 43.00ms | 74.9% | 1.2% | PASS |
| `merge_data_no_conflicts` | 28.02ms | 33.00ms | 84.9% | 1.1% | PASS |
| `merge_data_secondary_index` | 857.76ms | 944.00ms | 90.9% | 0.4% | PASS |
| `merge_schema_no_conflicts` | 21.76ms | 24.00ms | 90.7% | 1.2% | PASS |
| `merge_data_conflicts` | 30.81ms | 33.00ms | 93.4% | 0.7% | PASS |
| `merge_data_conflicts_with_resolve` | 31.48ms | 34.00ms | 92.6% | 1.0% | PASS |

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
| copy_fsync | candidate | 64.299 | 61.395–70.467 | 38.723 | 1555.23 | 107968301 |
| push_initial | candidate | 501.194 | 497.735–517.558 | 481.885 | 199.52 | 107956807 |
| clone_initial | candidate | 533.487 | 527.951–535.212 | 504.977 | 187.45 | 108475105 |
| push_noop | candidate | 0.653 | 0.554–0.831 | 0.344 | — | 0 |
| fetch_noop | candidate | 0.173 | 0.146–0.179 | 0.178 | — | 0 |
| push_incremental | candidate | 65.066 | 64.534–65.397 | 61.578 | 15.37 | 7909775 |
| fetch_incremental | candidate | 75.943 | 75.633–78.223 | 73.506 | 13.17 | 7910084 |
| pull_fast_forward | candidate | 78.509 | 77.903–80.933 | 75.353 | 12.74 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.37 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.33 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.79 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.79 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.79 | 10.743 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.79 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.79 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 3221.360 | 3217.073–4162.362 | 577.867 | 310.43 | 1087718066 |
| push_initial | candidate | 5988.393 | 5932.846–6799.962 | 3272.761 | 166.99 | 1079566310 |
| clone_initial | candidate | 4888.943 | 4884.923–4892.495 | 3381.495 | 204.54 | 1102407396 |
| push_noop | candidate | 0.445 | 0.417–0.450 | 0.199 | — | 0 |
| fetch_noop | candidate | 0.080 | 0.080–0.096 | 0.082 | — | 0 |
| push_incremental | candidate | 183.452 | 180.256–186.709 | 179.050 | 5.45 | 15806003 |
| fetch_incremental | candidate | 186.195 | 183.370–193.852 | 183.299 | 5.37 | 15806513 |
| pull_fast_forward | candidate | 190.136 | 187.784–193.845 | 186.917 | 5.26 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.86 | 2091.706 | 1087.622 | 263456 | 20541 |
| clone_initial | candidate | 131.63 | 2178.504 | 1133.868 | 284122 | 32259 |
| push_noop | candidate | 44.17 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.17 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.39 | 46.205 | 15.928 | 9985 | 313 |
| fetch_incremental | candidate | 50.58 | 61.785 | 15.928 | 13784 | 313 |
| pull_fast_forward | candidate | 50.59 | 61.788 | 16.978 | 13800 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
