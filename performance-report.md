# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-18 17:53 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/50331710756)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.08× | 1.7% | **PASS** |
| Writes | 1.58× | 1.7% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.85× | 1.3% | **PASS** |
| Writes | 1.17× | 3.2% | **PASS** |
| Autocommit writes | 2.03× | 8.8% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.12× | 1.0% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.06× | 3.0% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.01× | 2.8% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.12× | 1.4% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.56× | 1.1% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.65× | 1.8% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.57× | 2.8% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.55× | 1.7% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.92× | 1.1% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.90× | 1.7% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.75× | 1.4% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.83× | 1.2% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.32× | 1.8% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.36× | 2.6% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 0.97× | 19.4% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.02× | 5.4% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.06× | 1.2% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.02× | 2.2% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 0.95× | 1.8% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.03× | 1.0% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.10× | 1.4% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.09× | 1.9% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 2.21× | 62.2% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 1.75× | 26.4% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.86ms | 17.84ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_range_select` | 7.97ms | 8.53ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_sum_range` | 7.20ms | 8.13ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_order_range` | 2.04ms | 2.14ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 2.65ms | 2.85ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.79ms | 3.51ms | 1.3× | 1.2% | PASS |
| mem_reads | `select_random_points` | 10.33ms | 9.20ms | 0.9× | 1.9% | PASS |
| mem_reads | `select_random_ranges` | 3.14ms | 3.23ms | 1.0× | 0.6% | PASS |
| mem_reads | `covering_index_scan` | 4.77ms | 6.67ms | 1.4× | 0.5% | PASS |
| mem_reads | `groupby_scan` | 21.33ms | 22.52ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 4.22ms | 6.22ms | 1.5× | 1.3% | PASS |
| mem_reads | `index_join_scan` | 2.38ms | 4.17ms | 1.8× | 3.4% | PASS |
| mem_reads | `types_table_scan` | 754.72ms | 500.90ms | 0.7× | 0.2% | PASS |
| mem_reads | `table_scan` | 852.71ms | 578.96ms | 0.7× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 70.16ms | 78.57ms | 1.1× | 0.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 108.09ms | 157.23ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 9.62ms | 15.71ms | 1.6× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 33.84ms | 59.89ms | 1.8× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 22.80ms | 35.60ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 31.72ms | 48.19ms | 1.5× | 1.0% | PASS |
| mem_writes | `oltp_write_only` | 15.05ms | 27.75ms | 1.8× | 1.3% | PASS |
| mem_writes | `types_delete_insert` | 16.10ms | 19.76ms | 1.2× | 1.5% | PASS |
| mem_writes | `oltp_read_write` | 43.05ms | 64.16ms | 1.5× | 0.8% | PASS |
| file_reads | `oltp_point_select` | 37.25ms | 22.57ms | 0.6× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 10.07ms | 9.13ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 9.40ms | 8.81ms | 0.9× | 1.5% | PASS |
| file_reads | `oltp_order_range` | 2.25ms | 2.21ms | 1.0× | 1.9% | PASS |
| file_reads | `oltp_distinct_range` | 2.93ms | 2.92ms | 1.0× | 2.7% | PASS |
| file_reads | `oltp_index_scan` | 4.99ms | 4.10ms | 0.8× | 1.1% | PASS |
| file_reads | `select_random_points` | 12.88ms | 10.10ms | 0.8× | 1.0% | PASS |
| file_reads | `select_random_ranges` | 5.36ms | 3.77ms | 0.7× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 7.07ms | 7.20ms | 1.0× | 0.7% | PASS |
| file_reads | `groupby_scan` | 22.20ms | 22.53ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 5.51ms | 6.62ms | 1.2× | 1.4% | PASS |
| file_reads | `index_join_scan` | 2.66ms | 4.37ms | 1.6× | 1.7% | PASS |
| file_reads | `types_table_scan` | 757.02ms | 502.56ms | 0.7× | 0.2% | PASS |
| file_reads | `table_scan` | 854.27ms | 577.52ms | 0.7× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 101.32ms | 85.89ms | 0.8× | 0.8% | PASS |
| file_writes | `oltp_bulk_insert` | 117.50ms | 169.50ms | 1.4× | 0.9% | PASS |
| file_writes | `oltp_insert` | 12.84ms | 18.22ms | 1.4× | 1.5% | PASS |
| file_writes | `oltp_update_index` | 46.79ms | 69.62ms | 1.5× | 2.2% | PASS |
| file_writes | `oltp_update_non_index` | 33.42ms | 39.31ms | 1.2× | 2.5% | PASS |
| file_writes | `oltp_delete_insert` | 40.68ms | 52.66ms | 1.3× | 1.6% | PASS |
| file_writes | `oltp_write_only` | 24.93ms | 34.71ms | 1.4× | 1.4% | PASS |
| file_writes | `types_delete_insert` | 23.64ms | 24.65ms | 1.0× | 3.0% | PASS |
| file_writes | `oltp_read_write` | 54.88ms | 72.17ms | 1.3× | 2.0% | PASS |
| ac_reads | `oltp_point_select` | 22.54ms | 22.55ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_range_select` | 8.80ms | 9.19ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_sum_range` | 8.13ms | 8.83ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 2.11ms | 2.17ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_distinct_range` | 2.76ms | 2.88ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 3.45ms | 3.94ms | 1.1× | 3.3% | PASS |
| ac_reads | `select_random_points` | 11.33ms | 10.02ms | 0.9× | 1.9% | PASS |
| ac_reads | `select_random_ranges` | 3.94ms | 3.73ms | 0.9× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 5.57ms | 7.18ms | 1.3× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 21.62ms | 22.62ms | 1.0× | 0.9% | PASS |
| ac_reads | `index_join` | 4.84ms | 6.62ms | 1.4× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 2.54ms | 4.28ms | 1.7× | 2.0% | PASS |
| ac_reads | `types_table_scan` | 755.53ms | 501.42ms | 0.7× | 0.2% | PASS |
| ac_reads | `table_scan` | 856.96ms | 577.75ms | 0.7× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 81.08ms | 86.06ms | 1.1× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.44ms | 13.07ms | 1.5× | 1.5% | PASS |
| ac_writes | `oltp_insert_ac` | 9.50ms | 19.47ms | 2.0× | 1.4% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.24ms | 27.81ms | 2.7× | 1.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.46ms | 15.62ms | 1.8× | 1.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.20ms | 21.27ms | 2.3× | 0.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.29ms | 20.85ms | 2.2× | 1.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.26ms | 16.06ms | 1.9× | 1.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.66ms | 24.99ms | 2.1× | 1.6% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.28ms | 22.21ms | 1.0× | 2.7% | PASS |
| mem_reads | `oltp_range_select` | 11.02ms | 10.56ms | 1.0× | 6.0% | PASS |
| mem_reads | `oltp_sum_range` | 11.09ms | 9.80ms | 0.9× | 6.4% | PASS |
| mem_reads | `oltp_order_range` | 2.21ms | 2.28ms | 1.0× | 3.3% | PASS |
| mem_reads | `oltp_distinct_range` | 2.88ms | 3.03ms | 1.1× | 3.0% | PASS |
| mem_reads | `oltp_index_scan` | 2.62ms | 3.80ms | 1.5× | 3.0% | PASS |
| mem_reads | `select_random_points` | 15.55ms | 14.71ms | 0.9× | 5.1% | PASS |
| mem_reads | `select_random_ranges` | 4.35ms | 4.05ms | 0.9× | 5.9% | PASS |
| mem_reads | `covering_index_scan` | 4.79ms | 6.74ms | 1.4× | 0.5% | PASS |
| mem_reads | `groupby_scan` | 23.51ms | 24.01ms | 1.0× | 0.5% | PASS |
| mem_reads | `index_join` | 8.94ms | 6.88ms | 0.8× | 2.1% | PASS |
| mem_reads | `index_join_scan` | 2.48ms | 4.97ms | 2.0× | 4.3% | PASS |
| mem_reads | `types_table_scan` | 765.07ms | 577.26ms | 0.8× | 0.5% | PASS |
| mem_reads | `table_scan` | 874.33ms | 645.67ms | 0.7× | 1.8% | PASS |
| mem_reads | `oltp_read_only` | 89.33ms | 92.20ms | 1.0× | 1.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 144.26ms | 191.74ms | 1.3× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 11.50ms | 22.93ms | 2.0× | 1.9% | PASS |
| mem_writes | `oltp_update_index` | 47.99ms | 95.27ms | 2.0× | 1.1% | PASS |
| mem_writes | `oltp_update_non_index` | 32.67ms | 54.40ms | 1.7× | 2.0% | PASS |
| mem_writes | `oltp_delete_insert` | 36.38ms | 63.49ms | 1.7× | 1.9% | PASS |
| mem_writes | `oltp_write_only` | 19.36ms | 37.20ms | 1.9× | 1.8% | PASS |
| mem_writes | `types_delete_insert` | 26.79ms | 31.92ms | 1.2× | 1.8% | PASS |
| mem_writes | `oltp_read_write` | 76.25ms | 101.70ms | 1.3× | 4.7% | PASS |
| file_reads | `oltp_point_select` | 46.46ms | 29.55ms | 0.6× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 14.23ms | 12.02ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 14.50ms | 11.53ms | 0.8× | 3.3% | PASS |
| file_reads | `oltp_order_range` | 2.65ms | 2.46ms | 0.9× | 1.7% | PASS |
| file_reads | `oltp_distinct_range` | 3.36ms | 3.18ms | 0.9× | 1.8% | PASS |
| file_reads | `oltp_index_scan` | 5.02ms | 4.62ms | 0.9× | 2.2% | PASS |
| file_reads | `select_random_points` | 19.96ms | 16.45ms | 0.8× | 3.0% | PASS |
| file_reads | `select_random_ranges` | 6.98ms | 4.96ms | 0.7× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 7.11ms | 7.53ms | 1.1× | 1.1% | PASS |
| file_reads | `groupby_scan` | 23.77ms | 24.33ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 10.41ms | 7.54ms | 0.7× | 2.5% | PASS |
| file_reads | `index_join_scan` | 3.10ms | 5.49ms | 1.8× | 4.7% | PASS |
| file_reads | `types_table_scan` | 778.20ms | 582.28ms | 0.7× | 0.7% | PASS |
| file_reads | `table_scan` | 875.49ms | 653.52ms | 0.7× | 1.8% | PASS |
| file_reads | `oltp_read_only` | 124.28ms | 101.90ms | 0.8× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 162.51ms | 208.01ms | 1.3× | 1.2% | PASS |
| file_writes | `oltp_insert` | 15.26ms | 27.44ms | 1.8× | 3.0% | PASS |
| file_writes | `oltp_update_index` | 62.52ms | 100.03ms | 1.6× | 2.2% | PASS |
| file_writes | `oltp_update_non_index` | 46.95ms | 63.13ms | 1.3× | 2.4% | PASS |
| file_writes | `oltp_delete_insert` | 55.46ms | 74.17ms | 1.3× | 3.3% | PASS |
| file_writes | `oltp_write_only` | 34.11ms | 47.83ms | 1.4× | 2.5% | PASS |
| file_writes | `types_delete_insert` | 43.57ms | 39.73ms | 0.9× | 2.7% | PASS |
| file_writes | `oltp_read_write` | 94.28ms | 110.52ms | 1.2× | 3.9% | PASS |
| ac_reads | `oltp_point_select` | 32.15ms | 29.60ms | 0.9× | 0.6% | PASS |
| ac_reads | `oltp_range_select` | 11.88ms | 11.59ms | 1.0× | 4.9% | PASS |
| ac_reads | `oltp_sum_range` | 11.62ms | 10.76ms | 0.9× | 3.9% | PASS |
| ac_reads | `oltp_order_range` | 2.40ms | 2.40ms | 1.0× | 2.8% | PASS |
| ac_reads | `oltp_distinct_range` | 3.15ms | 3.13ms | 1.0× | 1.8% | PASS |
| ac_reads | `oltp_index_scan` | 3.51ms | 4.59ms | 1.3× | 2.5% | PASS |
| ac_reads | `select_random_points` | 17.64ms | 16.46ms | 0.9× | 3.2% | PASS |
| ac_reads | `select_random_ranges` | 5.60ms | 4.86ms | 0.9× | 2.2% | PASS |
| ac_reads | `covering_index_scan` | 5.58ms | 7.36ms | 1.3× | 1.0% | PASS |
| ac_reads | `groupby_scan` | 23.74ms | 24.46ms | 1.0× | 0.6% | PASS |
| ac_reads | `index_join` | 9.87ms | 7.55ms | 0.8× | 2.3% | PASS |
| ac_reads | `index_join_scan` | 3.05ms | 5.64ms | 1.8× | 4.6% | PASS |
| ac_reads | `types_table_scan` | 781.51ms | 581.75ms | 0.7× | 0.9% | PASS |
| ac_reads | `table_scan` | 900.86ms | 652.28ms | 0.7× | 1.5% | PASS |
| ac_reads | `oltp_read_only` | 104.07ms | 101.75ms | 1.0× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.70ms | 13.52ms | 1.4× | 3.0% | PASS |
| ac_writes | `oltp_insert_ac` | 10.50ms | 19.29ms | 1.8× | 1.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.85ms | 31.62ms | 2.9× | 1.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.21ms | 17.13ms | 1.9× | 2.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.38ms | 25.90ms | 2.5× | 2.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.11ms | 23.12ms | 2.3× | 1.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.56ms | 17.36ms | 1.8× | 2.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.90ms | 29.29ms | 2.1× | 1.7% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 30.43ms | 29.12ms | 1.0× | 2.8% | PASS |
| mem_reads | `oltp_range_select` | 15.16ms | 12.54ms | 0.8× | 3.0% | PASS |
| mem_reads | `oltp_sum_range` | 13.93ms | 11.89ms | 0.9× | 2.9% | PASS |
| mem_reads | `oltp_order_range` | 2.95ms | 2.82ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_distinct_range` | 3.80ms | 3.67ms | 1.0× | 2.6% | PASS |
| mem_reads | `oltp_index_scan` | 3.50ms | 5.33ms | 1.5× | 3.2% | PASS |
| mem_reads | `select_random_points` | 23.42ms | 17.39ms | 0.7× | 5.5% | PASS |
| mem_reads | `select_random_ranges` | 5.92ms | 5.12ms | 0.9× | 2.2% | PASS |
| mem_reads | `covering_index_scan` | 6.29ms | 8.62ms | 1.4× | 3.1% | PASS |
| mem_reads | `groupby_scan` | 30.56ms | 30.23ms | 1.0× | 1.6% | PASS |
| mem_reads | `index_join` | 10.04ms | 8.56ms | 0.9× | 3.3% | PASS |
| mem_reads | `index_join_scan` | 3.39ms | 5.66ms | 1.7× | 4.5% | PASS |
| mem_reads | `types_table_scan` | 1.04s | 833.90ms | 0.8× | 1.3% | PASS |
| mem_reads | `table_scan` | 1.11s | 874.48ms | 0.8× | 1.7% | PASS |
| mem_reads | `oltp_read_only` | 121.51ms | 113.25ms | 0.9× | 2.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 189.28ms | 257.84ms | 1.4× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 15.27ms | 31.01ms | 2.0× | 2.0% | PASS |
| mem_writes | `oltp_update_index` | 60.05ms | 110.16ms | 1.8× | 3.8% | PASS |
| mem_writes | `oltp_update_non_index` | 45.58ms | 65.93ms | 1.4× | 3.0% | PASS |
| mem_writes | `oltp_delete_insert` | 48.75ms | 81.08ms | 1.7× | 2.9% | PASS |
| mem_writes | `oltp_write_only` | 25.85ms | 47.57ms | 1.8× | 2.7% | PASS |
| mem_writes | `types_delete_insert` | 34.27ms | 38.90ms | 1.1× | 2.6% | PASS |
| mem_writes | `oltp_read_write` | 84.89ms | 104.84ms | 1.2× | 3.4% | PASS |
| file_reads | `oltp_point_select` | 100.21ms | 45.25ms | 0.5× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 21.75ms | 14.12ms | 0.6× | 1.5% | PASS |
| file_reads | `oltp_sum_range` | 20.19ms | 13.35ms | 0.7× | 2.1% | PASS |
| file_reads | `oltp_order_range` | 3.68ms | 3.01ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 4.51ms | 3.82ms | 0.8× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 10.66ms | 6.90ms | 0.6× | 0.8% | PASS |
| file_reads | `select_random_points` | 26.12ms | 18.08ms | 0.7× | 1.8% | PASS |
| file_reads | `select_random_ranges` | 12.87ms | 6.66ms | 0.5× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 13.55ms | 10.08ms | 0.7× | 1.4% | PASS |
| file_reads | `groupby_scan` | 30.25ms | 29.51ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 13.52ms | 9.49ms | 0.7× | 1.8% | PASS |
| file_reads | `index_join_scan` | 4.11ms | 5.61ms | 1.4× | 3.0% | PASS |
| file_reads | `types_table_scan` | 936.35ms | 766.94ms | 0.8× | 2.8% | PASS |
| file_reads | `table_scan` | 1.07s | 844.87ms | 0.8× | 3.0% | PASS |
| file_reads | `oltp_read_only` | 220.51ms | 133.59ms | 0.6× | 1.4% | PASS |
| file_writes | `oltp_bulk_insert` | 307.91ms | 352.22ms | 1.1× | 19.1% | PASS |
| file_writes | `oltp_insert` | 79.31ms | 62.43ms | 0.8× | 56.8% | PASS |
| file_writes | `oltp_update_index` | 178.80ms | 195.22ms | 1.1× | 9.0% | PASS |
| file_writes | `oltp_update_non_index` | 160.57ms | 138.65ms | 0.9× | 22.3% | PASS |
| file_writes | `oltp_delete_insert` | 184.90ms | 149.50ms | 0.8× | 17.1% | PASS |
| file_writes | `oltp_write_only` | 134.97ms | 108.55ms | 0.8× | 19.8% | PASS |
| file_writes | `types_delete_insert` | 127.28ms | 92.89ms | 0.7× | 19.6% | PASS |
| file_writes | `oltp_read_write` | 188.74ms | 169.61ms | 0.9× | 13.8% | PASS |
| ac_reads | `oltp_point_select` | 53.07ms | 45.44ms | 0.9× | 1.8% | PASS |
| ac_reads | `oltp_range_select` | 17.54ms | 14.35ms | 0.8× | 2.1% | PASS |
| ac_reads | `oltp_sum_range` | 15.79ms | 13.43ms | 0.9× | 2.6% | PASS |
| ac_reads | `oltp_order_range` | 3.23ms | 3.00ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_distinct_range` | 4.03ms | 3.83ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 6.02ms | 6.89ms | 1.1× | 1.6% | PASS |
| ac_reads | `select_random_points` | 21.10ms | 17.93ms | 0.8× | 3.8% | PASS |
| ac_reads | `select_random_ranges` | 8.20ms | 6.67ms | 0.8× | 1.7% | PASS |
| ac_reads | `covering_index_scan` | 8.89ms | 10.06ms | 1.1× | 1.1% | PASS |
| ac_reads | `groupby_scan` | 29.80ms | 29.53ms | 1.0× | 1.1% | PASS |
| ac_reads | `index_join` | 11.09ms | 9.40ms | 0.8× | 2.2% | PASS |
| ac_reads | `index_join_scan` | 3.68ms | 5.63ms | 1.5× | 1.9% | PASS |
| ac_reads | `types_table_scan` | 952.76ms | 772.10ms | 0.8× | 3.4% | PASS |
| ac_reads | `table_scan` | 1.07s | 849.63ms | 0.8× | 2.8% | PASS |
| ac_reads | `oltp_read_only` | 158.30ms | 137.16ms | 0.9× | 1.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 25.14ms | 45.61ms | 1.8× | 68.4% | PASS |
| ac_writes | `oltp_insert_ac` | 38.84ms | 83.82ms | 2.2× | 57.4% | PASS |
| ac_writes | `oltp_update_index_ac` | 36.16ms | 136.85ms | 3.8× (paired 3.1×) | 70.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.43ms | 49.01ms | 2.2× | 46.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.36ms | 67.06ms | 2.5× | 30.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 43.04ms | 91.86ms | 2.1× | 62.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 46.73ms | 89.49ms | 1.9× | 74.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 69.99ms | 142.25ms | 2.0× | 62.4% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.59ms | 29.49ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_range_select` | 16.59ms | 17.24ms | 1.0× | 2.3% | PASS |
| mem_reads | `oltp_sum_range` | 14.36ms | 16.22ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 3.02ms | 3.17ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.87ms | 4.05ms | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_index_scan` | 3.72ms | 4.79ms | 1.3× | 2.2% | PASS |
| mem_reads | `select_random_points` | 21.98ms | 22.19ms | 1.0× | 1.6% | PASS |
| mem_reads | `select_random_ranges` | 6.05ms | 6.47ms | 1.1× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 5.94ms | 7.98ms | 1.3× | 1.7% | PASS |
| mem_reads | `groupby_scan` | 30.48ms | 32.74ms | 1.1× | 0.8% | PASS |
| mem_reads | `index_join` | 6.22ms | 8.29ms | 1.3× | 1.5% | PASS |
| mem_reads | `index_join_scan` | 3.35ms | 5.24ms | 1.6× | 3.1% | PASS |
| mem_reads | `types_table_scan` | 864.49ms | 718.89ms | 0.8× | 1.0% | PASS |
| mem_reads | `table_scan` | 1.03s | 794.46ms | 0.8× | 1.1% | PASS |
| mem_reads | `oltp_read_only` | 121.58ms | 130.13ms | 1.1× | 1.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 194.72ms | 246.20ms | 1.3× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 15.21ms | 26.62ms | 1.7× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 56.24ms | 94.20ms | 1.7× | 2.1% | PASS |
| mem_writes | `oltp_update_non_index` | 43.23ms | 61.84ms | 1.4× | 1.7% | PASS |
| mem_writes | `oltp_delete_insert` | 41.08ms | 70.15ms | 1.7× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 22.95ms | 41.95ms | 1.8× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 27.15ms | 35.58ms | 1.3× | 2.1% | PASS |
| mem_writes | `oltp_read_write` | 80.31ms | 111.02ms | 1.4× | 2.0% | PASS |
| file_reads | `oltp_point_select` | 97.41ms | 46.46ms | 0.5× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 23.79ms | 18.96ms | 0.8× | 1.5% | PASS |
| file_reads | `oltp_sum_range` | 21.92ms | 18.16ms | 0.8× | 1.5% | PASS |
| file_reads | `oltp_order_range` | 3.83ms | 3.44ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_distinct_range` | 4.71ms | 4.32ms | 0.9× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 11.00ms | 6.90ms | 0.6× | 1.2% | PASS |
| file_reads | `select_random_points` | 29.80ms | 24.23ms | 0.8× | 1.7% | PASS |
| file_reads | `select_random_ranges` | 13.29ms | 8.40ms | 0.6× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 13.43ms | 10.03ms | 0.7× | 1.3% | PASS |
| file_reads | `groupby_scan` | 31.14ms | 32.97ms | 1.1× | 0.9% | PASS |
| file_reads | `index_join` | 10.27ms | 9.98ms | 1.0× | 1.5% | PASS |
| file_reads | `index_join_scan` | 4.10ms | 5.41ms | 1.3× | 1.8% | PASS |
| file_reads | `types_table_scan` | 868.53ms | 719.93ms | 0.8× | 0.8% | PASS |
| file_reads | `table_scan` | 1.03s | 795.88ms | 0.8× | 1.5% | PASS |
| file_reads | `oltp_read_only` | 223.86ms | 154.65ms | 0.7× | 1.0% | PASS |
| file_writes | `oltp_bulk_insert` | 250.37ms | 293.04ms | 1.2× | 5.8% | PASS |
| file_writes | `oltp_insert` | 27.60ms | 38.38ms | 1.4× | 11.6% | PASS |
| file_writes | `oltp_update_index` | 159.40ms | 153.75ms | 1.0× | 6.4% | PASS |
| file_writes | `oltp_update_non_index` | 131.87ms | 103.67ms | 0.8× | 4.7% | PASS |
| file_writes | `oltp_delete_insert` | 131.82ms | 120.28ms | 0.9× | 2.7% | PASS |
| file_writes | `oltp_write_only` | 91.08ms | 88.77ms | 1.0× | 5.0% | PASS |
| file_writes | `types_delete_insert` | 80.42ms | 70.07ms | 0.9× | 1.6% | PASS |
| file_writes | `oltp_read_write` | 150.87ms | 157.84ms | 1.0× | 6.3% | PASS |
| ac_reads | `oltp_point_select` | 50.14ms | 46.31ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_range_select` | 18.97ms | 18.95ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_sum_range` | 17.16ms | 18.07ms | 1.1× | 0.8% | PASS |
| ac_reads | `oltp_order_range` | 3.44ms | 3.43ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 4.28ms | 4.30ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 6.52ms | 6.88ms | 1.1× | 1.1% | PASS |
| ac_reads | `select_random_points` | 24.88ms | 24.12ms | 1.0× | 1.1% | PASS |
| ac_reads | `select_random_ranges` | 8.62ms | 8.40ms | 1.0× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 8.82ms | 10.05ms | 1.1× | 1.0% | PASS |
| ac_reads | `groupby_scan` | 30.66ms | 32.90ms | 1.1× | 0.9% | PASS |
| ac_reads | `index_join` | 8.01ms | 9.88ms | 1.2× | 0.9% | PASS |
| ac_reads | `index_join_scan` | 3.71ms | 5.44ms | 1.5× | 1.9% | PASS |
| ac_reads | `types_table_scan` | 879.47ms | 722.31ms | 0.8× | 0.9% | PASS |
| ac_reads | `table_scan` | 1.08s | 797.79ms | 0.7× | 2.4% | PASS |
| ac_reads | `oltp_read_only` | 154.49ms | 153.76ms | 1.0× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.95ms | 31.13ms | 1.3× | 44.9% | PASS |
| ac_writes | `oltp_insert_ac` | 25.18ms | 45.95ms | 1.8× | 24.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.06ms | 60.51ms | 2.2× | 31.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.32ms | 35.52ms | 1.5× | 27.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.36ms | 45.76ms | 1.9× | 20.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.55ms | 44.29ms | 1.8× | 14.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 26.34ms | 49.67ms | 1.9× | 57.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.02ms | 53.14ms | 1.7× | 24.1% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 46s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 21.68ms | 38.00ms | 57.0% | 1.5% | PASS |
| `status_dirty_many_tables` | 24.50ms | 42.00ms | 58.3% | 1.2% | PASS |
| `diff_regular_working_one_table` | 20.88ms | 33.00ms | 63.3% | 1.0% | PASS |
| `diff_regular_working_many_tables` | 27.04ms | 50.00ms | 54.1% | 1.5% | PASS |
| `diff_stat_working_many_tables` | 27.76ms | 48.00ms | 57.8% | 0.8% | PASS |
| `diff_schema_working_many_tables` | 27.77ms | 48.00ms | 57.9% | 0.8% | PASS |
| `branch_list_many_branches` | 14.89ms | 25.00ms | 59.6% | 0.5% | PASS |
| `branch_create_delete` | 16.21ms | 27.00ms | 60.0% | 1.1% | PASS |
| `at_literal_deep_history` | 16.16ms | 28.00ms | 57.7% | 1.2% | PASS |
| `diff_literal_deep_history` | 16.07ms | 28.00ms | 57.4% | 1.3% | PASS |
| `history_literal_deep_history` | 16.67ms | 30.00ms | 55.6% | 1.3% | PASS |
| `checkout_branch_clean` | 21.44ms | 43.00ms | 49.9% | 0.8% | PASS |
| `merge_data_no_conflicts` | 17.78ms | 33.00ms | 53.9% | 0.9% | PASS |
| `merge_data_secondary_index` | 609.84ms | 944.00ms | 64.6% | 0.8% | PASS |
| `merge_schema_no_conflicts` | 14.86ms | 24.00ms | 61.9% | 1.6% | PASS |
| `merge_data_conflicts` | 20.20ms | 33.00ms | 61.2% | 0.6% | PASS |
| `merge_data_conflicts_with_resolve` | 20.97ms | 34.00ms | 61.7% | 0.8% | PASS |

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
| copy_fsync | candidate | 48.813 | 47.831–60.921 | 44.677 | 2048.63 | 107968301 |
| push_initial | candidate | 308.648 | 301.022–310.962 | 305.868 | 323.99 | 107956807 |
| clone_initial | candidate | 343.462 | 340.550–345.472 | 332.387 | 291.15 | 108475105 |
| push_noop | candidate | 0.383 | 0.310–0.411 | 0.198 | — | 0 |
| fetch_noop | candidate | 0.085 | 0.080–0.088 | 0.086 | — | 0 |
| push_incremental | candidate | 41.835 | 41.450–43.260 | 40.655 | 23.90 | 7909775 |
| fetch_incremental | candidate | 49.287 | 48.516–49.892 | 48.293 | 20.29 | 7910084 |
| pull_fast_forward | candidate | 50.023 | 49.364–50.742 | 48.533 | 19.99 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.56 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.45 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.71 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.71 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.71 | 10.741 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.71 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.71 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 6118.423 | 6047.886–10086.680 | 396.504 | 163.44 | 1087718066 |
| push_initial | candidate | 8719.656 | 8712.098–8837.428 | 4460.749 | 114.68 | 1079566310 |
| clone_initial | candidate | 8941.145 | 8940.970–8974.756 | 4629.354 | 111.84 | 1102407396 |
| push_noop | candidate | 1.069 | 1.038–1.196 | 0.393 | — | 0 |
| fetch_noop | candidate | 0.118 | 0.104–0.119 | 0.120 | — | 0 |
| push_incremental | candidate | 317.003 | 316.223–317.675 | 253.410 | 3.15 | 15806003 |
| fetch_incremental | candidate | 355.449 | 330.370–367.288 | 268.227 | 2.81 | 15806513 |
| pull_fast_forward | candidate | 332.070 | 313.817–344.250 | 253.397 | 3.01 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.71 | 2091.956 | 1087.622 | 263517 | 20541 |
| clone_initial | candidate | 131.79 | 2178.754 | 1133.868 | 284183 | 32259 |
| push_noop | candidate | 44.35 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.35 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.32 | 46.534 | 15.928 | 10065 | 313 |
| fetch_incremental | candidate | 50.61 | 62.114 | 15.928 | 13864 | 313 |
| pull_fast_forward | candidate | 50.56 | 62.117 | 16.978 | 13880 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
