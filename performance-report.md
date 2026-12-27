# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-27 18:40 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/52137714898)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.09× | 1.4% | **PASS** |
| Writes | 1.62× | 1.5% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.85× | 1.3% | **PASS** |
| Writes | 1.10× | 3.2% | **PASS** |
| Autocommit writes | 2.04× | 3.5% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.13× | 1.0% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.06× | 1.0% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.04× | 1.7% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.13× | 2.5% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.59× | 1.0% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.66× | 1.2% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.63× | 1.8% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.59× | 2.1% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.93× | 1.1% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.91× | 0.9% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.76× | 1.1% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.81× | 2.1% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.03× | 3.8% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.38× | 1.7% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.00× | 10.5% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 0.97× | 2.9% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.07× | 1.2% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.02× | 1.2% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 0.95× | 1.1% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.03× | 2.8% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 1.50× | 3.3% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.08× | 1.7% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 2.38× | 45.9% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.20× | 3.9% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 18.25ms | 20.29ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_range_select` | 8.59ms | 9.76ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_sum_range` | 7.70ms | 8.86ms | 1.2× | 1.2% | PASS |
| mem_reads | `oltp_order_range` | 2.20ms | 2.37ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 2.95ms | 3.24ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_index_scan` | 3.06ms | 3.76ms | 1.2× | 1.1% | PASS |
| mem_reads | `select_random_points` | 10.76ms | 9.56ms | 0.9× | 1.1% | PASS |
| mem_reads | `select_random_ranges` | 3.45ms | 3.50ms | 1.0× | 0.9% | PASS |
| mem_reads | `covering_index_scan` | 5.47ms | 7.66ms | 1.4× | 0.9% | PASS |
| mem_reads | `groupby_scan` | 25.63ms | 26.23ms | 1.0× | 0.6% | PASS |
| mem_reads | `index_join` | 4.44ms | 6.56ms | 1.5× | 0.8% | PASS |
| mem_reads | `index_join_scan` | 2.45ms | 4.31ms | 1.8× | 1.3% | PASS |
| mem_reads | `types_table_scan` | 827.49ms | 583.60ms | 0.7× | 0.3% | PASS |
| mem_reads | `table_scan` | 932.59ms | 665.76ms | 0.7× | 0.4% | PASS |
| mem_reads | `oltp_read_only` | 81.17ms | 91.81ms | 1.1× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 122.56ms | 184.63ms | 1.5× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 10.96ms | 18.04ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 37.87ms | 67.42ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 25.33ms | 39.83ms | 1.6× | 1.4% | PASS |
| mem_writes | `oltp_delete_insert` | 33.87ms | 52.65ms | 1.6× | 1.0% | PASS |
| mem_writes | `oltp_write_only` | 16.41ms | 31.21ms | 1.9× | 1.2% | PASS |
| mem_writes | `types_delete_insert` | 18.01ms | 22.90ms | 1.3× | 1.7% | PASS |
| mem_writes | `oltp_read_write` | 48.88ms | 73.77ms | 1.5× | 0.8% | PASS |
| file_reads | `oltp_point_select` | 42.94ms | 25.97ms | 0.6× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 11.31ms | 10.65ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 10.38ms | 9.67ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_order_range` | 2.58ms | 2.57ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 3.35ms | 3.43ms | 1.0× | 1.6% | PASS |
| file_reads | `oltp_index_scan` | 5.79ms | 4.70ms | 0.8× | 1.5% | PASS |
| file_reads | `select_random_points` | 13.81ms | 10.63ms | 0.8× | 1.0% | PASS |
| file_reads | `select_random_ranges` | 6.13ms | 4.26ms | 0.7× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 8.24ms | 8.53ms | 1.0× | 1.0% | PASS |
| file_reads | `groupby_scan` | 26.02ms | 26.46ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 6.03ms | 7.20ms | 1.2× | 1.1% | PASS |
| file_reads | `index_join_scan` | 2.85ms | 4.59ms | 1.6× | 1.5% | PASS |
| file_reads | `types_table_scan` | 830.15ms | 585.64ms | 0.7× | 0.6% | PASS |
| file_reads | `table_scan` | 935.47ms | 666.04ms | 0.7× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 117.76ms | 100.17ms | 0.9× | 1.0% | PASS |
| file_writes | `oltp_bulk_insert` | 161.09ms | 235.32ms | 1.5× | 1.5% | PASS |
| file_writes | `oltp_insert` | 19.96ms | 28.18ms | 1.4× | 1.5% | PASS |
| file_writes | `oltp_update_index` | 121.58ms | 122.80ms | 1.0× | 2.7% | PASS |
| file_writes | `oltp_update_non_index` | 98.05ms | 79.80ms | 0.8× | 4.4% | PASS |
| file_writes | `oltp_delete_insert` | 101.42ms | 97.71ms | 1.0× | 4.6% | PASS |
| file_writes | `oltp_write_only` | 81.00ms | 68.28ms | 0.8× | 6.5% | PASS |
| file_writes | `types_delete_insert` | 60.71ms | 46.56ms | 0.8× | 6.9% | PASS |
| file_writes | `oltp_read_write` | 111.61ms | 110.22ms | 1.0× | 3.2% | PASS |
| ac_reads | `oltp_point_select` | 26.34ms | 25.93ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 9.76ms | 10.65ms | 1.1× | 1.2% | PASS |
| ac_reads | `oltp_sum_range` | 9.14ms | 9.63ms | 1.1× | 2.0% | PASS |
| ac_reads | `oltp_order_range` | 2.44ms | 2.58ms | 1.1× | 1.4% | PASS |
| ac_reads | `oltp_distinct_range` | 3.20ms | 3.45ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 4.21ms | 4.69ms | 1.1× | 2.0% | PASS |
| ac_reads | `select_random_points` | 12.28ms | 10.57ms | 0.9× | 1.2% | PASS |
| ac_reads | `select_random_ranges` | 4.53ms | 4.25ms | 0.9× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 6.55ms | 8.54ms | 1.3× | 1.1% | PASS |
| ac_reads | `groupby_scan` | 25.68ms | 26.38ms | 1.0× | 0.9% | PASS |
| ac_reads | `index_join` | 5.27ms | 7.08ms | 1.3× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 2.73ms | 4.57ms | 1.7× | 2.2% | PASS |
| ac_reads | `types_table_scan` | 830.53ms | 586.87ms | 0.7× | 0.4% | PASS |
| ac_reads | `table_scan` | 932.90ms | 664.93ms | 0.7× | 0.4% | PASS |
| ac_reads | `oltp_read_only` | 92.43ms | 99.37ms | 1.1× | 0.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.49ms | 28.57ms | 1.2× | 3.5% | PASS |
| ac_writes | `oltp_insert_ac` | 25.19ms | 36.45ms | 1.4× | 3.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.66ms | 49.85ms | 1.9× | 3.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.82ms | 32.42ms | 1.4× | 3.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.04ms | 39.59ms | 1.6× | 3.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.88ms | 38.72ms | 1.6× | 3.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.93ms | 32.97ms | 1.4× | 3.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.81ms | 43.18ms | 1.6× | 3.5% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.16ms | 24.55ms | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_range_select` | 12.20ms | 11.36ms | 0.9× | 1.0% | PASS |
| mem_reads | `oltp_sum_range` | 12.15ms | 10.81ms | 0.9× | 0.8% | PASS |
| mem_reads | `oltp_order_range` | 2.49ms | 2.45ms | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_distinct_range` | 3.16ms | 3.19ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.90ms | 4.62ms | 1.6× | 1.4% | PASS |
| mem_reads | `select_random_points` | 18.37ms | 16.79ms | 0.9× | 0.9% | PASS |
| mem_reads | `select_random_ranges` | 4.91ms | 4.50ms | 0.9× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 4.83ms | 7.08ms | 1.5× | 0.8% | PASS |
| mem_reads | `groupby_scan` | 24.00ms | 24.53ms | 1.0× | 0.5% | PASS |
| mem_reads | `index_join` | 9.51ms | 7.54ms | 0.8× | 1.5% | PASS |
| mem_reads | `index_join_scan` | 2.80ms | 5.39ms | 1.9× | 1.5% | PASS |
| mem_reads | `types_table_scan` | 780.72ms | 583.35ms | 0.7× | 0.5% | PASS |
| mem_reads | `table_scan` | 869.82ms | 652.24ms | 0.7× | 1.3% | PASS |
| mem_reads | `oltp_read_only` | 97.22ms | 97.78ms | 1.0× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 147.97ms | 199.16ms | 1.3× | 0.3% | PASS |
| mem_writes | `oltp_insert` | 11.65ms | 23.78ms | 2.0× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 47.57ms | 95.08ms | 2.0× | 1.7% | PASS |
| mem_writes | `oltp_update_non_index` | 33.99ms | 55.49ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_delete_insert` | 38.71ms | 67.00ms | 1.7× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 19.76ms | 38.16ms | 1.9× | 1.6% | PASS |
| mem_writes | `types_delete_insert` | 27.71ms | 33.47ms | 1.2× | 1.5% | PASS |
| mem_writes | `oltp_read_write` | 67.54ms | 93.84ms | 1.4× | 1.2% | PASS |
| file_reads | `oltp_point_select` | 47.46ms | 30.17ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 14.58ms | 12.21ms | 0.8× | 1.5% | PASS |
| file_reads | `oltp_sum_range` | 14.22ms | 11.55ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 2.75ms | 2.56ms | 0.9× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 3.38ms | 3.28ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 5.11ms | 5.10ms | 1.0× | 1.4% | PASS |
| file_reads | `select_random_points` | 20.61ms | 17.34ms | 0.8× | 0.9% | PASS |
| file_reads | `select_random_ranges` | 7.01ms | 5.00ms | 0.7× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 7.11ms | 7.70ms | 1.1× | 0.5% | PASS |
| file_reads | `groupby_scan` | 23.92ms | 24.49ms | 1.0× | 0.4% | PASS |
| file_reads | `index_join` | 10.66ms | 7.89ms | 0.7× | 1.5% | PASS |
| file_reads | `index_join_scan` | 3.07ms | 5.43ms | 1.8× | 2.7% | PASS |
| file_reads | `types_table_scan` | 779.74ms | 583.21ms | 0.7× | 0.7% | PASS |
| file_reads | `table_scan` | 899.51ms | 651.70ms | 0.7× | 0.8% | PASS |
| file_reads | `oltp_read_only` | 128.19ms | 103.62ms | 0.8× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 162.18ms | 211.03ms | 1.3× | 0.9% | PASS |
| file_writes | `oltp_insert` | 15.34ms | 28.20ms | 1.8× | 1.6% | PASS |
| file_writes | `oltp_update_index` | 66.61ms | 109.69ms | 1.6× | 2.0% | PASS |
| file_writes | `oltp_update_non_index` | 51.85ms | 68.22ms | 1.3× | 2.1% | PASS |
| file_writes | `oltp_delete_insert` | 59.92ms | 81.66ms | 1.4× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 35.83ms | 49.89ms | 1.4× | 1.4% | PASS |
| file_writes | `types_delete_insert` | 44.64ms | 41.90ms | 0.9× | 2.1% | PASS |
| file_writes | `oltp_read_write` | 84.05ms | 103.45ms | 1.2× | 1.4% | PASS |
| ac_reads | `oltp_point_select` | 32.66ms | 29.87ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 13.25ms | 12.13ms | 0.9× | 1.8% | PASS |
| ac_reads | `oltp_sum_range` | 13.36ms | 11.62ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_order_range` | 2.63ms | 2.55ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 3.29ms | 3.25ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 3.71ms | 5.11ms | 1.4× | 1.5% | PASS |
| ac_reads | `select_random_points` | 19.63ms | 17.51ms | 0.9× | 1.9% | PASS |
| ac_reads | `select_random_ranges` | 5.92ms | 5.10ms | 0.9× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 5.69ms | 7.75ms | 1.4× | 0.4% | PASS |
| ac_reads | `groupby_scan` | 24.08ms | 24.70ms | 1.0× | 0.3% | PASS |
| ac_reads | `index_join` | 10.42ms | 8.23ms | 0.8× | 2.0% | PASS |
| ac_reads | `index_join_scan` | 3.00ms | 5.55ms | 1.9× | 2.7% | PASS |
| ac_reads | `types_table_scan` | 774.85ms | 581.70ms | 0.8× | 0.8% | PASS |
| ac_reads | `table_scan` | 874.57ms | 651.84ms | 0.7× | 1.2% | PASS |
| ac_reads | `oltp_read_only` | 104.76ms | 102.38ms | 1.0× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.34ms | 13.01ms | 1.4× | 1.3% | PASS |
| ac_writes | `oltp_insert_ac` | 10.47ms | 18.90ms | 1.8× | 1.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.81ms | 31.71ms | 2.9× | 2.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.11ms | 16.72ms | 1.8× | 1.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.35ms | 25.73ms | 2.5× | 1.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.30ms | 24.14ms | 2.3× | 2.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.55ms | 17.39ms | 1.8× | 2.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.98ms | 29.22ms | 2.1× | 1.6% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.99ms | 28.66ms | 1.0× | 2.3% | PASS |
| mem_reads | `oltp_range_select` | 13.72ms | 12.11ms | 0.9× | 2.3% | PASS |
| mem_reads | `oltp_sum_range` | 12.41ms | 11.45ms | 0.9× | 2.9% | PASS |
| mem_reads | `oltp_order_range` | 2.78ms | 2.74ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_distinct_range` | 3.63ms | 3.56ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 3.27ms | 5.00ms | 1.5× | 1.5% | PASS |
| mem_reads | `select_random_points` | 18.00ms | 15.88ms | 0.9× | 2.9% | PASS |
| mem_reads | `select_random_ranges` | 5.47ms | 4.94ms | 0.9× | 1.7% | PASS |
| mem_reads | `covering_index_scan` | 6.03ms | 8.19ms | 1.4× | 1.4% | PASS |
| mem_reads | `groupby_scan` | 29.14ms | 28.89ms | 1.0× | 1.0% | PASS |
| mem_reads | `index_join` | 9.04ms | 7.96ms | 0.9× | 3.8% | PASS |
| mem_reads | `index_join_scan` | 3.15ms | 5.32ms | 1.7× | 2.3% | PASS |
| mem_reads | `types_table_scan` | 885.44ms | 733.43ms | 0.8× | 1.5% | PASS |
| mem_reads | `table_scan` | 1.00s | 806.52ms | 0.8× | 1.4% | PASS |
| mem_reads | `oltp_read_only` | 113.18ms | 108.28ms | 1.0× | 1.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 188.22ms | 257.61ms | 1.4× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 14.72ms | 29.78ms | 2.0× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 53.48ms | 104.20ms | 1.9× | 1.7% | PASS |
| mem_writes | `oltp_update_non_index` | 40.99ms | 64.08ms | 1.6× | 1.6% | PASS |
| mem_writes | `oltp_delete_insert` | 44.10ms | 76.30ms | 1.7× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 24.01ms | 45.72ms | 1.9× | 2.0% | PASS |
| mem_writes | `types_delete_insert` | 32.06ms | 37.37ms | 1.2× | 2.6% | PASS |
| mem_writes | `oltp_read_write` | 79.25ms | 104.64ms | 1.3× | 2.4% | PASS |
| file_reads | `oltp_point_select` | 99.03ms | 45.14ms | 0.5× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 21.57ms | 13.88ms | 0.6× | 1.2% | PASS |
| file_reads | `oltp_sum_range` | 20.12ms | 13.30ms | 0.7× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 3.67ms | 3.01ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 4.50ms | 3.83ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 10.52ms | 6.86ms | 0.7× | 0.9% | PASS |
| file_reads | `select_random_points` | 25.17ms | 17.75ms | 0.7× | 1.8% | PASS |
| file_reads | `select_random_ranges` | 12.70ms | 6.71ms | 0.5× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 13.40ms | 10.08ms | 0.8× | 0.8% | PASS |
| file_reads | `groupby_scan` | 29.73ms | 29.04ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 13.22ms | 9.36ms | 0.7× | 1.5% | PASS |
| file_reads | `index_join_scan` | 4.04ms | 5.54ms | 1.4× | 1.1% | PASS |
| file_reads | `types_table_scan` | 880.46ms | 735.40ms | 0.8× | 1.5% | PASS |
| file_reads | `table_scan` | 1.01s | 807.24ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_read_only` | 217.03ms | 132.60ms | 0.6× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 261.03ms | 324.87ms | 1.2× | 4.1% | PASS |
| file_writes | `oltp_insert` | 35.13ms | 53.74ms | 1.5× | 14.5% | PASS |
| file_writes | `oltp_update_index` | 178.28ms | 198.06ms | 1.1× | 10.3% | PASS |
| file_writes | `oltp_update_non_index` | 158.70ms | 127.55ms | 0.8× | 13.6% | PASS |
| file_writes | `oltp_delete_insert` | 173.21ms | 146.51ms | 0.8× | 5.2% | PASS |
| file_writes | `oltp_write_only` | 122.73ms | 103.40ms | 0.8× | 10.6% | PASS |
| file_writes | `types_delete_insert` | 129.00ms | 83.06ms | 0.6× | 19.3% | PASS |
| file_writes | `oltp_read_write` | 186.69ms | 162.95ms | 0.9× | 4.8% | PASS |
| ac_reads | `oltp_point_select` | 51.91ms | 45.26ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 17.07ms | 14.03ms | 0.8× | 1.6% | PASS |
| ac_reads | `oltp_sum_range` | 15.60ms | 13.41ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 3.25ms | 3.01ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_distinct_range` | 4.05ms | 3.82ms | 0.9× | 0.4% | PASS |
| ac_reads | `oltp_index_scan` | 6.00ms | 6.88ms | 1.1× | 0.9% | PASS |
| ac_reads | `select_random_points` | 20.67ms | 17.89ms | 0.9× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 8.11ms | 6.74ms | 0.8× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 8.79ms | 10.10ms | 1.1× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 29.44ms | 29.28ms | 1.0× | 0.9% | PASS |
| ac_reads | `index_join` | 10.93ms | 9.39ms | 0.9× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.69ms | 5.56ms | 1.5× | 1.9% | PASS |
| ac_reads | `types_table_scan` | 896.60ms | 738.33ms | 0.8× | 1.1% | PASS |
| ac_reads | `table_scan` | 1.01s | 811.22ms | 0.8× | 1.1% | PASS |
| ac_reads | `oltp_read_only` | 148.35ms | 132.82ms | 0.9× | 1.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.71ms | 34.70ms | 1.5× | 29.1% | PASS |
| ac_writes | `oltp_insert_ac` | 33.24ms | 73.57ms | 2.2× | 69.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 35.69ms | 103.51ms | 2.9× | 47.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 29.69ms | 67.56ms | 2.3× | 48.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 29.09ms | 69.17ms | 2.4× | 30.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 28.96ms | 64.58ms | 2.2× | 32.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 32.64ms | 64.13ms | 2.0× | 44.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 44.81ms | 84.72ms | 1.9× | 50.4% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.90ms | 23.83ms | 1.1× | 3.3% | PASS |
| mem_reads | `oltp_range_select` | 12.35ms | 12.65ms | 1.0× | 2.4% | PASS |
| mem_reads | `oltp_sum_range` | 11.65ms | 12.70ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 2.54ms | 2.58ms | 1.0× | 2.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.02ms | 3.11ms | 1.0× | 1.9% | PASS |
| mem_reads | `oltp_index_scan` | 3.33ms | 4.65ms | 1.4× | 3.4% | PASS |
| mem_reads | `select_random_points` | 18.46ms | 18.66ms | 1.0× | 3.7% | PASS |
| mem_reads | `select_random_ranges` | 4.88ms | 5.28ms | 1.1× | 2.5% | PASS |
| mem_reads | `covering_index_scan` | 4.35ms | 6.22ms | 1.4× | 3.8% | PASS |
| mem_reads | `groupby_scan` | 23.04ms | 23.82ms | 1.0× | 1.4% | PASS |
| mem_reads | `index_join` | 5.23ms | 7.74ms | 1.5× | 5.5% | PASS |
| mem_reads | `index_join_scan` | 2.37ms | 4.63ms | 2.0× | 4.7% | PASS |
| mem_reads | `types_table_scan` | 728.45ms | 501.48ms | 0.7× | 1.3% | PASS |
| mem_reads | `table_scan` | 939.36ms | 592.44ms | 0.6× | 4.3% | PASS |
| mem_reads | `oltp_read_only` | 88.40ms | 93.65ms | 1.1× | 1.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 156.07ms | 203.13ms | 1.3× | 1.3% | PASS |
| mem_writes | `oltp_insert` | 12.10ms | 21.87ms | 1.8× | 2.3% | PASS |
| mem_writes | `oltp_update_index` | 46.13ms | 79.21ms | 1.7× | 3.0% | PASS |
| mem_writes | `oltp_update_non_index` | 35.09ms | 51.48ms | 1.5× | 2.9% | PASS |
| mem_writes | `oltp_delete_insert` | 31.52ms | 55.24ms | 1.8× | 2.0% | PASS |
| mem_writes | `oltp_write_only` | 17.84ms | 33.03ms | 1.9× | 2.1% | PASS |
| mem_writes | `types_delete_insert` | 22.03ms | 28.85ms | 1.3× | 2.2% | PASS |
| mem_writes | `oltp_read_write` | 61.40ms | 87.27ms | 1.4× | 1.9% | PASS |
| file_reads | `oltp_point_select` | 81.17ms | 40.13ms | 0.5× | 1.5% | PASS |
| file_reads | `oltp_range_select` | 19.39ms | 15.01ms | 0.8× | 2.9% | PASS |
| file_reads | `oltp_sum_range` | 17.67ms | 14.35ms | 0.8× | 2.1% | PASS |
| file_reads | `oltp_order_range` | 3.10ms | 2.69ms | 0.9× | 2.1% | PASS |
| file_reads | `oltp_distinct_range` | 3.69ms | 3.30ms | 0.9× | 2.0% | PASS |
| file_reads | `oltp_index_scan` | 9.56ms | 6.15ms | 0.6× | 3.3% | PASS |
| file_reads | `select_random_points` | 24.26ms | 20.01ms | 0.8× | 1.8% | PASS |
| file_reads | `select_random_ranges` | 10.63ms | 6.91ms | 0.7× | 1.9% | PASS |
| file_reads | `covering_index_scan` | 10.74ms | 8.37ms | 0.8× | 1.8% | PASS |
| file_reads | `groupby_scan` | 23.58ms | 23.95ms | 1.0× | 1.4% | PASS |
| file_reads | `index_join` | 8.77ms | 8.83ms | 1.0× | 3.2% | PASS |
| file_reads | `index_join_scan` | 3.68ms | 5.12ms | 1.4× | 3.3% | PASS |
| file_reads | `types_table_scan` | 779.59ms | 513.60ms | 0.7× | 2.7% | PASS |
| file_reads | `table_scan` | 1.00s | 603.94ms | 0.6× | 3.0% | PASS |
| file_reads | `oltp_read_only` | 185.89ms | 125.62ms | 0.7× | 1.6% | PASS |
| file_writes | `oltp_bulk_insert` | 214.59ms | 265.96ms | 1.2× | 2.2% | PASS |
| file_writes | `oltp_insert` | 29.65ms | 40.74ms | 1.4× | 2.2% | PASS |
| file_writes | `oltp_update_index` | 164.61ms | 152.59ms | 0.9× | 2.2% | PASS |
| file_writes | `oltp_update_non_index` | 138.14ms | 105.39ms | 0.8× | 3.6% | PASS |
| file_writes | `oltp_delete_insert` | 137.13ms | 121.54ms | 0.9× | 3.9% | PASS |
| file_writes | `oltp_write_only` | 102.44ms | 87.88ms | 0.9× | 2.5% | PASS |
| file_writes | `types_delete_insert` | 90.31ms | 71.80ms | 0.8× | 5.8% | PASS |
| file_writes | `oltp_read_write` | 156.11ms | 152.63ms | 1.0× | 3.3% | PASS |
| ac_reads | `oltp_point_select` | 45.29ms | 43.01ms | 0.9× | 1.9% | PASS |
| ac_reads | `oltp_range_select` | 15.73ms | 15.35ms | 1.0× | 2.9% | PASS |
| ac_reads | `oltp_sum_range` | 14.43ms | 14.69ms | 1.0× | 2.8% | PASS |
| ac_reads | `oltp_order_range` | 2.87ms | 2.82ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_distinct_range` | 3.41ms | 3.37ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_index_scan` | 5.91ms | 6.51ms | 1.1× | 2.8% | PASS |
| ac_reads | `select_random_points` | 23.15ms | 22.63ms | 1.0× | 3.2% | PASS |
| ac_reads | `select_random_ranges` | 7.41ms | 7.26ms | 1.0× | 2.3% | PASS |
| ac_reads | `covering_index_scan` | 7.26ms | 8.96ms | 1.2× | 3.0% | PASS |
| ac_reads | `groupby_scan` | 23.76ms | 24.12ms | 1.0× | 1.4% | PASS |
| ac_reads | `index_join` | 7.24ms | 9.66ms | 1.3× | 5.4% | PASS |
| ac_reads | `index_join_scan` | 3.45ms | 5.53ms | 1.6× | 5.4% | PASS |
| ac_reads | `types_table_scan` | 784.91ms | 527.93ms | 0.7× | 3.3% | PASS |
| ac_reads | `table_scan` | 970.33ms | 601.12ms | 0.6× | 4.8% | PASS |
| ac_reads | `oltp_read_only` | 122.32ms | 118.65ms | 1.0× | 1.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.47ms | 31.16ms | 1.5× | 3.9% | PASS |
| ac_writes | `oltp_insert_ac` | 24.11ms | 52.63ms | 2.2× | 5.4% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.92ms | 70.06ms | 2.8× | 4.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.86ms | 43.56ms | 2.0× | 2.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.29ms | 58.10ms | 2.5× | 4.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.15ms | 53.04ms | 2.3× | 2.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.18ms | 43.75ms | 2.1× | 4.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.82ms | 63.20ms | 2.3× | 3.6% | PASS |

</details>

</details>

## Version-control latency

Wall time: 7m 1s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 28.61ms | 38.00ms | 75.3% | 1.9% | PASS |
| `status_dirty_many_tables` | 30.92ms | 42.00ms | 73.6% | 1.5% | PASS |
| `diff_regular_working_one_table` | 26.78ms | 33.00ms | 81.1% | 1.6% | PASS |
| `diff_regular_working_many_tables` | 35.92ms | 50.00ms | 71.8% | 1.4% | PASS |
| `diff_stat_working_many_tables` | 36.16ms | 48.00ms | 75.3% | 1.3% | PASS |
| `diff_schema_working_many_tables` | 36.16ms | 48.00ms | 75.3% | 1.4% | PASS |
| `branch_list_many_branches` | 21.49ms | 25.00ms | 85.9% | 1.3% | PASS |
| `branch_create_delete` | 24.31ms | 27.00ms | 90.0% | 3.0% | PASS |
| `at_literal_deep_history` | 22.61ms | 28.00ms | 80.7% | 1.2% | PASS |
| `diff_literal_deep_history` | 23.10ms | 28.00ms | 82.5% | 1.8% | PASS |
| `history_literal_deep_history` | 24.11ms | 30.00ms | 80.4% | 1.8% | PASS |
| `checkout_branch_clean` | 29.17ms | 43.00ms | 67.8% | 2.2% | PASS |
| `merge_data_no_conflicts` | 25.61ms | 33.00ms | 77.6% | 2.1% | PASS |
| `merge_data_secondary_index` | 841.30ms | 944.00ms | 89.1% | 1.6% | PASS |
| `merge_schema_no_conflicts` | 20.12ms | 24.00ms | 83.8% | 1.7% | PASS |
| `merge_data_conflicts` | 27.38ms | 33.00ms | 83.0% | 1.1% | PASS |
| `merge_data_conflicts_with_resolve` | 27.32ms | 34.00ms | 80.4% | 1.3% | PASS |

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
| copy_fsync | candidate | 537.684 | 412.527–1023.111 | 34.276 | 185.98 | 107968301 |
| push_initial | candidate | 756.598 | 749.736–897.315 | 374.741 | 132.17 | 107956807 |
| clone_initial | candidate | 812.622 | 768.672–848.395 | 395.746 | 123.06 | 108475105 |
| push_noop | candidate | 0.616 | 0.557–0.666 | 0.326 | — | 0 |
| fetch_noop | candidate | 0.163 | 0.143–0.170 | 0.164 | — | 0 |
| push_incremental | candidate | 85.606 | 83.855–179.938 | 53.120 | 11.68 | 7909775 |
| fetch_incremental | candidate | 89.160 | 88.233–91.360 | 60.919 | 11.22 | 7910084 |
| pull_fast_forward | candidate | 93.777 | 91.139–140.968 | 63.801 | 10.66 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.56 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.53 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.84 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.84 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.84 | 10.738 | 7.910 | 1374 | 125 |
| fetch_incremental | candidate | 41.84 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.84 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 4151.434 | 3650.219–4163.111 | 553.432 | 240.88 | 1087718066 |
| push_initial | candidate | 5877.005 | 5840.933–6866.718 | 3217.399 | 170.15 | 1079566310 |
| clone_initial | candidate | 4897.514 | 4718.122–4898.974 | 3476.774 | 204.19 | 1102407396 |
| push_noop | candidate | 0.423 | 0.403–0.427 | 0.196 | — | 0 |
| fetch_noop | candidate | 0.079 | 0.079–0.088 | 0.080 | — | 0 |
| push_incremental | candidate | 184.424 | 178.114–184.697 | 181.598 | 5.42 | 15806003 |
| fetch_incremental | candidate | 184.204 | 182.197–188.753 | 180.593 | 5.43 | 15806513 |
| pull_fast_forward | candidate | 187.068 | 185.112–188.819 | 182.765 | 5.35 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.82 | 2091.781 | 1087.622 | 263474 | 20541 |
| clone_initial | candidate | 131.70 | 2178.579 | 1133.868 | 284140 | 32259 |
| push_noop | candidate | 44.17 | 0.076 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.17 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.43 | 46.937 | 15.928 | 10164 | 313 |
| fetch_incremental | candidate | 50.39 | 62.521 | 15.928 | 13964 | 313 |
| pull_fast_forward | candidate | 50.54 | 62.524 | 16.978 | 13980 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
