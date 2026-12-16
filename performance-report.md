# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-16 05:52 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/49718569486)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.10× | 1.3% | **PASS** |
| Writes | 1.63× | 1.3% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.89× | 1.3% | **PASS** |
| Writes | 1.27× | 2.2% | **PASS** |
| Autocommit writes | 2.02× | 2.7% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.12× | 1.1% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.06× | 1.3% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.09× | 1.1% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.12× | 3.3% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.58× | 1.2% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.66× | 1.4% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.69× | 1.1% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.60× | 2.4% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.92× | 1.2% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.91× | 1.3% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.92× | 1.2% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.80× | 1.6% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.32× | 1.7% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.35× | 2.5% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.42× | 1.9% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.00× | 4.2% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.07× | 1.6% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.01× | 1.2% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.03× | 1.2% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.03× | 2.5% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.10× | 1.9% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.00× | 9.8% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 2.15× | 1.9% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 1.84× | 3.6% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.90ms | 17.85ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_range_select` | 8.02ms | 8.55ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_sum_range` | 7.25ms | 8.16ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_order_range` | 2.02ms | 2.11ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 2.66ms | 2.86ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.78ms | 3.52ms | 1.3× | 2.3% | PASS |
| mem_reads | `select_random_points` | 10.17ms | 9.01ms | 0.9× | 2.7% | PASS |
| mem_reads | `select_random_ranges` | 3.07ms | 3.15ms | 1.0× | 1.7% | PASS |
| mem_reads | `covering_index_scan` | 4.78ms | 6.68ms | 1.4× | 0.7% | PASS |
| mem_reads | `groupby_scan` | 21.30ms | 22.50ms | 1.1× | 0.6% | PASS |
| mem_reads | `index_join` | 4.24ms | 6.20ms | 1.5× | 1.1% | PASS |
| mem_reads | `index_join_scan` | 2.37ms | 4.16ms | 1.8× | 2.5% | PASS |
| mem_reads | `types_table_scan` | 755.85ms | 503.15ms | 0.7× | 0.2% | PASS |
| mem_reads | `table_scan` | 859.11ms | 582.32ms | 0.7× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 71.79ms | 79.55ms | 1.1× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 108.84ms | 160.21ms | 1.5× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 9.74ms | 16.27ms | 1.7× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 34.95ms | 62.04ms | 1.8× | 1.3% | PASS |
| mem_writes | `oltp_update_non_index` | 22.81ms | 35.48ms | 1.6× | 1.2% | PASS |
| mem_writes | `oltp_delete_insert` | 31.72ms | 48.39ms | 1.5× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 15.58ms | 28.82ms | 1.9× | 1.4% | PASS |
| mem_writes | `types_delete_insert` | 16.64ms | 20.77ms | 1.2× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 45.30ms | 67.30ms | 1.5× | 1.3% | PASS |
| file_reads | `oltp_point_select` | 38.17ms | 23.07ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 10.42ms | 9.32ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 9.53ms | 8.88ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 2.27ms | 2.19ms | 1.0× | 2.3% | PASS |
| file_reads | `oltp_distinct_range` | 2.87ms | 2.92ms | 1.0× | 2.4% | PASS |
| file_reads | `oltp_index_scan` | 5.05ms | 4.16ms | 0.8× | 1.1% | PASS |
| file_reads | `select_random_points` | 12.74ms | 9.86ms | 0.8× | 2.0% | PASS |
| file_reads | `select_random_ranges` | 5.30ms | 3.71ms | 0.7× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 7.03ms | 7.13ms | 1.0× | 0.4% | PASS |
| file_reads | `groupby_scan` | 22.18ms | 22.47ms | 1.0× | 0.5% | PASS |
| file_reads | `index_join` | 5.51ms | 6.57ms | 1.2× | 1.6% | PASS |
| file_reads | `index_join_scan` | 2.67ms | 4.43ms | 1.7× | 2.2% | PASS |
| file_reads | `types_table_scan` | 758.54ms | 504.43ms | 0.7× | 0.3% | PASS |
| file_reads | `table_scan` | 865.51ms | 582.28ms | 0.7× | 0.9% | PASS |
| file_reads | `oltp_read_only` | 106.62ms | 90.16ms | 0.8× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 118.35ms | 170.60ms | 1.4× | 0.5% | PASS |
| file_writes | `oltp_insert` | 13.09ms | 19.11ms | 1.5× | 1.9% | PASS |
| file_writes | `oltp_update_index` | 48.85ms | 72.64ms | 1.5× | 1.9% | PASS |
| file_writes | `oltp_update_non_index` | 33.85ms | 39.98ms | 1.2× | 1.6% | PASS |
| file_writes | `oltp_delete_insert` | 40.66ms | 52.66ms | 1.3× | 1.2% | PASS |
| file_writes | `oltp_write_only` | 25.00ms | 34.52ms | 1.4× | 1.8% | PASS |
| file_writes | `types_delete_insert` | 23.96ms | 25.04ms | 1.0× | 2.0% | PASS |
| file_writes | `oltp_read_write` | 54.69ms | 71.21ms | 1.3× | 1.1% | PASS |
| ac_reads | `oltp_point_select` | 22.54ms | 22.47ms | 1.0× | 0.7% | PASS |
| ac_reads | `oltp_range_select` | 8.53ms | 9.08ms | 1.1× | 1.9% | PASS |
| ac_reads | `oltp_sum_range` | 7.12ms | 8.26ms | 1.2× | 3.3% | PASS |
| ac_reads | `oltp_order_range` | 2.03ms | 2.12ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_distinct_range` | 2.71ms | 2.86ms | 1.1× | 2.5% | PASS |
| ac_reads | `oltp_index_scan` | 3.47ms | 3.93ms | 1.1× | 1.8% | PASS |
| ac_reads | `select_random_points` | 11.00ms | 9.68ms | 0.9× | 1.9% | PASS |
| ac_reads | `select_random_ranges` | 3.84ms | 3.69ms | 1.0× | 1.6% | PASS |
| ac_reads | `covering_index_scan` | 5.57ms | 7.20ms | 1.3× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 21.77ms | 22.69ms | 1.0× | 1.0% | PASS |
| ac_reads | `index_join` | 4.82ms | 6.57ms | 1.4× | 1.3% | PASS |
| ac_reads | `index_join_scan` | 2.52ms | 4.28ms | 1.7× | 2.5% | PASS |
| ac_reads | `types_table_scan` | 756.67ms | 503.32ms | 0.7× | 0.3% | PASS |
| ac_reads | `table_scan` | 856.04ms | 578.60ms | 0.7× | 0.4% | PASS |
| ac_reads | `oltp_read_only` | 80.33ms | 85.78ms | 1.1× | 0.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.47ms | 12.98ms | 1.5× | 1.0% | PASS |
| ac_writes | `oltp_insert_ac` | 9.53ms | 19.32ms | 2.0× | 1.4% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.38ms | 28.06ms | 2.7× | 2.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.69ms | 16.66ms | 1.9× | 2.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.55ms | 22.10ms | 2.3× | 1.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.69ms | 21.76ms | 2.2× | 2.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.47ms | 16.94ms | 2.0× | 3.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.97ms | 25.64ms | 2.1× | 1.1% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.43ms | 25.33ms | 1.0× | 1.6% | PASS |
| mem_reads | `oltp_range_select` | 12.70ms | 11.61ms | 0.9× | 1.5% | PASS |
| mem_reads | `oltp_sum_range` | 12.56ms | 11.06ms | 0.9× | 1.1% | PASS |
| mem_reads | `oltp_order_range` | 2.52ms | 2.50ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_distinct_range` | 3.20ms | 3.24ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.95ms | 4.76ms | 1.6× | 1.3% | PASS |
| mem_reads | `select_random_points` | 19.27ms | 17.54ms | 0.9× | 1.3% | PASS |
| mem_reads | `select_random_ranges` | 4.96ms | 4.57ms | 0.9× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 4.86ms | 7.16ms | 1.5× | 0.7% | PASS |
| mem_reads | `groupby_scan` | 24.07ms | 24.59ms | 1.0× | 0.5% | PASS |
| mem_reads | `index_join` | 9.66ms | 7.80ms | 0.8× | 2.3% | PASS |
| mem_reads | `index_join_scan` | 2.82ms | 5.56ms | 2.0× | 2.2% | PASS |
| mem_reads | `types_table_scan` | 779.64ms | 584.50ms | 0.7× | 0.8% | PASS |
| mem_reads | `table_scan` | 899.73ms | 655.08ms | 0.7× | 3.1% | PASS |
| mem_reads | `oltp_read_only` | 96.55ms | 96.94ms | 1.0× | 1.2% | PASS |
| mem_writes | `oltp_bulk_insert` | 148.17ms | 199.89ms | 1.3× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 11.74ms | 24.16ms | 2.1× | 1.3% | PASS |
| mem_writes | `oltp_update_index` | 47.85ms | 96.70ms | 2.0× | 1.7% | PASS |
| mem_writes | `oltp_update_non_index` | 34.30ms | 56.17ms | 1.6× | 1.6% | PASS |
| mem_writes | `oltp_delete_insert` | 38.52ms | 66.94ms | 1.7× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 20.00ms | 38.47ms | 1.9× | 1.3% | PASS |
| mem_writes | `types_delete_insert` | 27.48ms | 33.03ms | 1.2× | 1.6% | PASS |
| mem_writes | `oltp_read_write` | 65.37ms | 89.80ms | 1.4× | 1.4% | PASS |
| file_reads | `oltp_point_select` | 46.53ms | 29.67ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 14.21ms | 12.06ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 14.04ms | 11.47ms | 0.8× | 1.5% | PASS |
| file_reads | `oltp_order_range` | 2.71ms | 2.54ms | 0.9× | 2.3% | PASS |
| file_reads | `oltp_distinct_range` | 3.43ms | 3.25ms | 1.0× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 5.12ms | 5.09ms | 1.0× | 1.4% | PASS |
| file_reads | `select_random_points` | 21.02ms | 17.52ms | 0.8× | 1.3% | PASS |
| file_reads | `select_random_ranges` | 7.08ms | 5.07ms | 0.7× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 7.10ms | 7.71ms | 1.1× | 0.7% | PASS |
| file_reads | `groupby_scan` | 23.99ms | 24.49ms | 1.0× | 0.5% | PASS |
| file_reads | `index_join` | 10.90ms | 8.11ms | 0.7× | 2.8% | PASS |
| file_reads | `index_join_scan` | 3.15ms | 5.55ms | 1.8× | 3.2% | PASS |
| file_reads | `types_table_scan` | 775.49ms | 584.12ms | 0.8× | 0.9% | PASS |
| file_reads | `table_scan` | 882.10ms | 654.51ms | 0.7× | 1.2% | PASS |
| file_reads | `oltp_read_only` | 127.09ms | 103.21ms | 0.8× | 0.9% | PASS |
| file_writes | `oltp_bulk_insert` | 163.09ms | 211.95ms | 1.3× | 1.3% | PASS |
| file_writes | `oltp_insert` | 15.78ms | 28.68ms | 1.8× | 2.3% | PASS |
| file_writes | `oltp_update_index` | 67.84ms | 109.28ms | 1.6× | 2.6% | PASS |
| file_writes | `oltp_update_non_index` | 51.92ms | 66.69ms | 1.3× | 3.5% | PASS |
| file_writes | `oltp_delete_insert` | 59.86ms | 80.20ms | 1.3× | 2.4% | PASS |
| file_writes | `oltp_write_only` | 36.37ms | 48.98ms | 1.3× | 3.3% | PASS |
| file_writes | `types_delete_insert` | 44.53ms | 41.01ms | 0.9× | 2.9% | PASS |
| file_writes | `oltp_read_write` | 83.01ms | 101.27ms | 1.2× | 1.5% | PASS |
| ac_reads | `oltp_point_select` | 32.97ms | 30.12ms | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_range_select` | 13.43ms | 12.20ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_sum_range` | 13.46ms | 11.63ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 2.63ms | 2.54ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_distinct_range` | 3.32ms | 3.29ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_index_scan` | 3.82ms | 5.24ms | 1.4× | 1.1% | PASS |
| ac_reads | `select_random_points` | 20.38ms | 17.81ms | 0.9× | 1.8% | PASS |
| ac_reads | `select_random_ranges` | 5.90ms | 5.11ms | 0.9× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 5.72ms | 7.79ms | 1.4× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 24.01ms | 24.62ms | 1.0× | 0.4% | PASS |
| ac_reads | `index_join` | 10.42ms | 8.13ms | 0.8× | 1.9% | PASS |
| ac_reads | `index_join_scan` | 3.03ms | 5.61ms | 1.8× | 3.0% | PASS |
| ac_reads | `types_table_scan` | 783.73ms | 584.83ms | 0.7× | 0.8% | PASS |
| ac_reads | `table_scan` | 902.06ms | 654.29ms | 0.7× | 1.6% | PASS |
| ac_reads | `oltp_read_only` | 109.84ms | 106.40ms | 1.0× | 1.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 11.72ms | 14.30ms | 1.2× | 10.0% | PASS |
| ac_writes | `oltp_insert_ac` | 12.24ms | 21.05ms | 1.7× | 7.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 13.04ms | 35.49ms | 2.7× | 8.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 11.37ms | 21.32ms | 1.9× | 11.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 12.57ms | 29.52ms | 2.3× | 9.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 11.67ms | 26.15ms | 2.2× | 10.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 10.92ms | 19.52ms | 1.8× | 11.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 15.55ms | 32.71ms | 2.1× | 8.5% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.73ms | 24.27ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_range_select` | 11.40ms | 11.21ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_sum_range` | 11.26ms | 10.59ms | 0.9× | 1.2% | PASS |
| mem_reads | `oltp_order_range` | 2.39ms | 2.48ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 3.05ms | 3.17ms | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_index_scan` | 2.90ms | 4.64ms | 1.6× | 1.4% | PASS |
| mem_reads | `select_random_points` | 17.54ms | 16.40ms | 0.9× | 1.0% | PASS |
| mem_reads | `select_random_ranges` | 4.66ms | 4.41ms | 0.9× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 4.82ms | 7.03ms | 1.5× | 0.4% | PASS |
| mem_reads | `groupby_scan` | 23.45ms | 24.30ms | 1.0× | 0.4% | PASS |
| mem_reads | `index_join` | 9.54ms | 8.23ms | 0.9× | 1.3% | PASS |
| mem_reads | `index_join_scan` | 2.75ms | 5.51ms | 2.0× | 1.1% | PASS |
| mem_reads | `types_table_scan` | 777.66ms | 585.16ms | 0.8× | 0.9% | PASS |
| mem_reads | `table_scan` | 854.78ms | 645.65ms | 0.8× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 96.22ms | 97.84ms | 1.0× | 1.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 146.65ms | 198.21ms | 1.4× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 11.90ms | 24.90ms | 2.1× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 46.51ms | 94.05ms | 2.0× | 1.3% | PASS |
| mem_writes | `oltp_update_non_index` | 33.39ms | 54.45ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 38.16ms | 68.71ms | 1.8× | 0.8% | PASS |
| mem_writes | `oltp_write_only` | 20.36ms | 39.99ms | 2.0× | 1.2% | PASS |
| mem_writes | `types_delete_insert` | 26.78ms | 33.27ms | 1.2× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 65.80ms | 92.20ms | 1.4× | 1.6% | PASS |
| file_reads | `oltp_point_select` | 47.83ms | 29.69ms | 0.6× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 14.04ms | 11.92ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_sum_range` | 13.42ms | 11.21ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 2.65ms | 2.55ms | 1.0× | 2.0% | PASS |
| file_reads | `oltp_distinct_range` | 3.32ms | 3.26ms | 1.0× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 5.13ms | 5.12ms | 1.0× | 1.6% | PASS |
| file_reads | `select_random_points` | 20.02ms | 16.73ms | 0.8× | 1.4% | PASS |
| file_reads | `select_random_ranges` | 6.88ms | 4.85ms | 0.7× | 1.3% | PASS |
| file_reads | `covering_index_scan` | 7.07ms | 7.45ms | 1.1× | 0.7% | PASS |
| file_reads | `groupby_scan` | 23.36ms | 24.19ms | 1.0× | 0.4% | PASS |
| file_reads | `index_join` | 10.50ms | 8.25ms | 0.8× | 2.1% | PASS |
| file_reads | `index_join_scan` | 2.97ms | 5.17ms | 1.7× | 2.6% | PASS |
| file_reads | `types_table_scan` | 768.54ms | 582.27ms | 0.8× | 0.5% | PASS |
| file_reads | `table_scan` | 872.11ms | 644.70ms | 0.7× | 0.5% | PASS |
| file_reads | `oltp_read_only` | 124.69ms | 102.41ms | 0.8× | 1.2% | PASS |
| file_writes | `oltp_bulk_insert` | 158.80ms | 207.92ms | 1.3× | 0.8% | PASS |
| file_writes | `oltp_insert` | 15.48ms | 28.68ms | 1.9× | 1.9% | PASS |
| file_writes | `oltp_update_index` | 63.88ms | 108.41ms | 1.7× | 1.9% | PASS |
| file_writes | `oltp_update_non_index` | 48.25ms | 65.60ms | 1.4× | 1.5% | PASS |
| file_writes | `oltp_delete_insert` | 54.76ms | 78.65ms | 1.4× | 2.6% | PASS |
| file_writes | `oltp_write_only` | 33.19ms | 47.21ms | 1.4× | 2.1% | PASS |
| file_writes | `types_delete_insert` | 38.70ms | 38.77ms | 1.0× | 2.7% | PASS |
| file_writes | `oltp_read_write` | 80.09ms | 100.39ms | 1.3× | 1.1% | PASS |
| ac_reads | `oltp_point_select` | 31.74ms | 29.05ms | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_range_select` | 12.22ms | 11.69ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_sum_range` | 11.59ms | 10.94ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_order_range` | 2.50ms | 2.48ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_distinct_range` | 3.14ms | 3.18ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 3.59ms | 4.82ms | 1.3× | 2.0% | PASS |
| ac_reads | `select_random_points` | 18.19ms | 16.44ms | 0.9× | 1.9% | PASS |
| ac_reads | `select_random_ranges` | 5.36ms | 4.69ms | 0.9× | 1.9% | PASS |
| ac_reads | `covering_index_scan` | 5.61ms | 7.53ms | 1.3× | 0.8% | PASS |
| ac_reads | `groupby_scan` | 23.36ms | 24.25ms | 1.0× | 0.5% | PASS |
| ac_reads | `index_join` | 10.13ms | 8.42ms | 0.8× | 2.0% | PASS |
| ac_reads | `index_join_scan` | 2.96ms | 5.44ms | 1.8× | 3.3% | PASS |
| ac_reads | `types_table_scan` | 767.48ms | 582.75ms | 0.8× | 0.5% | PASS |
| ac_reads | `table_scan` | 872.07ms | 642.13ms | 0.7× | 0.6% | PASS |
| ac_reads | `oltp_read_only` | 100.36ms | 99.62ms | 1.0× | 0.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.30ms | 12.78ms | 1.4× | 0.8% | PASS |
| ac_writes | `oltp_insert_ac` | 10.40ms | 22.97ms | 2.2× | 1.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.94ms | 33.49ms | 3.1× | 1.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.14ms | 17.16ms | 1.9× | 1.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.47ms | 25.20ms | 2.4× | 2.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.37ms | 24.97ms | 2.4× | 2.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.66ms | 18.02ms | 1.9× | 2.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 14.44ms | 29.84ms | 2.1× | 3.3% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.43ms | 25.53ms | 1.1× | 3.4% | PASS |
| mem_reads | `oltp_range_select` | 12.08ms | 12.25ms | 1.0× | 3.3% | PASS |
| mem_reads | `oltp_sum_range` | 11.16ms | 12.11ms | 1.1× | 3.5% | PASS |
| mem_reads | `oltp_order_range` | 2.44ms | 2.50ms | 1.0× | 2.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.02ms | 3.08ms | 1.0× | 2.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.39ms | 4.89ms | 1.4× | 2.6% | PASS |
| mem_reads | `select_random_points` | 20.48ms | 20.64ms | 1.0× | 2.1% | PASS |
| mem_reads | `select_random_ranges` | 4.79ms | 5.25ms | 1.1× | 1.7% | PASS |
| mem_reads | `covering_index_scan` | 4.08ms | 6.58ms | 1.6× | 4.1% | PASS |
| mem_reads | `groupby_scan` | 21.29ms | 21.85ms | 1.0× | 1.3% | PASS |
| mem_reads | `index_join` | 5.01ms | 7.25ms | 1.4× | 5.1% | PASS |
| mem_reads | `index_join_scan` | 2.88ms | 4.67ms | 1.6× | 5.4% | PASS |
| mem_reads | `types_table_scan` | 718.11ms | 488.45ms | 0.7× | 4.1% | PASS |
| mem_reads | `table_scan` | 969.76ms | 572.33ms | 0.6× | 4.6% | PASS |
| mem_reads | `oltp_read_only` | 93.51ms | 94.21ms | 1.0× | 1.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 147.65ms | 195.61ms | 1.3× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 11.75ms | 21.70ms | 1.8× | 1.5% | PASS |
| mem_writes | `oltp_update_index` | 45.41ms | 80.07ms | 1.8× | 3.3% | PASS |
| mem_writes | `oltp_update_non_index` | 34.52ms | 51.35ms | 1.5× | 2.9% | PASS |
| mem_writes | `oltp_delete_insert` | 32.60ms | 57.80ms | 1.8× | 2.5% | PASS |
| mem_writes | `oltp_write_only` | 18.89ms | 36.07ms | 1.9× | 2.3% | PASS |
| mem_writes | `types_delete_insert` | 22.45ms | 29.44ms | 1.3× | 2.3% | PASS |
| mem_writes | `oltp_read_write` | 63.19ms | 86.84ms | 1.4× | 2.7% | PASS |
| file_reads | `oltp_point_select` | 75.49ms | 38.04ms | 0.5× | 1.9% | PASS |
| file_reads | `oltp_range_select` | 17.42ms | 13.76ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_sum_range` | 16.17ms | 13.22ms | 0.8× | 1.9% | PASS |
| file_reads | `oltp_order_range` | 2.87ms | 2.49ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 3.42ms | 3.02ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 8.70ms | 5.32ms | 0.6× | 1.6% | PASS |
| file_reads | `select_random_points` | 23.03ms | 19.28ms | 0.8× | 1.6% | PASS |
| file_reads | `select_random_ranges` | 10.14ms | 6.43ms | 0.6× | 1.6% | PASS |
| file_reads | `covering_index_scan` | 9.95ms | 7.20ms | 0.7× | 1.4% | PASS |
| file_reads | `groupby_scan` | 21.68ms | 21.81ms | 1.0× | 1.4% | PASS |
| file_reads | `index_join` | 8.14ms | 7.71ms | 0.9× | 3.0% | PASS |
| file_reads | `index_join_scan` | 3.45ms | 4.81ms | 1.4× | 3.7% | PASS |
| file_reads | `types_table_scan` | 692.83ms | 478.18ms | 0.7× | 1.3% | PASS |
| file_reads | `table_scan` | 855.96ms | 563.32ms | 0.7× | 6.0% | PASS |
| file_reads | `oltp_read_only` | 175.40ms | 118.59ms | 0.7× | 1.7% | PASS |
| file_writes | `oltp_bulk_insert` | 200.67ms | 246.59ms | 1.2× | 2.8% | PASS |
| file_writes | `oltp_insert` | 20.42ms | 32.14ms | 1.6× | 10.1% | PASS |
| file_writes | `oltp_update_index` | 151.21ms | 147.33ms | 1.0× | 3.9% | PASS |
| file_writes | `oltp_update_non_index` | 130.66ms | 98.58ms | 0.8× | 4.8% | PASS |
| file_writes | `oltp_delete_insert` | 120.47ms | 108.85ms | 0.9× | 3.7% | PASS |
| file_writes | `oltp_write_only` | 90.45ms | 78.61ms | 0.9× | 4.6% | PASS |
| file_writes | `types_delete_insert` | 80.23ms | 64.83ms | 0.8× | 5.9% | PASS |
| file_writes | `oltp_read_write` | 142.21ms | 147.92ms | 1.0× | 3.6% | PASS |
| ac_reads | `oltp_point_select` | 42.93ms | 41.28ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_range_select` | 15.37ms | 15.13ms | 1.0× | 2.9% | PASS |
| ac_reads | `oltp_sum_range` | 13.28ms | 13.60ms | 1.0× | 2.3% | PASS |
| ac_reads | `oltp_order_range` | 2.63ms | 2.56ms | 1.0× | 2.5% | PASS |
| ac_reads | `oltp_distinct_range` | 3.16ms | 3.08ms | 1.0× | 2.3% | PASS |
| ac_reads | `oltp_index_scan` | 4.88ms | 5.45ms | 1.1× | 2.8% | PASS |
| ac_reads | `select_random_points` | 20.52ms | 19.90ms | 1.0× | 2.7% | PASS |
| ac_reads | `select_random_ranges` | 6.67ms | 6.64ms | 1.0× | 2.3% | PASS |
| ac_reads | `covering_index_scan` | 6.37ms | 7.91ms | 1.2× | 3.5% | PASS |
| ac_reads | `groupby_scan` | 22.23ms | 22.72ms | 1.0× | 0.9% | PASS |
| ac_reads | `index_join` | 7.14ms | 9.36ms | 1.3× | 4.7% | PASS |
| ac_reads | `index_join_scan` | 3.21ms | 4.99ms | 1.6× | 5.3% | PASS |
| ac_reads | `types_table_scan` | 718.19ms | 499.44ms | 0.7× | 1.7% | PASS |
| ac_reads | `table_scan` | 882.20ms | 575.74ms | 0.7× | 7.6% | PASS |
| ac_reads | `oltp_read_only` | 129.86ms | 126.14ms | 1.0× | 1.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.16ms | 32.37ms | 1.5× | 3.8% | PASS |
| ac_writes | `oltp_insert_ac` | 24.07ms | 42.83ms | 1.8× | 3.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.22ms | 55.86ms | 2.1× | 4.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.75ms | 36.31ms | 1.8× | 5.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.68ms | 44.85ms | 2.0× | 2.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.68ms | 43.16ms | 1.9× | 2.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.25ms | 38.27ms | 1.7× | 9.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.72ms | 50.63ms | 1.9× | 2.5% | PASS |

</details>

</details>

## Version-control latency

Wall time: 7m 7s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 30.97ms | 38.00ms | 81.5% | 1.3% | PASS |
| `status_dirty_many_tables` | 34.10ms | 42.00ms | 81.2% | 0.8% | PASS |
| `diff_regular_working_one_table` | 29.20ms | 33.00ms | 88.5% | 0.8% | PASS |
| `diff_regular_working_many_tables` | 38.30ms | 50.00ms | 76.6% | 1.0% | PASS |
| `diff_stat_working_many_tables` | 38.06ms | 48.00ms | 79.3% | 1.0% | PASS |
| `diff_schema_working_many_tables` | 38.23ms | 48.00ms | 79.6% | 1.1% | PASS |
| `branch_list_many_branches` | 21.47ms | 25.00ms | 85.9% | 1.1% | PASS |
| `branch_create_delete` | 24.16ms | 27.00ms | 89.5% | 1.0% | PASS |
| `at_literal_deep_history` | 22.89ms | 28.00ms | 81.7% | 1.2% | PASS |
| `diff_literal_deep_history` | 22.97ms | 28.00ms | 82.0% | 1.2% | PASS |
| `history_literal_deep_history` | 24.09ms | 30.00ms | 80.3% | 1.1% | PASS |
| `checkout_branch_clean` | 31.83ms | 43.00ms | 74.0% | 1.6% | PASS |
| `merge_data_no_conflicts` | 26.14ms | 33.00ms | 79.2% | 1.4% | PASS |
| `merge_data_secondary_index` | 871.56ms | 944.00ms | 92.3% | 0.4% | PASS |
| `merge_schema_no_conflicts` | 21.39ms | 24.00ms | 89.1% | 1.1% | PASS |
| `merge_data_conflicts` | 28.74ms | 33.00ms | 87.1% | 1.0% | PASS |
| `merge_data_conflicts_with_resolve` | 29.57ms | 34.00ms | 87.0% | 1.0% | PASS |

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
| copy_fsync | candidate | 466.467 | 456.587–575.784 | 40.210 | 214.38 | 107968301 |
| push_initial | candidate | 797.000 | 792.550–877.063 | 376.811 | 125.47 | 107956807 |
| clone_initial | candidate | 813.282 | 806.463–815.030 | 391.560 | 122.96 | 108475105 |
| push_noop | candidate | 0.872 | 0.793–0.912 | 0.363 | — | 0 |
| fetch_noop | candidate | 0.118 | 0.104–0.143 | 0.119 | — | 0 |
| push_incremental | candidate | 84.716 | 80.758–84.814 | 53.323 | 11.80 | 7909775 |
| fetch_incremental | candidate | 93.553 | 93.069–93.832 | 62.234 | 10.69 | 7910084 |
| pull_fast_forward | candidate | 94.567 | 89.907–94.938 | 62.536 | 10.57 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.47 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.32 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.82 | 0.075 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 41.82 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.82 | 10.741 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.82 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.82 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 4150.386 | 3674.566–4157.708 | 536.743 | 240.94 | 1087718066 |
| push_initial | candidate | 5789.298 | 5769.732–6706.891 | 3111.052 | 172.73 | 1079566310 |
| clone_initial | candidate | 4881.930 | 4872.873–4905.814 | 3361.637 | 204.84 | 1102407396 |
| push_noop | candidate | 0.443 | 0.367–0.450 | 0.214 | — | 0 |
| fetch_noop | candidate | 0.081 | 0.074–0.085 | 0.081 | — | 0 |
| push_incremental | candidate | 181.557 | 178.850–181.877 | 178.541 | 5.51 | 15806003 |
| fetch_incremental | candidate | 186.749 | 186.685–189.334 | 184.988 | 5.35 | 15806513 |
| pull_fast_forward | candidate | 187.624 | 187.146–189.477 | 184.297 | 5.33 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.73 | 2091.662 | 1087.622 | 263445 | 20541 |
| clone_initial | candidate | 131.77 | 2178.460 | 1133.868 | 284111 | 32259 |
| push_noop | candidate | 44.26 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.26 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.35 | 46.551 | 15.928 | 10069 | 313 |
| fetch_incremental | candidate | 50.49 | 62.131 | 15.928 | 13868 | 313 |
| pull_fast_forward | candidate | 50.39 | 62.134 | 16.978 | 13884 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
