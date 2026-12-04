# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-04 20:12 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/47395898217)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.09× | 1.6% | **PASS** |
| Writes | 1.64× | 1.4% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.86× | 1.8% | **PASS** |
| Writes | 1.24× | 2.4% | **PASS** |
| Autocommit writes | 2.00× | 2.8% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.11× | 1.3% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.07× | 1.3% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.06× | 2.1% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.12× | 2.4% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.58× | 1.4% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.68× | 1.4% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.71× | 1.8% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.60× | 1.3% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.91× | 1.8% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.91× | 1.6% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.80× | 1.7% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.81× | 2.1% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.30× | 2.8% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.37× | 1.8% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.30× | 1.9% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 0.99× | 3.8% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.07× | 1.3% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.01× | 1.6% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.00× | 1.5% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.05× | 2.2% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.09× | 1.8% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.12× | 1.7% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 1.99× | 5.1% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 1.82× | 3.9% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.54ms | 17.35ms | 1.1× | 1.7% | PASS |
| mem_reads | `oltp_range_select` | 7.94ms | 8.59ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_sum_range` | 7.40ms | 8.25ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_order_range` | 2.01ms | 2.11ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 2.51ms | 2.77ms | 1.1× | 2.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.65ms | 3.27ms | 1.2× | 1.8% | PASS |
| mem_reads | `select_random_points` | 9.94ms | 9.04ms | 0.9× | 2.5% | PASS |
| mem_reads | `select_random_ranges` | 3.00ms | 3.10ms | 1.0× | 2.6% | PASS |
| mem_reads | `covering_index_scan` | 4.78ms | 6.56ms | 1.4× | 0.7% | PASS |
| mem_reads | `groupby_scan` | 21.64ms | 22.47ms | 1.0× | 0.8% | PASS |
| mem_reads | `index_join` | 4.02ms | 5.63ms | 1.4× | 1.0% | PASS |
| mem_reads | `index_join_scan` | 2.08ms | 3.57ms | 1.7× | 3.3% | PASS |
| mem_reads | `types_table_scan` | 757.97ms | 503.35ms | 0.7× | 0.2% | PASS |
| mem_reads | `table_scan` | 853.53ms | 580.33ms | 0.7× | 0.3% | PASS |
| mem_reads | `oltp_read_only` | 70.22ms | 78.67ms | 1.1× | 0.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 108.20ms | 156.62ms | 1.4× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 9.67ms | 15.66ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 32.85ms | 58.63ms | 1.8× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 21.46ms | 33.72ms | 1.6× | 2.2% | PASS |
| mem_writes | `oltp_delete_insert` | 28.97ms | 44.34ms | 1.5× | 1.6% | PASS |
| mem_writes | `oltp_write_only` | 13.66ms | 26.29ms | 1.9× | 2.6% | PASS |
| mem_writes | `types_delete_insert` | 16.06ms | 19.72ms | 1.2× | 1.6% | PASS |
| mem_writes | `oltp_read_write` | 43.87ms | 65.05ms | 1.5× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 37.04ms | 22.58ms | 0.6× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 9.73ms | 8.96ms | 0.9× | 2.3% | PASS |
| file_reads | `oltp_sum_range` | 9.17ms | 8.56ms | 0.9× | 1.8% | PASS |
| file_reads | `oltp_order_range` | 2.17ms | 2.11ms | 1.0× | 2.7% | PASS |
| file_reads | `oltp_distinct_range` | 2.79ms | 2.83ms | 1.0× | 2.4% | PASS |
| file_reads | `oltp_index_scan` | 4.86ms | 3.83ms | 0.8× | 2.4% | PASS |
| file_reads | `select_random_points` | 11.47ms | 8.85ms | 0.8× | 4.2% | PASS |
| file_reads | `select_random_ranges` | 5.13ms | 3.54ms | 0.7× | 2.1% | PASS |
| file_reads | `covering_index_scan` | 7.04ms | 7.09ms | 1.0× | 0.6% | PASS |
| file_reads | `groupby_scan` | 22.03ms | 22.52ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 5.34ms | 6.17ms | 1.2× | 1.7% | PASS |
| file_reads | `index_join_scan` | 2.59ms | 4.22ms | 1.6× | 3.0% | PASS |
| file_reads | `types_table_scan` | 758.67ms | 502.82ms | 0.7× | 0.3% | PASS |
| file_reads | `table_scan` | 851.95ms | 576.02ms | 0.7× | 0.4% | PASS |
| file_reads | `oltp_read_only` | 99.59ms | 84.78ms | 0.9× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 117.69ms | 166.42ms | 1.4× | 1.2% | PASS |
| file_writes | `oltp_insert` | 12.76ms | 17.65ms | 1.4× | 2.0% | PASS |
| file_writes | `oltp_update_index` | 44.85ms | 64.44ms | 1.4× | 2.6% | PASS |
| file_writes | `oltp_update_non_index` | 32.56ms | 37.72ms | 1.2× | 4.1% | PASS |
| file_writes | `oltp_delete_insert` | 39.02ms | 50.48ms | 1.3× | 3.3% | PASS |
| file_writes | `oltp_write_only` | 24.90ms | 33.49ms | 1.3× | 3.5% | PASS |
| file_writes | `types_delete_insert` | 23.52ms | 23.90ms | 1.0× | 2.7% | PASS |
| file_writes | `oltp_read_write` | 53.44ms | 68.96ms | 1.3× | 2.9% | PASS |
| ac_reads | `oltp_point_select` | 22.34ms | 22.35ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 8.11ms | 8.82ms | 1.1× | 3.6% | PASS |
| ac_reads | `oltp_sum_range` | 7.06ms | 8.29ms | 1.2× | 4.2% | PASS |
| ac_reads | `oltp_order_range` | 2.08ms | 2.16ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 2.79ms | 2.91ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 3.44ms | 3.86ms | 1.1× | 3.1% | PASS |
| ac_reads | `select_random_points` | 10.82ms | 9.66ms | 0.9× | 3.3% | PASS |
| ac_reads | `select_random_ranges` | 3.82ms | 3.61ms | 0.9× | 2.2% | PASS |
| ac_reads | `covering_index_scan` | 5.59ms | 7.14ms | 1.3× | 0.5% | PASS |
| ac_reads | `groupby_scan` | 21.95ms | 22.51ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 4.77ms | 6.43ms | 1.3× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 2.57ms | 4.27ms | 1.7× | 2.5% | PASS |
| ac_reads | `types_table_scan` | 755.53ms | 501.30ms | 0.7× | 0.3% | PASS |
| ac_reads | `table_scan` | 854.62ms | 578.55ms | 0.7× | 0.4% | PASS |
| ac_reads | `oltp_read_only` | 78.40ms | 84.70ms | 1.1× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.48ms | 13.00ms | 1.5× | 1.5% | PASS |
| ac_writes | `oltp_insert_ac` | 9.59ms | 19.34ms | 2.0× | 1.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.53ms | 28.37ms | 2.7× | 2.3% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.69ms | 16.29ms | 1.9× | 1.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.49ms | 21.82ms | 2.3× | 2.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.59ms | 21.52ms | 2.2× | 1.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.47ms | 16.65ms | 2.0× | 2.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.01ms | 25.82ms | 2.1× | 1.3% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.01ms | 25.54ms | 0.9× | 1.6% | PASS |
| mem_reads | `oltp_range_select` | 12.94ms | 11.78ms | 0.9× | 1.3% | PASS |
| mem_reads | `oltp_sum_range` | 12.79ms | 11.25ms | 0.9× | 1.3% | PASS |
| mem_reads | `oltp_order_range` | 2.54ms | 2.52ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.19ms | 3.23ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 2.94ms | 4.76ms | 1.6× | 1.7% | PASS |
| mem_reads | `select_random_points` | 19.08ms | 17.53ms | 0.9× | 1.8% | PASS |
| mem_reads | `select_random_ranges` | 4.95ms | 4.61ms | 0.9× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 4.85ms | 7.22ms | 1.5× | 0.7% | PASS |
| mem_reads | `groupby_scan` | 24.18ms | 24.73ms | 1.0× | 0.6% | PASS |
| mem_reads | `index_join` | 9.77ms | 8.12ms | 0.8× | 1.6% | PASS |
| mem_reads | `index_join_scan` | 2.84ms | 5.69ms | 2.0× | 2.3% | PASS |
| mem_reads | `types_table_scan` | 782.91ms | 583.61ms | 0.7× | 1.2% | PASS |
| mem_reads | `table_scan` | 874.13ms | 653.60ms | 0.7× | 1.3% | PASS |
| mem_reads | `oltp_read_only` | 98.56ms | 98.56ms | 1.0× | 1.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 148.31ms | 200.79ms | 1.4× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 11.73ms | 24.73ms | 2.1× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 48.27ms | 97.98ms | 2.0× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 35.43ms | 58.20ms | 1.6× | 1.5% | PASS |
| mem_writes | `oltp_delete_insert` | 40.34ms | 71.67ms | 1.8× | 1.3% | PASS |
| mem_writes | `oltp_write_only` | 20.90ms | 41.39ms | 2.0× | 1.4% | PASS |
| mem_writes | `types_delete_insert` | 28.98ms | 34.83ms | 1.2× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 72.40ms | 98.34ms | 1.4× | 1.8% | PASS |
| file_reads | `oltp_point_select` | 48.45ms | 30.61ms | 0.6× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 14.76ms | 12.31ms | 0.8× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 15.03ms | 11.85ms | 0.8× | 2.4% | PASS |
| file_reads | `oltp_order_range` | 2.81ms | 2.62ms | 0.9× | 2.1% | PASS |
| file_reads | `oltp_distinct_range` | 3.52ms | 3.35ms | 1.0× | 1.7% | PASS |
| file_reads | `oltp_index_scan` | 5.24ms | 5.35ms | 1.0× | 1.3% | PASS |
| file_reads | `select_random_points` | 22.05ms | 17.99ms | 0.8× | 1.6% | PASS |
| file_reads | `select_random_ranges` | 7.21ms | 5.18ms | 0.7× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 7.14ms | 7.79ms | 1.1× | 0.9% | PASS |
| file_reads | `groupby_scan` | 24.30ms | 24.77ms | 1.0× | 0.4% | PASS |
| file_reads | `index_join` | 11.32ms | 8.51ms | 0.8× | 1.6% | PASS |
| file_reads | `index_join_scan` | 3.19ms | 5.70ms | 1.8× | 2.7% | PASS |
| file_reads | `types_table_scan` | 787.25ms | 586.89ms | 0.7× | 1.5% | PASS |
| file_reads | `table_scan` | 932.35ms | 659.05ms | 0.7× | 5.8% | PASS |
| file_reads | `oltp_read_only` | 139.49ms | 109.14ms | 0.8× | 1.6% | PASS |
| file_writes | `oltp_bulk_insert` | 163.54ms | 213.53ms | 1.3× | 0.7% | PASS |
| file_writes | `oltp_insert` | 15.74ms | 29.52ms | 1.9× | 1.6% | PASS |
| file_writes | `oltp_update_index` | 72.10ms | 116.86ms | 1.6× | 1.6% | PASS |
| file_writes | `oltp_update_non_index` | 54.76ms | 69.80ms | 1.3× | 1.9% | PASS |
| file_writes | `oltp_delete_insert` | 61.68ms | 84.17ms | 1.4× | 1.8% | PASS |
| file_writes | `oltp_write_only` | 36.90ms | 50.92ms | 1.4× | 2.1% | PASS |
| file_writes | `types_delete_insert` | 45.98ms | 42.93ms | 0.9× | 2.3% | PASS |
| file_writes | `oltp_read_write` | 88.28ms | 106.51ms | 1.2× | 1.8% | PASS |
| ac_reads | `oltp_point_select` | 33.59ms | 30.45ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 13.53ms | 12.23ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_sum_range` | 13.64ms | 11.75ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 2.69ms | 2.61ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_distinct_range` | 3.35ms | 3.34ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_index_scan` | 3.89ms | 5.34ms | 1.4× | 2.1% | PASS |
| ac_reads | `select_random_points` | 21.07ms | 18.30ms | 0.9× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 5.94ms | 5.12ms | 0.9× | 1.7% | PASS |
| ac_reads | `covering_index_scan` | 5.73ms | 7.78ms | 1.4× | 1.0% | PASS |
| ac_reads | `groupby_scan` | 24.13ms | 24.72ms | 1.0× | 0.6% | PASS |
| ac_reads | `index_join` | 10.41ms | 8.21ms | 0.8× | 1.7% | PASS |
| ac_reads | `index_join_scan` | 3.08ms | 5.85ms | 1.9× | 1.8% | PASS |
| ac_reads | `types_table_scan` | 785.26ms | 588.14ms | 0.7× | 1.6% | PASS |
| ac_reads | `table_scan` | 920.49ms | 657.73ms | 0.7× | 2.9% | PASS |
| ac_reads | `oltp_read_only` | 114.81ms | 108.86ms | 0.9× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.26ms | 13.11ms | 1.4× | 1.7% | PASS |
| ac_writes | `oltp_insert_ac` | 10.56ms | 19.25ms | 1.8× | 1.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.99ms | 32.66ms | 3.0× | 1.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.93ms | 16.90ms | 1.9× | 1.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.32ms | 26.09ms | 2.5× | 1.7% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.22ms | 24.01ms | 2.4× | 1.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.48ms | 17.75ms | 1.9× | 2.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.95ms | 29.57ms | 2.1× | 1.6% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 36.16ms | 37.56ms | 1.0× | 2.2% | PASS |
| mem_reads | `oltp_range_select` | 17.19ms | 15.30ms | 0.9× | 2.5% | PASS |
| mem_reads | `oltp_sum_range` | 15.60ms | 14.83ms | 1.0× | 2.1% | PASS |
| mem_reads | `oltp_order_range` | 3.29ms | 3.34ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 4.37ms | 4.41ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 4.08ms | 6.39ms | 1.6× | 2.1% | PASS |
| mem_reads | `select_random_points` | 24.15ms | 21.80ms | 0.9× | 3.7% | PASS |
| mem_reads | `select_random_ranges` | 6.76ms | 6.52ms | 1.0× | 2.4% | PASS |
| mem_reads | `covering_index_scan` | 7.80ms | 11.13ms | 1.4× | 0.8% | PASS |
| mem_reads | `groupby_scan` | 34.38ms | 34.17ms | 1.0× | 1.3% | PASS |
| mem_reads | `index_join` | 10.71ms | 10.39ms | 1.0× | 3.0% | PASS |
| mem_reads | `index_join_scan` | 3.85ms | 6.21ms | 1.6× | 2.7% | PASS |
| mem_reads | `types_table_scan` | 1.14s | 935.62ms | 0.8× | 0.6% | PASS |
| mem_reads | `table_scan` | 1.28s | 1.02s | 0.8× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 151.88ms | 147.42ms | 1.0× | 1.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 246.62ms | 347.74ms | 1.4× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 18.92ms | 39.87ms | 2.1× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 70.90ms | 140.90ms | 2.0× | 2.0% | PASS |
| mem_writes | `oltp_update_non_index` | 52.83ms | 84.80ms | 1.6× | 2.0% | PASS |
| mem_writes | `oltp_delete_insert` | 56.92ms | 105.81ms | 1.9× | 2.0% | PASS |
| mem_writes | `oltp_write_only` | 30.09ms | 61.55ms | 2.0× | 1.5% | PASS |
| mem_writes | `types_delete_insert` | 40.95ms | 52.67ms | 1.3× | 1.5% | PASS |
| mem_writes | `oltp_read_write` | 107.82ms | 146.04ms | 1.4× | 2.3% | PASS |
| file_reads | `oltp_point_select` | 108.04ms | 56.06ms | 0.5× | 1.0% | PASS |
| file_reads | `oltp_range_select` | 24.21ms | 17.18ms | 0.7× | 2.3% | PASS |
| file_reads | `oltp_sum_range` | 23.09ms | 16.76ms | 0.7× | 2.1% | PASS |
| file_reads | `oltp_order_range` | 4.40ms | 3.60ms | 0.8× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 5.48ms | 4.71ms | 0.9× | 2.1% | PASS |
| file_reads | `oltp_index_scan` | 11.40ms | 8.42ms | 0.7× | 1.7% | PASS |
| file_reads | `select_random_points` | 32.42ms | 24.10ms | 0.7× | 3.7% | PASS |
| file_reads | `select_random_ranges` | 14.36ms | 8.61ms | 0.6× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 15.54ms | 13.35ms | 0.9× | 1.3% | PASS |
| file_reads | `groupby_scan` | 36.03ms | 34.71ms | 1.0× | 1.0% | PASS |
| file_reads | `index_join` | 15.89ms | 12.05ms | 0.8× | 2.9% | PASS |
| file_reads | `index_join_scan` | 4.94ms | 6.67ms | 1.4× | 2.1% | PASS |
| file_reads | `types_table_scan` | 1.06s | 896.85ms | 0.8× | 1.7% | PASS |
| file_reads | `table_scan` | 1.23s | 996.54ms | 0.8× | 2.3% | PASS |
| file_reads | `oltp_read_only` | 257.15ms | 172.71ms | 0.7× | 1.5% | PASS |
| file_writes | `oltp_bulk_insert` | 269.04ms | 363.59ms | 1.4× | 0.9% | PASS |
| file_writes | `oltp_insert` | 26.13ms | 44.65ms | 1.7× | 2.0% | PASS |
| file_writes | `oltp_update_index` | 99.49ms | 152.61ms | 1.5× | 1.2% | PASS |
| file_writes | `oltp_update_non_index` | 86.97ms | 97.57ms | 1.1× | 8.2% | PASS |
| file_writes | `oltp_delete_insert` | 88.54ms | 117.02ms | 1.3× | 1.7% | PASS |
| file_writes | `oltp_write_only` | 59.73ms | 73.71ms | 1.2× | 2.5% | PASS |
| file_writes | `types_delete_insert` | 65.42ms | 61.78ms | 0.9× | 2.4% | PASS |
| file_writes | `oltp_read_write` | 130.09ms | 153.16ms | 1.2× | 1.8% | PASS |
| ac_reads | `oltp_point_select` | 59.70ms | 55.59ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 19.69ms | 17.17ms | 0.9× | 2.2% | PASS |
| ac_reads | `oltp_sum_range` | 18.29ms | 16.66ms | 0.9× | 2.6% | PASS |
| ac_reads | `oltp_order_range` | 3.95ms | 3.63ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_distinct_range` | 5.03ms | 4.73ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_index_scan` | 6.82ms | 8.45ms | 1.2× | 1.8% | PASS |
| ac_reads | `select_random_points` | 26.49ms | 23.97ms | 0.9× | 3.1% | PASS |
| ac_reads | `select_random_ranges` | 9.49ms | 8.58ms | 0.9× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 10.79ms | 13.28ms | 1.2× | 1.3% | PASS |
| ac_reads | `groupby_scan` | 35.06ms | 34.42ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 12.78ms | 11.78ms | 0.9× | 2.2% | PASS |
| ac_reads | `index_join_scan` | 4.29ms | 6.56ms | 1.5× | 2.2% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 881.72ms | 0.8× | 1.3% | PASS |
| ac_reads | `table_scan` | 1.15s | 973.88ms | 0.8× | 0.9% | PASS |
| ac_reads | `oltp_read_only` | 174.97ms | 167.25ms | 1.0× | 1.2% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.65ms | 32.27ms | 1.4× | 3.7% | PASS |
| ac_writes | `oltp_insert_ac` | 25.37ms | 50.75ms | 2.0× | 5.2% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.18ms | 68.57ms | 2.5× | 6.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.57ms | 42.58ms | 1.9× | 4.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.67ms | 54.36ms | 2.1× | 5.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.20ms | 52.69ms | 2.2× | 4.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.00ms | 42.27ms | 1.8× | 5.4% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.52ms | 61.75ms | 1.9× | 3.6% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 22.59ms | 24.44ms | 1.1× | 2.4% | PASS |
| mem_reads | `oltp_range_select` | 12.25ms | 12.55ms | 1.0× | 2.1% | PASS |
| mem_reads | `oltp_sum_range` | 10.83ms | 12.02ms | 1.1× | 2.2% | PASS |
| mem_reads | `oltp_order_range` | 2.32ms | 2.41ms | 1.0× | 2.3% | PASS |
| mem_reads | `oltp_distinct_range` | 2.86ms | 2.91ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_index_scan` | 2.99ms | 3.87ms | 1.3× | 3.8% | PASS |
| mem_reads | `select_random_points` | 19.08ms | 19.19ms | 1.0× | 2.5% | PASS |
| mem_reads | `select_random_ranges` | 4.92ms | 5.32ms | 1.1× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 4.15ms | 6.45ms | 1.6× | 3.5% | PASS |
| mem_reads | `groupby_scan` | 21.69ms | 22.71ms | 1.0× | 0.9% | PASS |
| mem_reads | `index_join` | 5.11ms | 7.83ms | 1.5× | 4.7% | PASS |
| mem_reads | `index_join_scan` | 3.04ms | 5.08ms | 1.7× | 5.4% | PASS |
| mem_reads | `types_table_scan` | 756.56ms | 503.78ms | 0.7× | 2.6% | PASS |
| mem_reads | `table_scan` | 987.84ms | 588.20ms | 0.6× | 3.0% | PASS |
| mem_reads | `oltp_read_only` | 99.33ms | 100.90ms | 1.0× | 1.6% | PASS |
| mem_writes | `oltp_bulk_insert` | 149.99ms | 196.54ms | 1.3× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 11.57ms | 21.15ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 44.09ms | 77.57ms | 1.8× | 2.1% | PASS |
| mem_writes | `oltp_update_non_index` | 34.15ms | 50.22ms | 1.5× | 1.2% | PASS |
| mem_writes | `oltp_delete_insert` | 31.86ms | 56.10ms | 1.8× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 18.12ms | 34.15ms | 1.9× | 1.4% | PASS |
| mem_writes | `types_delete_insert` | 20.66ms | 26.81ms | 1.3× | 3.4% | PASS |
| mem_writes | `oltp_read_write` | 54.05ms | 80.39ms | 1.5× | 1.9% | PASS |
| file_reads | `oltp_point_select` | 75.58ms | 37.73ms | 0.5× | 1.6% | PASS |
| file_reads | `oltp_range_select` | 16.87ms | 13.46ms | 0.8× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 16.16ms | 13.10ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 2.93ms | 2.60ms | 0.9× | 2.2% | PASS |
| file_reads | `oltp_distinct_range` | 3.48ms | 3.13ms | 0.9× | 2.0% | PASS |
| file_reads | `oltp_index_scan` | 8.94ms | 5.91ms | 0.7× | 2.1% | PASS |
| file_reads | `select_random_points` | 23.81ms | 20.00ms | 0.8× | 1.9% | PASS |
| file_reads | `select_random_ranges` | 10.36ms | 6.67ms | 0.6× | 1.9% | PASS |
| file_reads | `covering_index_scan` | 10.21ms | 7.99ms | 0.8× | 3.0% | PASS |
| file_reads | `groupby_scan` | 21.89ms | 22.47ms | 1.0× | 1.5% | PASS |
| file_reads | `index_join` | 8.58ms | 8.55ms | 1.0× | 3.8% | PASS |
| file_reads | `index_join_scan` | 3.68ms | 5.30ms | 1.4× | 4.4% | PASS |
| file_reads | `types_table_scan` | 749.25ms | 506.74ms | 0.7× | 2.1% | PASS |
| file_reads | `table_scan` | 998.52ms | 598.21ms | 0.6× | 2.7% | PASS |
| file_reads | `oltp_read_only` | 173.32ms | 116.11ms | 0.7× | 2.4% | PASS |
| file_writes | `oltp_bulk_insert` | 201.67ms | 248.28ms | 1.2× | 2.7% | PASS |
| file_writes | `oltp_insert` | 19.43ms | 31.55ms | 1.6× | 9.9% | PASS |
| file_writes | `oltp_update_index` | 144.22ms | 130.61ms | 0.9× | 3.5% | PASS |
| file_writes | `oltp_update_non_index` | 122.55ms | 90.78ms | 0.7× | 3.3% | PASS |
| file_writes | `oltp_delete_insert` | 112.95ms | 99.08ms | 0.9× | 2.4% | PASS |
| file_writes | `oltp_write_only` | 90.40ms | 78.36ms | 0.9× | 4.0% | PASS |
| file_writes | `types_delete_insert` | 79.71ms | 60.27ms | 0.8× | 5.7% | PASS |
| file_writes | `oltp_read_write` | 131.85ms | 137.97ms | 1.0× | 4.2% | PASS |
| ac_reads | `oltp_point_select` | 42.46ms | 40.31ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 15.42ms | 15.65ms | 1.0× | 2.5% | PASS |
| ac_reads | `oltp_sum_range` | 14.53ms | 15.27ms | 1.1× | 2.2% | PASS |
| ac_reads | `oltp_order_range` | 2.77ms | 2.78ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_distinct_range` | 3.33ms | 3.33ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 5.87ms | 6.56ms | 1.1× | 2.3% | PASS |
| ac_reads | `select_random_points` | 21.76ms | 21.28ms | 1.0× | 3.0% | PASS |
| ac_reads | `select_random_ranges` | 6.99ms | 6.92ms | 1.0× | 2.7% | PASS |
| ac_reads | `covering_index_scan` | 6.72ms | 8.33ms | 1.2× | 2.2% | PASS |
| ac_reads | `groupby_scan` | 22.17ms | 22.89ms | 1.0× | 1.4% | PASS |
| ac_reads | `index_join` | 6.87ms | 9.13ms | 1.3× | 5.1% | PASS |
| ac_reads | `index_join_scan` | 3.45ms | 5.64ms | 1.6× | 6.7% | PASS |
| ac_reads | `types_table_scan` | 698.13ms | 485.07ms | 0.7× | 1.1% | PASS |
| ac_reads | `table_scan` | 793.66ms | 540.35ms | 0.7× | 1.7% | PASS |
| ac_reads | `oltp_read_only` | 111.94ms | 111.69ms | 1.0× | 1.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.70ms | 31.88ms | 1.5× | 3.6% | PASS |
| ac_writes | `oltp_insert_ac` | 23.58ms | 41.81ms | 1.8× | 3.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.14ms | 55.41ms | 2.1× | 4.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.50ms | 36.10ms | 1.8× | 4.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.59ms | 44.76ms | 2.0× | 3.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.57ms | 43.20ms | 1.9× | 3.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.15ms | 36.67ms | 1.7× | 6.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.61ms | 49.09ms | 1.8× | 4.3% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 55s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 22.44ms | 38.00ms | 59.1% | 1.8% | PASS |
| `status_dirty_many_tables` | 25.22ms | 42.00ms | 60.1% | 0.9% | PASS |
| `diff_regular_working_one_table` | 21.65ms | 33.00ms | 65.6% | 1.2% | PASS |
| `diff_regular_working_many_tables` | 28.35ms | 50.00ms | 56.7% | 0.8% | PASS |
| `diff_stat_working_many_tables` | 28.14ms | 48.00ms | 58.6% | 0.9% | PASS |
| `diff_schema_working_many_tables` | 28.91ms | 48.00ms | 60.2% | 1.1% | PASS |
| `branch_list_many_branches` | 16.35ms | 25.00ms | 65.4% | 1.4% | PASS |
| `branch_create_delete` | 17.27ms | 27.00ms | 64.0% | 1.5% | PASS |
| `at_literal_deep_history` | 17.39ms | 28.00ms | 62.1% | 1.2% | PASS |
| `diff_literal_deep_history` | 17.57ms | 28.00ms | 62.7% | 0.9% | PASS |
| `history_literal_deep_history` | 18.16ms | 30.00ms | 60.5% | 0.8% | PASS |
| `checkout_branch_clean` | 23.19ms | 43.00ms | 53.9% | 0.9% | PASS |
| `merge_data_no_conflicts` | 19.11ms | 33.00ms | 57.9% | 0.7% | PASS |
| `merge_data_secondary_index` | 656.45ms | 944.00ms | 69.5% | 0.7% | PASS |
| `merge_schema_no_conflicts` | 15.96ms | 24.00ms | 66.5% | 1.2% | PASS |
| `merge_data_conflicts` | 21.44ms | 33.00ms | 65.0% | 0.8% | PASS |
| `merge_data_conflicts_with_resolve` | 22.11ms | 34.00ms | 65.0% | 0.9% | PASS |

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
| copy_fsync | candidate | 51.606 | 49.624–66.257 | 47.993 | 1937.76 | 107968301 |
| push_initial | candidate | 317.727 | 315.964–324.740 | 315.640 | 314.74 | 107956807 |
| clone_initial | candidate | 353.149 | 351.163–360.375 | 343.063 | 283.17 | 108475105 |
| push_noop | candidate | 0.386 | 0.371–0.397 | 0.206 | — | 0 |
| fetch_noop | candidate | 0.084 | 0.081–0.086 | 0.086 | — | 0 |
| push_incremental | candidate | 42.664 | 42.522–44.106 | 41.420 | 23.44 | 7909775 |
| fetch_incremental | candidate | 49.250 | 48.964–50.451 | 48.376 | 20.30 | 7910084 |
| pull_fast_forward | candidate | 50.524 | 50.168–51.022 | 49.748 | 19.79 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.52 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.31 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.52 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.52 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.52 | 10.743 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.52 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.52 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 2656.981 | 2648.348–2660.144 | 393.069 | 376.37 | 1087718066 |
| push_initial | candidate | 7321.525 | 7277.842–7387.711 | 5128.420 | 136.58 | 1079566310 |
| clone_initial | candidate | 5613.065 | 5590.367–5618.400 | 5370.136 | 178.16 | 1102407396 |
| push_noop | candidate | 0.749 | 0.746–0.906 | 0.381 | — | 0 |
| fetch_noop | candidate | 0.163 | 0.160–0.188 | 0.167 | — | 0 |
| push_incremental | candidate | 258.611 | 256.304–278.187 | 251.987 | 3.87 | 15806003 |
| fetch_incremental | candidate | 267.353 | 261.697–273.887 | 262.323 | 3.74 | 15806513 |
| pull_fast_forward | candidate | 261.585 | 259.391–262.863 | 255.946 | 3.82 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 135.98 | 2091.318 | 1087.622 | 263361 | 20541 |
| clone_initial | candidate | 131.60 | 2178.116 | 1133.868 | 284027 | 32259 |
| push_noop | candidate | 44.48 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.48 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.21 | 46.038 | 15.928 | 9944 | 313 |
| fetch_incremental | candidate | 50.31 | 61.618 | 15.928 | 13743 | 313 |
| pull_fast_forward | candidate | 50.36 | 61.621 | 16.978 | 13759 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
