# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-02 08:52 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261122.23.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/46830396795)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.11× | 1.1% | **PASS** |
| Writes | 1.64× | 1.1% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.89× | 1.0% | **PASS** |
| Writes | 1.19× | 1.8% | **PASS** |
| Autocommit writes | 1.98× | 2.5% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.12× | 1.1% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.07× | 1.1% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.11× | 2.0% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.16× | 1.0% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.56× | 1.1% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.65× | 1.5% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.68× | 1.1% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.65× | 1.1% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.92× | 1.1% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.91× | 1.6% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.76× | 0.9% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.97× | 1.0% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.32× | 1.8% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.37× | 2.0% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.02× | 1.7% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.05× | 1.7% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.07× | 1.4% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.02× | 1.3% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.01× | 1.0% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.11× | 1.0% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.11× | 1.8% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.17× | 2.7% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 1.64× | 1.7% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.00× | 3.6% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.40ms | 17.29ms | 1.1× | 1.7% | PASS |
| mem_reads | `oltp_range_select` | 7.71ms | 8.44ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_sum_range` | 7.09ms | 7.99ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_order_range` | 1.96ms | 2.07ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 2.63ms | 2.83ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_index_scan` | 2.78ms | 3.51ms | 1.3× | 1.1% | PASS |
| mem_reads | `select_random_points` | 10.47ms | 9.38ms | 0.9× | 1.1% | PASS |
| mem_reads | `select_random_ranges` | 3.16ms | 3.22ms | 1.0× | 1.3% | PASS |
| mem_reads | `covering_index_scan` | 4.78ms | 6.61ms | 1.4× | 0.5% | PASS |
| mem_reads | `groupby_scan` | 21.31ms | 22.43ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 4.25ms | 6.19ms | 1.5× | 1.4% | PASS |
| mem_reads | `index_join_scan` | 2.37ms | 4.24ms | 1.8× | 2.7% | PASS |
| mem_reads | `types_table_scan` | 755.09ms | 503.35ms | 0.7× | 0.2% | PASS |
| mem_reads | `table_scan` | 855.11ms | 581.63ms | 0.7× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 70.56ms | 78.94ms | 1.1× | 0.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 108.10ms | 158.49ms | 1.5× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 9.68ms | 15.89ms | 1.6× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 33.85ms | 59.20ms | 1.7× | 1.9% | PASS |
| mem_writes | `oltp_update_non_index` | 21.84ms | 34.08ms | 1.6× | 1.5% | PASS |
| mem_writes | `oltp_delete_insert` | 31.05ms | 46.70ms | 1.5× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 14.99ms | 27.48ms | 1.8× | 1.0% | PASS |
| mem_writes | `types_delete_insert` | 16.18ms | 19.59ms | 1.2× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 43.34ms | 64.04ms | 1.5× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 37.20ms | 22.61ms | 0.6× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 10.21ms | 9.20ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_sum_range` | 9.46ms | 8.83ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 2.26ms | 2.19ms | 1.0× | 1.8% | PASS |
| file_reads | `oltp_distinct_range` | 2.91ms | 2.93ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_index_scan` | 4.99ms | 4.08ms | 0.8× | 1.7% | PASS |
| file_reads | `select_random_points` | 12.68ms | 9.82ms | 0.8× | 1.7% | PASS |
| file_reads | `select_random_ranges` | 5.29ms | 3.71ms | 0.7× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 7.04ms | 7.20ms | 1.0× | 0.7% | PASS |
| file_reads | `groupby_scan` | 22.20ms | 22.58ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 5.33ms | 6.23ms | 1.2× | 1.7% | PASS |
| file_reads | `index_join_scan` | 2.57ms | 4.23ms | 1.6× | 2.9% | PASS |
| file_reads | `types_table_scan` | 756.20ms | 503.97ms | 0.7× | 0.2% | PASS |
| file_reads | `table_scan` | 853.97ms | 580.00ms | 0.7× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 100.17ms | 85.41ms | 0.9× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 117.31ms | 168.87ms | 1.4× | 0.9% | PASS |
| file_writes | `oltp_insert` | 12.87ms | 18.33ms | 1.4× | 1.6% | PASS |
| file_writes | `oltp_update_index` | 47.09ms | 69.44ms | 1.5× | 1.8% | PASS |
| file_writes | `oltp_update_non_index` | 33.44ms | 39.36ms | 1.2× | 1.8% | PASS |
| file_writes | `oltp_delete_insert` | 40.82ms | 52.78ms | 1.3× | 2.2% | PASS |
| file_writes | `oltp_write_only` | 25.22ms | 34.42ms | 1.4× | 2.0% | PASS |
| file_writes | `types_delete_insert` | 23.58ms | 24.31ms | 1.0× | 1.7% | PASS |
| file_writes | `oltp_read_write` | 53.89ms | 71.22ms | 1.3× | 2.1% | PASS |
| ac_reads | `oltp_point_select` | 21.97ms | 21.82ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_range_select` | 7.87ms | 8.79ms | 1.1× | 4.3% | PASS |
| ac_reads | `oltp_sum_range` | 7.63ms | 8.41ms | 1.1× | 2.0% | PASS |
| ac_reads | `oltp_order_range` | 2.08ms | 2.13ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_distinct_range` | 2.78ms | 2.89ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 3.58ms | 4.10ms | 1.1× | 1.8% | PASS |
| ac_reads | `select_random_points` | 11.36ms | 9.95ms | 0.9× | 1.9% | PASS |
| ac_reads | `select_random_ranges` | 3.88ms | 3.72ms | 1.0× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 5.56ms | 7.15ms | 1.3× | 0.6% | PASS |
| ac_reads | `groupby_scan` | 21.74ms | 22.49ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 4.68ms | 6.30ms | 1.3× | 1.4% | PASS |
| ac_reads | `index_join_scan` | 2.56ms | 4.31ms | 1.7× | 2.3% | PASS |
| ac_reads | `types_table_scan` | 757.30ms | 504.49ms | 0.7× | 0.3% | PASS |
| ac_reads | `table_scan` | 856.00ms | 579.44ms | 0.7× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 80.49ms | 85.77ms | 1.1× | 0.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.37ms | 12.92ms | 1.5× | 1.3% | PASS |
| ac_writes | `oltp_insert_ac` | 9.44ms | 19.10ms | 2.0× | 1.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.09ms | 27.45ms | 2.7× | 1.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.57ms | 16.07ms | 1.9× | 1.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.27ms | 21.73ms | 2.3× | 2.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.36ms | 21.16ms | 2.3× | 1.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.35ms | 16.44ms | 2.0× | 3.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.66ms | 25.49ms | 2.2× | 2.7% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.19ms | 24.55ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_range_select` | 12.51ms | 11.54ms | 0.9× | 0.9% | PASS |
| mem_reads | `oltp_sum_range` | 12.50ms | 11.02ms | 0.9× | 1.4% | PASS |
| mem_reads | `oltp_order_range` | 2.53ms | 2.51ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.20ms | 3.25ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.95ms | 4.77ms | 1.6× | 1.8% | PASS |
| mem_reads | `select_random_points` | 18.67ms | 17.20ms | 0.9× | 0.8% | PASS |
| mem_reads | `select_random_ranges` | 4.92ms | 4.56ms | 0.9× | 1.1% | PASS |
| mem_reads | `covering_index_scan` | 4.84ms | 7.08ms | 1.5× | 0.7% | PASS |
| mem_reads | `groupby_scan` | 23.77ms | 24.27ms | 1.0× | 0.3% | PASS |
| mem_reads | `index_join` | 9.39ms | 7.56ms | 0.8× | 1.6% | PASS |
| mem_reads | `index_join_scan` | 2.80ms | 5.45ms | 1.9× | 1.6% | PASS |
| mem_reads | `types_table_scan` | 775.68ms | 580.81ms | 0.7× | 0.6% | PASS |
| mem_reads | `table_scan` | 891.00ms | 651.00ms | 0.7× | 2.1% | PASS |
| mem_reads | `oltp_read_only` | 93.17ms | 94.65ms | 1.0× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 147.53ms | 197.08ms | 1.3× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 11.55ms | 23.31ms | 2.0× | 1.2% | PASS |
| mem_writes | `oltp_update_index` | 46.46ms | 91.51ms | 2.0× | 1.6% | PASS |
| mem_writes | `oltp_update_non_index` | 33.67ms | 55.39ms | 1.6× | 1.2% | PASS |
| mem_writes | `oltp_delete_insert` | 38.16ms | 66.16ms | 1.7× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 19.75ms | 37.98ms | 1.9× | 1.6% | PASS |
| mem_writes | `types_delete_insert` | 26.92ms | 32.21ms | 1.2× | 1.9% | PASS |
| mem_writes | `oltp_read_write` | 66.12ms | 91.56ms | 1.4× | 1.6% | PASS |
| file_reads | `oltp_point_select` | 47.21ms | 29.93ms | 0.6× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 13.97ms | 11.95ms | 0.9× | 1.5% | PASS |
| file_reads | `oltp_sum_range` | 14.19ms | 11.58ms | 0.8× | 1.7% | PASS |
| file_reads | `oltp_order_range` | 2.71ms | 2.54ms | 0.9× | 2.2% | PASS |
| file_reads | `oltp_distinct_range` | 3.40ms | 3.26ms | 1.0× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 5.14ms | 5.15ms | 1.0× | 1.9% | PASS |
| file_reads | `select_random_points` | 20.74ms | 17.35ms | 0.8× | 1.6% | PASS |
| file_reads | `select_random_ranges` | 7.01ms | 5.06ms | 0.7× | 1.7% | PASS |
| file_reads | `covering_index_scan` | 7.09ms | 7.59ms | 1.1× | 0.9% | PASS |
| file_reads | `groupby_scan` | 24.04ms | 24.52ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 10.87ms | 8.23ms | 0.8× | 2.3% | PASS |
| file_reads | `index_join_scan` | 3.12ms | 5.71ms | 1.8× | 2.6% | PASS |
| file_reads | `types_table_scan` | 780.09ms | 583.28ms | 0.7× | 0.9% | PASS |
| file_reads | `table_scan` | 887.24ms | 653.70ms | 0.7× | 1.8% | PASS |
| file_reads | `oltp_read_only` | 132.32ms | 105.71ms | 0.8× | 1.3% | PASS |
| file_writes | `oltp_bulk_insert` | 163.96ms | 213.26ms | 1.3× | 0.8% | PASS |
| file_writes | `oltp_insert` | 16.00ms | 29.34ms | 1.8× | 2.1% | PASS |
| file_writes | `oltp_update_index` | 70.16ms | 114.41ms | 1.6× | 1.8% | PASS |
| file_writes | `oltp_update_non_index` | 55.39ms | 70.92ms | 1.3× | 2.2% | PASS |
| file_writes | `oltp_delete_insert` | 62.70ms | 84.28ms | 1.3× | 1.6% | PASS |
| file_writes | `oltp_write_only` | 37.41ms | 50.62ms | 1.4× | 2.6% | PASS |
| file_writes | `types_delete_insert` | 45.17ms | 42.23ms | 0.9× | 3.2% | PASS |
| file_writes | `oltp_read_write` | 85.11ms | 102.88ms | 1.2× | 1.8% | PASS |
| ac_reads | `oltp_point_select` | 32.37ms | 29.72ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 13.24ms | 12.09ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_sum_range` | 13.42ms | 11.59ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 2.66ms | 2.56ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 3.33ms | 3.28ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 3.78ms | 5.22ms | 1.4× | 1.7% | PASS |
| ac_reads | `select_random_points` | 20.16ms | 17.72ms | 0.9× | 1.3% | PASS |
| ac_reads | `select_random_ranges` | 5.84ms | 5.05ms | 0.9× | 1.3% | PASS |
| ac_reads | `covering_index_scan` | 5.67ms | 7.71ms | 1.4× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 24.15ms | 24.71ms | 1.0× | 0.5% | PASS |
| ac_reads | `index_join` | 10.39ms | 8.23ms | 0.8× | 1.9% | PASS |
| ac_reads | `index_join_scan` | 3.07ms | 5.74ms | 1.9× | 3.5% | PASS |
| ac_reads | `types_table_scan` | 781.48ms | 583.25ms | 0.7× | 0.8% | PASS |
| ac_reads | `table_scan` | 903.36ms | 655.05ms | 0.7× | 2.5% | PASS |
| ac_reads | `oltp_read_only` | 110.67ms | 106.64ms | 1.0× | 1.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.57ms | 13.56ms | 1.4× | 4.1% | PASS |
| ac_writes | `oltp_insert_ac` | 10.67ms | 19.91ms | 1.9× | 2.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.98ms | 33.77ms | 3.1× | 1.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.18ms | 17.90ms | 1.9× | 2.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.85ms | 28.34ms | 2.6× | 2.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.43ms | 25.91ms | 2.5× | 2.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.76ms | 18.45ms | 1.9× | 3.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 14.57ms | 31.47ms | 2.2× | 2.1% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.61ms | 20.50ms | 1.0× | 2.3% | PASS |
| mem_reads | `oltp_range_select` | 8.20ms | 8.62ms | 1.1× | 2.7% | PASS |
| mem_reads | `oltp_sum_range` | 7.84ms | 8.35ms | 1.1× | 3.5% | PASS |
| mem_reads | `oltp_order_range` | 1.82ms | 1.96ms | 1.1× | 2.0% | PASS |
| mem_reads | `oltp_distinct_range` | 2.32ms | 2.43ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_index_scan` | 2.27ms | 3.55ms | 1.6× | 1.7% | PASS |
| mem_reads | `select_random_points` | 11.98ms | 12.07ms | 1.0× | 2.2% | PASS |
| mem_reads | `select_random_ranges` | 3.63ms | 3.56ms | 1.0× | 3.2% | PASS |
| mem_reads | `covering_index_scan` | 3.85ms | 5.36ms | 1.4× | 1.1% | PASS |
| mem_reads | `groupby_scan` | 18.51ms | 18.73ms | 1.0× | 1.0% | PASS |
| mem_reads | `index_join` | 6.80ms | 5.76ms | 0.8× | 3.6% | PASS |
| mem_reads | `index_join_scan` | 1.99ms | 4.32ms | 2.2× | 2.6% | PASS |
| mem_reads | `types_table_scan` | 641.22ms | 458.22ms | 0.7× | 0.4% | PASS |
| mem_reads | `table_scan` | 723.04ms | 522.71ms | 0.7× | 0.5% | PASS |
| mem_reads | `oltp_read_only` | 69.97ms | 71.27ms | 1.0× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 137.86ms | 189.28ms | 1.4× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 10.48ms | 21.40ms | 2.0× | 0.5% | PASS |
| mem_writes | `oltp_update_index` | 37.09ms | 73.41ms | 2.0× | 1.1% | PASS |
| mem_writes | `oltp_update_non_index` | 28.64ms | 46.17ms | 1.6× | 1.2% | PASS |
| mem_writes | `oltp_delete_insert` | 30.51ms | 55.27ms | 1.8× | 0.7% | PASS |
| mem_writes | `oltp_write_only` | 16.56ms | 32.87ms | 2.0× | 1.5% | PASS |
| mem_writes | `types_delete_insert` | 22.47ms | 26.28ms | 1.2× | 1.6% | PASS |
| mem_writes | `oltp_read_write` | 49.67ms | 70.87ms | 1.4× | 1.4% | PASS |
| file_reads | `oltp_point_select` | 72.12ms | 33.86ms | 0.5× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 14.36ms | 10.05ms | 0.7× | 0.9% | PASS |
| file_reads | `oltp_sum_range` | 14.07ms | 9.75ms | 0.7× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 2.56ms | 2.17ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_distinct_range` | 3.04ms | 2.62ms | 0.9× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 7.85ms | 5.12ms | 0.7× | 1.0% | PASS |
| file_reads | `select_random_points` | 18.53ms | 13.35ms | 0.7× | 1.2% | PASS |
| file_reads | `select_random_ranges` | 9.35ms | 5.01ms | 0.5× | 1.0% | PASS |
| file_reads | `covering_index_scan` | 9.55ms | 7.09ms | 0.7× | 1.4% | PASS |
| file_reads | `groupby_scan` | 19.50ms | 18.84ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 10.03ms | 7.19ms | 0.7× | 1.6% | PASS |
| file_reads | `index_join_scan` | 3.04ms | 4.39ms | 1.4× | 0.9% | PASS |
| file_reads | `types_table_scan` | 642.09ms | 459.15ms | 0.7× | 0.4% | PASS |
| file_reads | `table_scan` | 721.49ms | 524.74ms | 0.7× | 0.6% | PASS |
| file_reads | `oltp_read_only` | 144.07ms | 90.15ms | 0.6× | 0.5% | PASS |
| file_writes | `oltp_bulk_insert` | 200.41ms | 249.00ms | 1.2× | 2.2% | PASS |
| file_writes | `oltp_insert` | 19.20ms | 37.21ms | 1.9× | 0.6% | PASS |
| file_writes | `oltp_update_index` | 139.42ms | 152.25ms | 1.1× | 1.4% | PASS |
| file_writes | `oltp_update_non_index` | 120.64ms | 100.01ms | 0.8× | 3.5% | PASS |
| file_writes | `oltp_delete_insert` | 141.94ms | 117.83ms | 0.8× | 1.3% | PASS |
| file_writes | `oltp_write_only` | 102.61ms | 80.29ms | 0.8× | 2.2% | PASS |
| file_writes | `types_delete_insert` | 102.02ms | 61.45ms | 0.6× | 1.7% | PASS |
| file_writes | `oltp_read_write` | 142.47ms | 120.05ms | 0.8× | 1.8% | PASS |
| ac_reads | `oltp_point_select` | 36.72ms | 33.44ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_range_select` | 10.41ms | 10.06ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_sum_range` | 10.08ms | 9.78ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 2.11ms | 2.18ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 2.59ms | 2.61ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 4.15ms | 5.13ms | 1.2× | 1.1% | PASS |
| ac_reads | `select_random_points` | 14.30ms | 13.42ms | 0.9× | 1.1% | PASS |
| ac_reads | `select_random_ranges` | 5.60ms | 5.04ms | 0.9× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 5.69ms | 7.05ms | 1.2× | 1.0% | PASS |
| ac_reads | `groupby_scan` | 18.87ms | 18.89ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 7.84ms | 7.22ms | 0.9× | 2.1% | PASS |
| ac_reads | `index_join_scan` | 2.65ms | 4.42ms | 1.7× | 1.2% | PASS |
| ac_reads | `types_table_scan` | 641.30ms | 458.69ms | 0.7× | 0.4% | PASS |
| ac_reads | `table_scan` | 721.21ms | 524.17ms | 0.7× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 94.83ms | 89.58ms | 0.9× | 0.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 25.75ms | 29.98ms | 1.2× | 0.7% | PASS |
| ac_writes | `oltp_insert_ac` | 27.64ms | 43.13ms | 1.6× | 3.4% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.76ms | 59.68ms | 2.2× | 1.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 24.00ms | 34.41ms | 1.4× | 2.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 27.25ms | 46.33ms | 1.7× | 2.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.67ms | 45.61ms | 1.7× | 1.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.68ms | 34.94ms | 1.8× | 1.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.54ms | 48.55ms | 1.6× | 3.7% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.45ms | 31.65ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_range_select` | 17.39ms | 20.55ms | 1.2× | 0.8% | PASS |
| mem_reads | `oltp_sum_range` | 16.18ms | 18.52ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_order_range` | 3.39ms | 3.76ms | 1.1× | 1.6% | PASS |
| mem_reads | `oltp_distinct_range` | 4.34ms | 4.80ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 4.11ms | 5.49ms | 1.3× | 1.3% | PASS |
| mem_reads | `select_random_points` | 26.56ms | 27.25ms | 1.0× | 1.0% | PASS |
| mem_reads | `select_random_ranges` | 6.45ms | 7.51ms | 1.2× | 1.0% | PASS |
| mem_reads | `covering_index_scan` | 6.53ms | 9.46ms | 1.4× | 0.8% | PASS |
| mem_reads | `groupby_scan` | 35.72ms | 37.47ms | 1.0× | 0.6% | PASS |
| mem_reads | `index_join` | 7.10ms | 10.13ms | 1.4× | 1.1% | PASS |
| mem_reads | `index_join_scan` | 3.44ms | 5.64ms | 1.6× | 1.3% | PASS |
| mem_reads | `types_table_scan` | 1.00s | 766.53ms | 0.8× | 0.9% | PASS |
| mem_reads | `table_scan` | 1.13s | 844.82ms | 0.7× | 1.0% | PASS |
| mem_reads | `oltp_read_only` | 130.91ms | 149.04ms | 1.1× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 203.50ms | 260.35ms | 1.3× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 16.32ms | 27.97ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 56.87ms | 105.11ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 41.92ms | 67.08ms | 1.6× | 1.4% | PASS |
| mem_writes | `oltp_delete_insert` | 41.98ms | 77.29ms | 1.8× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 22.54ms | 45.21ms | 2.0× | 1.4% | PASS |
| mem_writes | `types_delete_insert` | 27.21ms | 40.42ms | 1.5× | 0.9% | PASS |
| mem_writes | `oltp_read_write` | 87.00ms | 127.03ms | 1.5× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 58.08ms | 38.33ms | 0.7× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 20.86ms | 21.64ms | 1.0× | 0.8% | PASS |
| file_reads | `oltp_sum_range` | 19.59ms | 19.44ms | 1.0× | 0.8% | PASS |
| file_reads | `oltp_order_range` | 3.80ms | 3.83ms | 1.0× | 1.8% | PASS |
| file_reads | `oltp_distinct_range` | 4.78ms | 4.92ms | 1.0× | 1.9% | PASS |
| file_reads | `oltp_index_scan` | 7.29ms | 6.34ms | 0.9× | 1.7% | PASS |
| file_reads | `select_random_points` | 29.58ms | 27.85ms | 0.9× | 1.0% | PASS |
| file_reads | `select_random_ranges` | 9.70ms | 8.31ms | 0.9× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 9.76ms | 10.40ms | 1.1× | 1.3% | PASS |
| file_reads | `groupby_scan` | 35.76ms | 37.40ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 9.10ms | 10.81ms | 1.2× | 1.2% | PASS |
| file_reads | `index_join_scan` | 3.92ms | 5.93ms | 1.5× | 1.3% | PASS |
| file_reads | `types_table_scan` | 998.45ms | 771.01ms | 0.8× | 0.5% | PASS |
| file_reads | `table_scan` | 1.23s | 868.64ms | 0.7× | 2.4% | PASS |
| file_reads | `oltp_read_only` | 179.68ms | 162.07ms | 0.9× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 267.21ms | 325.82ms | 1.2× | 1.5% | PASS |
| file_writes | `oltp_insert` | 33.47ms | 49.41ms | 1.5× | 3.7% | PASS |
| file_writes | `oltp_update_index` | 175.79ms | 178.71ms | 1.0× | 1.3% | PASS |
| file_writes | `oltp_update_non_index` | 146.54ms | 121.34ms | 0.8× | 0.8% | PASS |
| file_writes | `oltp_delete_insert` | 145.83ms | 142.61ms | 1.0× | 1.2% | PASS |
| file_writes | `oltp_write_only` | 105.51ms | 100.89ms | 1.0× | 2.2% | PASS |
| file_writes | `types_delete_insert` | 95.13ms | 81.49ms | 0.9× | 6.4% | PASS |
| file_writes | `oltp_read_write` | 168.73ms | 179.85ms | 1.1× | 2.0% | PASS |
| ac_reads | `oltp_point_select` | 38.23ms | 38.53ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_range_select` | 18.88ms | 21.64ms | 1.1× | 0.7% | PASS |
| ac_reads | `oltp_sum_range` | 17.64ms | 19.55ms | 1.1× | 1.0% | PASS |
| ac_reads | `oltp_order_range` | 3.64ms | 3.90ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_distinct_range` | 4.55ms | 4.94ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 5.49ms | 6.38ms | 1.2× | 1.1% | PASS |
| ac_reads | `select_random_points` | 27.84ms | 27.82ms | 1.0× | 1.0% | PASS |
| ac_reads | `select_random_ranges` | 7.61ms | 8.22ms | 1.1× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 7.62ms | 10.22ms | 1.3× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 35.57ms | 37.45ms | 1.1× | 0.7% | PASS |
| ac_reads | `index_join` | 8.07ms | 10.82ms | 1.3× | 0.8% | PASS |
| ac_reads | `index_join_scan` | 3.69ms | 5.86ms | 1.6× | 1.5% | PASS |
| ac_reads | `types_table_scan` | 973.08ms | 755.32ms | 0.8× | 0.4% | PASS |
| ac_reads | `table_scan` | 1.13s | 842.15ms | 0.7× | 1.2% | PASS |
| ac_reads | `oltp_read_only` | 147.31ms | 159.02ms | 1.1× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 28.01ms | 37.33ms | 1.3× | 2.2% | PASS |
| ac_writes | `oltp_insert_ac` | 30.51ms | 60.41ms | 2.0× | 2.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 31.53ms | 79.43ms | 2.5× | 4.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 28.27ms | 50.33ms | 1.8× | 2.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 29.86ms | 68.45ms | 2.3× | 5.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 29.86ms | 61.90ms | 2.1× | 3.6% | PASS |
| ac_writes | `types_delete_insert_ac` | 27.99ms | 53.76ms | 1.9× | 4.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 34.94ms | 74.52ms | 2.1× | 3.6% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 28s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 32.15ms | 38.00ms | 84.6% | 1.3% | PASS |
| `status_dirty_many_tables` | 36.06ms | 42.00ms | 85.9% | 1.0% | PASS |
| `diff_regular_working_one_table` | 31.11ms | 33.00ms | 94.3% | 1.0% | PASS |
| `diff_regular_working_many_tables` | 40.73ms | 50.00ms | 81.5% | 1.0% | PASS |
| `diff_stat_working_many_tables` | 40.93ms | 48.00ms | 85.3% | 1.2% | PASS |
| `diff_schema_working_many_tables` | 41.19ms | 48.00ms | 85.8% | 1.3% | PASS |
| `branch_list_many_branches` | 23.44ms | 25.00ms | 93.8% | 1.0% | PASS |
| `branch_create_delete` | 25.90ms | 27.00ms | 95.9% | 1.6% | PASS |
| `at_literal_deep_history` | 25.38ms | 28.00ms | 90.7% | 1.8% | PASS |
| `diff_literal_deep_history` | 25.87ms | 28.00ms | 92.4% | 1.6% | PASS |
| `history_literal_deep_history` | 26.56ms | 30.00ms | 88.5% | 1.3% | PASS |
| `checkout_branch_clean` | 32.70ms | 43.00ms | 76.0% | 1.1% | PASS |
| `merge_data_no_conflicts` | 28.77ms | 33.00ms | 87.2% | 1.6% | PASS |
| `merge_data_secondary_index` | 874.52ms | 944.00ms | 92.6% | 0.5% | PASS |
| `merge_schema_no_conflicts` | 22.86ms | 24.00ms | 95.3% | 1.5% | PASS |
| `merge_data_conflicts` | 31.54ms | 33.00ms | 95.6% | 1.2% | PASS |
| `merge_data_conflicts_with_resolve` | 32.44ms | 34.00ms | 95.4% | 1.1% | PASS |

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
| copy_fsync | candidate | 60.631 | 57.207–61.951 | 38.885 | 1649.32 | 107968301 |
| push_initial | candidate | 503.310 | 502.078–507.533 | 487.140 | 198.68 | 107956807 |
| clone_initial | candidate | 530.355 | 529.258–531.501 | 506.531 | 188.55 | 108475105 |
| push_noop | candidate | 0.669 | 0.594–5.483 | 0.367 | — | 0 |
| fetch_noop | candidate | 0.178 | 0.147–0.197 | 0.180 | — | 0 |
| push_incremental | candidate | 64.899 | 64.463–67.082 | 62.143 | 15.41 | 7909775 |
| fetch_incremental | candidate | 77.830 | 76.294–78.310 | 74.987 | 12.85 | 7910084 |
| pull_fast_forward | candidate | 77.876 | 77.769–80.902 | 74.953 | 12.84 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.33 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.30 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.91 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.91 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.91 | 10.738 | 7.910 | 1374 | 125 |
| fetch_incremental | candidate | 41.91 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.91 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 4159.408 | 4156.494–4169.060 | 579.094 | 240.42 | 1087718066 |
| push_initial | candidate | 6040.379 | 5985.148–6858.744 | 3328.591 | 165.55 | 1079566310 |
| clone_initial | candidate | 4915.297 | 4435.447–4924.261 | 3552.658 | 203.45 | 1102407396 |
| push_noop | candidate | 0.487 | 0.432–0.488 | 0.251 | — | 0 |
| fetch_noop | candidate | 0.086 | 0.078–0.096 | 0.088 | — | 0 |
| push_incremental | candidate | 178.998 | 175.291–182.675 | 176.934 | 5.59 | 15806003 |
| fetch_incremental | candidate | 184.726 | 180.603–186.477 | 181.613 | 5.41 | 15806513 |
| pull_fast_forward | candidate | 193.600 | 184.583–194.787 | 189.913 | 5.17 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 136.12 | 2091.130 | 1087.622 | 263315 | 20541 |
| clone_initial | candidate | 131.83 | 2177.928 | 1133.868 | 283981 | 32259 |
| push_noop | candidate | 44.18 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.18 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.44 | 46.010 | 15.928 | 9937 | 313 |
| fetch_incremental | candidate | 50.52 | 61.590 | 15.928 | 13736 | 313 |
| pull_fast_forward | candidate | 50.61 | 61.593 | 16.978 | 13752 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
