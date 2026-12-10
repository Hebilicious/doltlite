# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-10 02:02 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/48438335911)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.09× | 1.4% | **PASS** |
| Writes | 1.61× | 1.1% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.86× | 1.2% | **PASS** |
| Writes | 1.18× | 2.9% | **PASS** |
| Autocommit writes | 2.24× | 8.7% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.11× | 1.8% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.07× | 1.3% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.05× | 1.5% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.14× | 0.9% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.55× | 1.1% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.66× | 0.9% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.62× | 1.2% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.61× | 0.9% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.77× | 1.3% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.91× | 1.1% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.77× | 1.1% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.98× | 1.0% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 0.94× | 7.2% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.38× | 1.5% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.04× | 6.3% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.37× | 1.3% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.00× | 1.1% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.02× | 1.1% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 0.97× | 1.2% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.09× | 1.1% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.34× | 22.4% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.09× | 1.4% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 2.45× | 29.5% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 2.07× | 1.6% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.65ms | 22.38ms | 1.1× | 3.4% | PASS |
| mem_reads | `oltp_range_select` | 9.22ms | 9.32ms | 1.0× | 2.5% | PASS |
| mem_reads | `oltp_sum_range` | 8.14ms | 8.73ms | 1.1× | 2.6% | PASS |
| mem_reads | `oltp_order_range` | 2.24ms | 2.36ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_distinct_range` | 3.08ms | 3.20ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_index_scan` | 3.16ms | 4.08ms | 1.3× | 2.5% | PASS |
| mem_reads | `select_random_points` | 11.14ms | 9.60ms | 0.9× | 3.7% | PASS |
| mem_reads | `select_random_ranges` | 3.83ms | 3.77ms | 1.0× | 1.6% | PASS |
| mem_reads | `covering_index_scan` | 5.94ms | 7.94ms | 1.3× | 1.3% | PASS |
| mem_reads | `groupby_scan` | 25.64ms | 27.07ms | 1.1× | 0.9% | PASS |
| mem_reads | `index_join` | 4.59ms | 7.02ms | 1.5× | 1.6% | PASS |
| mem_reads | `index_join_scan` | 2.70ms | 4.63ms | 1.7× | 4.0% | PASS |
| mem_reads | `types_table_scan` | 845.51ms | 652.72ms | 0.8× | 1.2% | PASS |
| mem_reads | `table_scan` | 978.96ms | 747.64ms | 0.8× | 1.8% | PASS |
| mem_reads | `oltp_read_only` | 90.53ms | 93.44ms | 1.0× | 1.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 141.17ms | 209.00ms | 1.5× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 12.24ms | 20.02ms | 1.6× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 40.35ms | 69.98ms | 1.7× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 28.90ms | 42.86ms | 1.5× | 2.0% | PASS |
| mem_writes | `oltp_delete_insert` | 36.92ms | 56.99ms | 1.5× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 18.50ms | 33.94ms | 1.8× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 19.43ms | 23.22ms | 1.2× | 1.0% | PASS |
| mem_writes | `oltp_read_write` | 50.02ms | 74.16ms | 1.5× | 0.8% | PASS |
| file_reads | `oltp_point_select` | 88.36ms | 38.73ms | 0.4× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 15.60ms | 10.98ms | 0.7× | 1.6% | PASS |
| file_reads | `oltp_sum_range` | 14.54ms | 10.42ms | 0.7× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 2.90ms | 2.60ms | 0.9× | 2.2% | PASS |
| file_reads | `oltp_distinct_range` | 3.84ms | 3.43ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 10.34ms | 6.03ms | 0.6× | 1.6% | PASS |
| file_reads | `select_random_points` | 18.28ms | 11.28ms | 0.6× | 1.8% | PASS |
| file_reads | `select_random_ranges` | 11.00ms | 5.57ms | 0.5× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 13.31ms | 9.70ms | 0.7× | 1.2% | PASS |
| file_reads | `groupby_scan` | 25.78ms | 27.04ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 8.93ms | 8.22ms | 0.9× | 1.7% | PASS |
| file_reads | `index_join_scan` | 3.61ms | 5.04ms | 1.4× | 2.5% | PASS |
| file_reads | `types_table_scan` | 952.96ms | 694.45ms | 0.7× | 1.2% | PASS |
| file_reads | `table_scan` | 950.04ms | 740.68ms | 0.8× | 0.5% | PASS |
| file_reads | `oltp_read_only` | 181.53ms | 112.88ms | 0.6× | 1.3% | PASS |
| file_writes | `oltp_bulk_insert` | 190.16ms | 258.22ms | 1.4× | 3.1% | PASS |
| file_writes | `oltp_insert` | 29.75ms | 33.12ms | 1.1× | 13.7% | PASS |
| file_writes | `oltp_update_index` | 141.15ms | 127.53ms | 0.9× | 5.5% | PASS |
| file_writes | `oltp_update_non_index` | 112.69ms | 86.40ms | 0.8× | 7.9% | PASS |
| file_writes | `oltp_delete_insert` | 116.96ms | 101.43ms | 0.9× | 3.4% | PASS |
| file_writes | `oltp_write_only` | 87.93ms | 73.53ms | 0.8× | 6.5% | PASS |
| file_writes | `types_delete_insert` | 72.41ms | 52.75ms | 0.7× | 8.1% | PASS |
| file_writes | `oltp_read_write` | 128.60ms | 118.80ms | 0.9× | 12.0% | PASS |
| ac_reads | `oltp_point_select` | 42.63ms | 39.09ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_range_select` | 12.25ms | 11.18ms | 0.9× | 2.2% | PASS |
| ac_reads | `oltp_sum_range` | 10.78ms | 10.59ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_order_range` | 2.63ms | 2.60ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.44ms | 3.44ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 5.90ms | 6.06ms | 1.0× | 1.2% | PASS |
| ac_reads | `select_random_points` | 13.58ms | 11.26ms | 0.8× | 1.6% | PASS |
| ac_reads | `select_random_ranges` | 6.29ms | 5.54ms | 0.9× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 8.73ms | 9.75ms | 1.1× | 0.5% | PASS |
| ac_reads | `groupby_scan` | 25.53ms | 27.07ms | 1.1× | 0.6% | PASS |
| ac_reads | `index_join` | 6.28ms | 7.75ms | 1.2× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.10ms | 4.69ms | 1.5× | 1.1% | PASS |
| ac_reads | `types_table_scan` | 844.58ms | 653.55ms | 0.8× | 0.5% | PASS |
| ac_reads | `table_scan` | 964.11ms | 744.45ms | 0.8× | 1.1% | PASS |
| ac_reads | `oltp_read_only` | 120.94ms | 115.39ms | 1.0× | 1.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.64ms | 39.12ms | 1.8× | 22.1% | PASS |
| ac_writes | `oltp_insert_ac` | 23.07ms | 48.93ms | 2.1× | 21.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.94ms | 84.20ms | 3.4× | 22.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.54ms | 45.74ms | 2.1× | 33.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.99ms | 58.84ms | 2.4× | 21.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 27.67ms | 57.30ms | 2.1× | 26.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.16ms | 49.97ms | 2.2× | 29.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.81ms | 59.65ms | 2.2× | 15.2% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.88ms | 24.12ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_range_select` | 12.15ms | 11.37ms | 0.9× | 1.4% | PASS |
| mem_reads | `oltp_sum_range` | 12.24ms | 10.85ms | 0.9× | 1.3% | PASS |
| mem_reads | `oltp_order_range` | 2.45ms | 2.44ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.12ms | 3.17ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 2.89ms | 4.62ms | 1.6× | 1.6% | PASS |
| mem_reads | `select_random_points` | 18.81ms | 17.14ms | 0.9× | 1.3% | PASS |
| mem_reads | `select_random_ranges` | 4.90ms | 4.54ms | 0.9× | 1.2% | PASS |
| mem_reads | `covering_index_scan` | 4.84ms | 7.08ms | 1.5× | 0.7% | PASS |
| mem_reads | `groupby_scan` | 23.98ms | 24.51ms | 1.0× | 0.4% | PASS |
| mem_reads | `index_join` | 9.62ms | 7.88ms | 0.8× | 1.4% | PASS |
| mem_reads | `index_join_scan` | 2.79ms | 5.52ms | 2.0× | 1.3% | PASS |
| mem_reads | `types_table_scan` | 785.57ms | 587.81ms | 0.7× | 1.1% | PASS |
| mem_reads | `table_scan` | 874.65ms | 657.61ms | 0.8× | 1.0% | PASS |
| mem_reads | `oltp_read_only` | 98.49ms | 98.49ms | 1.0× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 147.66ms | 197.99ms | 1.3× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 11.62ms | 23.80ms | 2.0× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 46.69ms | 92.38ms | 2.0× | 1.1% | PASS |
| mem_writes | `oltp_update_non_index` | 33.93ms | 55.73ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_delete_insert` | 39.26ms | 69.42ms | 1.8× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 20.27ms | 39.19ms | 1.9× | 1.2% | PASS |
| mem_writes | `types_delete_insert` | 27.61ms | 32.75ms | 1.2× | 1.0% | PASS |
| mem_writes | `oltp_read_write` | 65.83ms | 91.22ms | 1.4× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 46.72ms | 29.73ms | 0.6× | 0.6% | PASS |
| file_reads | `oltp_range_select` | 14.39ms | 12.17ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 14.24ms | 11.59ms | 0.8× | 1.0% | PASS |
| file_reads | `oltp_order_range` | 2.75ms | 2.56ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 3.43ms | 3.28ms | 1.0× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 5.15ms | 5.20ms | 1.0× | 1.3% | PASS |
| file_reads | `select_random_points` | 21.30ms | 17.68ms | 0.8× | 1.0% | PASS |
| file_reads | `select_random_ranges` | 6.95ms | 4.96ms | 0.7× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 7.08ms | 7.43ms | 1.1× | 0.5% | PASS |
| file_reads | `groupby_scan` | 23.77ms | 24.38ms | 1.0× | 0.3% | PASS |
| file_reads | `index_join` | 10.41ms | 7.71ms | 0.7× | 1.9% | PASS |
| file_reads | `index_join_scan` | 3.09ms | 5.47ms | 1.8× | 3.5% | PASS |
| file_reads | `types_table_scan` | 783.69ms | 587.15ms | 0.7× | 0.9% | PASS |
| file_reads | `table_scan` | 900.39ms | 655.83ms | 0.7× | 2.7% | PASS |
| file_reads | `oltp_read_only` | 125.24ms | 102.26ms | 0.8× | 0.7% | PASS |
| file_writes | `oltp_bulk_insert` | 161.76ms | 209.87ms | 1.3× | 1.0% | PASS |
| file_writes | `oltp_insert` | 15.31ms | 28.16ms | 1.8× | 1.0% | PASS |
| file_writes | `oltp_update_index` | 64.59ms | 105.51ms | 1.6× | 1.4% | PASS |
| file_writes | `oltp_update_non_index` | 49.60ms | 65.93ms | 1.3× | 1.7% | PASS |
| file_writes | `oltp_delete_insert` | 59.15ms | 80.84ms | 1.4× | 1.0% | PASS |
| file_writes | `oltp_write_only` | 36.21ms | 50.45ms | 1.4× | 2.0% | PASS |
| file_writes | `types_delete_insert` | 45.09ms | 42.00ms | 0.9× | 2.6% | PASS |
| file_writes | `oltp_read_write` | 84.36ms | 103.78ms | 1.2× | 1.6% | PASS |
| ac_reads | `oltp_point_select` | 33.30ms | 30.11ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 13.57ms | 12.25ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_sum_range` | 13.62ms | 11.75ms | 0.9× | 0.8% | PASS |
| ac_reads | `oltp_order_range` | 2.69ms | 2.59ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 3.37ms | 3.33ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 3.83ms | 5.26ms | 1.4× | 1.3% | PASS |
| ac_reads | `select_random_points` | 20.61ms | 17.89ms | 0.9× | 1.3% | PASS |
| ac_reads | `select_random_ranges` | 5.95ms | 5.14ms | 0.9× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 5.72ms | 7.80ms | 1.4× | 0.5% | PASS |
| ac_reads | `groupby_scan` | 24.02ms | 24.64ms | 1.0× | 0.4% | PASS |
| ac_reads | `index_join` | 10.64ms | 8.33ms | 0.8× | 1.7% | PASS |
| ac_reads | `index_join_scan` | 3.08ms | 5.77ms | 1.9× | 3.0% | PASS |
| ac_reads | `types_table_scan` | 782.02ms | 586.42ms | 0.7× | 0.9% | PASS |
| ac_reads | `table_scan` | 875.49ms | 655.64ms | 0.7× | 1.0% | PASS |
| ac_reads | `oltp_read_only` | 108.28ms | 104.74ms | 1.0× | 0.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.26ms | 12.87ms | 1.4× | 0.8% | PASS |
| ac_writes | `oltp_insert_ac` | 10.37ms | 18.79ms | 1.8× | 0.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.70ms | 31.74ms | 3.0× | 1.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.91ms | 16.55ms | 1.9× | 1.6% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.14ms | 25.04ms | 2.5× | 1.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.14ms | 23.65ms | 2.3× | 1.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.36ms | 17.01ms | 1.8× | 0.9% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.91ms | 29.11ms | 2.1× | 2.0% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.72ms | 28.80ms | 1.0× | 2.7% | PASS |
| mem_reads | `oltp_range_select` | 13.84ms | 12.23ms | 0.9× | 2.7% | PASS |
| mem_reads | `oltp_sum_range` | 12.39ms | 11.66ms | 0.9× | 2.1% | PASS |
| mem_reads | `oltp_order_range` | 2.79ms | 2.75ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_distinct_range` | 3.64ms | 3.59ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_index_scan` | 3.29ms | 5.11ms | 1.6× | 1.5% | PASS |
| mem_reads | `select_random_points` | 18.41ms | 16.50ms | 0.9× | 2.4% | PASS |
| mem_reads | `select_random_ranges` | 5.53ms | 4.98ms | 0.9× | 1.6% | PASS |
| mem_reads | `covering_index_scan` | 6.04ms | 8.11ms | 1.3× | 1.4% | PASS |
| mem_reads | `groupby_scan` | 28.85ms | 28.99ms | 1.0× | 0.8% | PASS |
| mem_reads | `index_join` | 8.73ms | 7.99ms | 0.9× | 3.1% | PASS |
| mem_reads | `index_join_scan` | 3.12ms | 5.33ms | 1.7× | 1.8% | PASS |
| mem_reads | `types_table_scan` | 877.54ms | 734.97ms | 0.8× | 1.4% | PASS |
| mem_reads | `table_scan` | 1.13s | 860.01ms | 0.8× | 1.0% | PASS |
| mem_reads | `oltp_read_only` | 112.84ms | 108.98ms | 1.0× | 1.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 189.99ms | 256.41ms | 1.3× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 14.70ms | 29.77ms | 2.0× | 1.2% | PASS |
| mem_writes | `oltp_update_index` | 54.35ms | 104.26ms | 1.9× | 1.1% | PASS |
| mem_writes | `oltp_update_non_index` | 44.34ms | 66.34ms | 1.5× | 1.6% | PASS |
| mem_writes | `oltp_delete_insert` | 47.96ms | 81.97ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 25.50ms | 48.28ms | 1.9× | 1.9% | PASS |
| mem_writes | `types_delete_insert` | 33.68ms | 39.20ms | 1.2× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 75.62ms | 103.16ms | 1.4× | 2.0% | PASS |
| file_reads | `oltp_point_select` | 98.49ms | 45.19ms | 0.5× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 21.04ms | 13.96ms | 0.7× | 1.6% | PASS |
| file_reads | `oltp_sum_range` | 19.95ms | 13.42ms | 0.7× | 1.4% | PASS |
| file_reads | `oltp_order_range` | 3.63ms | 2.99ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 4.46ms | 3.82ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 10.50ms | 6.88ms | 0.7× | 0.9% | PASS |
| file_reads | `select_random_points` | 25.05ms | 17.90ms | 0.7× | 1.1% | PASS |
| file_reads | `select_random_ranges` | 12.78ms | 6.73ms | 0.5× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 13.63ms | 10.22ms | 0.8× | 0.9% | PASS |
| file_reads | `groupby_scan` | 30.24ms | 29.69ms | 1.0× | 1.1% | PASS |
| file_reads | `index_join` | 13.77ms | 9.77ms | 0.7× | 2.4% | PASS |
| file_reads | `index_join_scan` | 4.04ms | 5.64ms | 1.4× | 2.3% | PASS |
| file_reads | `types_table_scan` | 864.09ms | 729.08ms | 0.8× | 1.1% | PASS |
| file_reads | `table_scan` | 963.56ms | 793.97ms | 0.8× | 0.5% | PASS |
| file_reads | `oltp_read_only` | 210.12ms | 130.43ms | 0.6× | 1.0% | PASS |
| file_writes | `oltp_bulk_insert` | 264.77ms | 327.67ms | 1.2× | 4.2% | PASS |
| file_writes | `oltp_insert` | 29.25ms | 53.90ms | 1.8× | 5.9% | PASS |
| file_writes | `oltp_update_index` | 175.12ms | 188.62ms | 1.1× | 11.3% | PASS |
| file_writes | `oltp_update_non_index` | 159.62ms | 127.41ms | 0.8× | 12.0% | PASS |
| file_writes | `oltp_delete_insert` | 170.91ms | 148.28ms | 0.9× | 5.9% | PASS |
| file_writes | `oltp_write_only` | 121.63ms | 104.33ms | 0.9× | 5.7% | PASS |
| file_writes | `types_delete_insert` | 128.15ms | 82.34ms | 0.6× | 9.0% | PASS |
| file_writes | `oltp_read_write` | 179.68ms | 161.68ms | 0.9× | 6.6% | PASS |
| ac_reads | `oltp_point_select` | 51.73ms | 45.29ms | 0.9× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 16.52ms | 14.19ms | 0.9× | 1.1% | PASS |
| ac_reads | `oltp_sum_range` | 15.38ms | 13.54ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 3.22ms | 3.00ms | 0.9× | 0.7% | PASS |
| ac_reads | `oltp_distinct_range` | 4.00ms | 3.81ms | 1.0× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 5.98ms | 6.90ms | 1.2× | 1.4% | PASS |
| ac_reads | `select_random_points` | 20.48ms | 18.03ms | 0.9× | 1.8% | PASS |
| ac_reads | `select_random_ranges` | 8.09ms | 6.73ms | 0.8× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 8.86ms | 10.18ms | 1.1× | 0.9% | PASS |
| ac_reads | `groupby_scan` | 29.45ms | 29.46ms | 1.0× | 1.0% | PASS |
| ac_reads | `index_join` | 10.96ms | 9.53ms | 0.9× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 3.65ms | 5.71ms | 1.6× | 2.1% | PASS |
| ac_reads | `types_table_scan` | 862.60ms | 727.42ms | 0.8× | 0.6% | PASS |
| ac_reads | `table_scan` | 1.01s | 809.53ms | 0.8× | 1.8% | PASS |
| ac_reads | `oltp_read_only` | 145.49ms | 132.06ms | 0.9× | 1.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.83ms | 38.35ms | 1.8× | 24.9% | PASS |
| ac_writes | `oltp_insert_ac` | 25.23ms | 65.10ms | 2.6× | 28.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.08ms | 87.52ms | 3.4× | 25.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.99ms | 50.20ms | 2.4× | 34.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 29.22ms | 67.19ms | 2.3× | 39.9% | PASS |
| ac_writes | `oltp_write_only_ac` | 31.62ms | 75.37ms | 2.4× | 33.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.71ms | 50.36ms | 2.1× | 29.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.96ms | 74.93ms | 2.4× | 29.9% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.53ms | 24.41ms | 1.1× | 0.7% | PASS |
| mem_reads | `oltp_range_select` | 14.12ms | 15.25ms | 1.1× | 0.7% | PASS |
| mem_reads | `oltp_sum_range` | 13.38ms | 13.85ms | 1.0× | 0.9% | PASS |
| mem_reads | `oltp_order_range` | 2.60ms | 2.75ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.35ms | 3.51ms | 1.0× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.22ms | 4.32ms | 1.3× | 1.4% | PASS |
| mem_reads | `select_random_points` | 20.64ms | 21.29ms | 1.0× | 0.8% | PASS |
| mem_reads | `select_random_ranges` | 5.11ms | 5.91ms | 1.2× | 1.1% | PASS |
| mem_reads | `covering_index_scan` | 4.81ms | 6.86ms | 1.4× | 0.9% | PASS |
| mem_reads | `groupby_scan` | 25.26ms | 27.19ms | 1.1× | 0.4% | PASS |
| mem_reads | `index_join` | 5.79ms | 8.30ms | 1.4× | 1.0% | PASS |
| mem_reads | `index_join_scan` | 2.84ms | 4.69ms | 1.7× | 3.4% | PASS |
| mem_reads | `types_table_scan` | 774.90ms | 558.74ms | 0.7× | 0.4% | PASS |
| mem_reads | `table_scan` | 887.88ms | 633.36ms | 0.7× | 1.8% | PASS |
| mem_reads | `oltp_read_only` | 98.37ms | 111.05ms | 1.1× | 0.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 151.02ms | 191.15ms | 1.3× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 12.41ms | 21.08ms | 1.7× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 46.53ms | 84.32ms | 1.8× | 1.2% | PASS |
| mem_writes | `oltp_update_non_index` | 33.49ms | 52.70ms | 1.6× | 1.1% | PASS |
| mem_writes | `oltp_delete_insert` | 34.14ms | 60.78ms | 1.8× | 0.8% | PASS |
| mem_writes | `oltp_write_only` | 18.72ms | 35.16ms | 1.9× | 0.9% | PASS |
| mem_writes | `types_delete_insert` | 21.30ms | 31.06ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 64.50ms | 92.84ms | 1.4× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 43.17ms | 29.35ms | 0.7× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 16.32ms | 15.86ms | 1.0× | 0.9% | PASS |
| file_reads | `oltp_sum_range` | 15.80ms | 14.56ms | 0.9× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 2.92ms | 2.90ms | 1.0× | 1.0% | PASS |
| file_reads | `oltp_distinct_range` | 3.61ms | 3.66ms | 1.0× | 2.7% | PASS |
| file_reads | `oltp_index_scan` | 5.54ms | 5.10ms | 0.9× | 1.1% | PASS |
| file_reads | `select_random_points` | 23.68ms | 22.69ms | 1.0× | 0.9% | PASS |
| file_reads | `select_random_ranges` | 7.48ms | 6.60ms | 0.9× | 1.1% | PASS |
| file_reads | `covering_index_scan` | 7.11ms | 7.59ms | 1.1× | 0.6% | PASS |
| file_reads | `groupby_scan` | 25.57ms | 27.32ms | 1.1× | 0.5% | PASS |
| file_reads | `index_join` | 7.09ms | 8.64ms | 1.2× | 1.3% | PASS |
| file_reads | `index_join_scan` | 3.17ms | 4.99ms | 1.6× | 2.9% | PASS |
| file_reads | `types_table_scan` | 774.44ms | 557.01ms | 0.7× | 0.4% | PASS |
| file_reads | `table_scan` | 873.62ms | 632.23ms | 0.7× | 1.4% | PASS |
| file_reads | `oltp_read_only` | 129.25ms | 117.78ms | 0.9× | 0.5% | PASS |
| file_writes | `oltp_bulk_insert` | 160.74ms | 197.58ms | 1.2× | 0.8% | PASS |
| file_writes | `oltp_insert` | 15.73ms | 24.32ms | 1.5× | 1.5% | PASS |
| file_writes | `oltp_update_index` | 59.06ms | 88.26ms | 1.5× | 1.2% | PASS |
| file_writes | `oltp_update_non_index` | 45.10ms | 56.23ms | 1.2× | 1.2% | PASS |
| file_writes | `oltp_delete_insert` | 46.37ms | 66.64ms | 1.4× | 1.6% | PASS |
| file_writes | `oltp_write_only` | 29.29ms | 41.74ms | 1.4× | 1.4% | PASS |
| file_writes | `types_delete_insert` | 29.28ms | 36.62ms | 1.3× | 1.5% | PASS |
| file_writes | `oltp_read_write` | 76.98ms | 101.42ms | 1.3× | 0.9% | PASS |
| ac_reads | `oltp_point_select` | 28.69ms | 29.49ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_range_select` | 14.95ms | 15.84ms | 1.1× | 0.9% | PASS |
| ac_reads | `oltp_sum_range` | 14.46ms | 14.54ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_order_range` | 2.83ms | 2.88ms | 1.0× | 1.7% | PASS |
| ac_reads | `oltp_distinct_range` | 3.50ms | 3.60ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 4.14ms | 5.01ms | 1.2× | 2.1% | PASS |
| ac_reads | `select_random_points` | 21.94ms | 22.45ms | 1.0× | 0.7% | PASS |
| ac_reads | `select_random_ranges` | 5.98ms | 6.55ms | 1.1× | 1.1% | PASS |
| ac_reads | `covering_index_scan` | 5.62ms | 7.50ms | 1.3× | 0.6% | PASS |
| ac_reads | `groupby_scan` | 25.23ms | 27.16ms | 1.1× | 0.4% | PASS |
| ac_reads | `index_join` | 6.37ms | 8.61ms | 1.4× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.15ms | 5.11ms | 1.6× | 2.1% | PASS |
| ac_reads | `types_table_scan` | 776.39ms | 557.65ms | 0.7× | 0.5% | PASS |
| ac_reads | `table_scan` | 891.50ms | 632.68ms | 0.7× | 1.1% | PASS |
| ac_reads | `oltp_read_only` | 109.47ms | 118.37ms | 1.1× | 0.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.79ms | 12.82ms | 1.5× | 0.9% | PASS |
| ac_writes | `oltp_insert_ac` | 9.92ms | 20.87ms | 2.1× | 1.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.63ms | 28.47ms | 2.7× | 1.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.00ms | 16.32ms | 1.8× | 1.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.77ms | 22.56ms | 2.3× | 2.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.76ms | 21.58ms | 2.2× | 1.5% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.65ms | 17.16ms | 2.0× | 2.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.24ms | 27.36ms | 2.1× | 0.9% | PASS |

</details>

</details>

## Version-control latency

Wall time: 14m 1s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 34.09ms | 38.00ms | 89.7% | 1.2% | PASS |
| `status_dirty_many_tables` | 38.37ms | 42.00ms | 91.4% | 1.3% | PASS |
| `diff_regular_working_one_table` | 33.31ms | 33.00ms | 101.0% | 1.2% | FAIL |
| `diff_regular_working_many_tables` | 43.24ms | 50.00ms | 86.5% | 0.9% | PASS |
| `diff_stat_working_many_tables` | 42.97ms | 48.00ms | 89.5% | 0.9% | PASS |
| `diff_schema_working_many_tables` | 44.06ms | 48.00ms | 91.8% | 1.0% | PASS |
| `branch_list_many_branches` | 25.95ms | 25.00ms | 103.8% | 1.4% | FAIL |
| `branch_create_delete` | 28.07ms | 27.00ms | 104.0% | 0.9% | FAIL |
| `at_literal_deep_history` | 28.04ms | 28.00ms | 100.1% | 1.3% | FAIL |
| `diff_literal_deep_history` | 28.41ms | 28.00ms | 101.5% | 1.8% | FAIL |
| `history_literal_deep_history` | 29.72ms | 30.00ms | 99.1% | 2.0% | PASS |
| `checkout_branch_clean` | 35.50ms | 43.00ms | 82.6% | 1.7% | PASS |
| `merge_data_no_conflicts` | 31.39ms | 33.00ms | 95.1% | 1.2% | PASS |
| `merge_data_secondary_index` | 947.59ms | 944.00ms | 100.4% | 1.3% | FAIL |
| `merge_schema_no_conflicts` | 24.60ms | 24.00ms | 102.5% | 1.7% | FAIL |
| `merge_data_conflicts` | 34.87ms | 33.00ms | 105.7% | 1.0% | FAIL |
| `merge_data_conflicts_with_resolve` | 35.36ms | 34.00ms | 104.0% | 0.9% | FAIL |

Version-control ceiling result: **FAIL**.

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
| copy_fsync | candidate | 53.254 | 52.409–54.122 | 38.457 | 1877.79 | 107968301 |
| push_initial | candidate | 570.048 | 569.128–574.007 | 561.939 | 175.42 | 107956807 |
| clone_initial | candidate | 608.728 | 606.472–609.771 | 591.419 | 164.28 | 108475105 |
| push_noop | candidate | 0.689 | 0.614–0.828 | 0.398 | — | 0 |
| fetch_noop | candidate | 0.175 | 0.167–0.182 | 0.178 | — | 0 |
| push_incremental | candidate | 73.146 | 72.842–74.454 | 71.098 | 13.67 | 7909775 |
| fetch_incremental | candidate | 88.615 | 87.684–88.910 | 86.668 | 11.28 | 7910084 |
| pull_fast_forward | candidate | 90.477 | 89.987–90.974 | 87.822 | 11.05 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.45 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.29 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.93 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.93 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.93 | 10.743 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.93 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.93 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 3811.937 | 3223.040–4151.184 | 563.316 | 262.33 | 1087718066 |
| push_initial | candidate | 6510.855 | 5967.436–6950.745 | 3313.871 | 153.59 | 1079566310 |
| clone_initial | candidate | 4398.433 | 4390.152–4922.415 | 3475.853 | 227.35 | 1102407396 |
| push_noop | candidate | 0.446 | 0.417–0.461 | 0.202 | — | 0 |
| fetch_noop | candidate | 0.087 | 0.085–0.088 | 0.088 | — | 0 |
| push_incremental | candidate | 185.547 | 180.948–190.653 | 182.638 | 5.39 | 15806003 |
| fetch_incremental | candidate | 187.745 | 187.561–194.451 | 185.035 | 5.33 | 15806513 |
| pull_fast_forward | candidate | 193.688 | 193.639–194.603 | 189.666 | 5.16 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 136.15 | 2091.097 | 1087.622 | 263307 | 20541 |
| clone_initial | candidate | 131.70 | 2177.895 | 1133.868 | 283973 | 32259 |
| push_noop | candidate | 44.17 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.17 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.43 | 45.857 | 15.928 | 9900 | 313 |
| fetch_incremental | candidate | 50.69 | 61.438 | 15.928 | 13699 | 313 |
| pull_fast_forward | candidate | 50.59 | 61.441 | 16.978 | 13715 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
