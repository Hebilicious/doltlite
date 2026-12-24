# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-24 18:33 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/51627327960)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.10× | 1.3% | **PASS** |
| Writes | 1.66× | 1.3% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.86× | 1.2% | **PASS** |
| Writes | 1.10× | 2.4% | **FAIL** |
| Autocommit writes | 1.97× | 5.0% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.13× | 1.2% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.07× | 2.0% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.04× | 1.5% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.16× | 0.8% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.63× | 1.5% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.68× | 2.3% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.64× | 1.1% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.68× | 0.9% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.81× | 1.1% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.91× | 2.2% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.76× | 1.0% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.97× | 0.8% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.22× | 1.8% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.12× | 4.7% | **FAIL** |
| File-backed | Writes | blobpk | 8 | 55 | 1.02× | 4.6% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.05× | 1.5% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.04× | 1.4% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.02× | 2.3% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 0.95× | 1.5% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.10× | 1.0% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.03× | 6.2% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 1.43× | 3.8% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 2.47× | 5.8% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 1.96× | 3.5% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.47ms | 28.94ms | 1.2× | 1.6% | PASS |
| mem_reads | `oltp_range_select` | 10.37ms | 11.57ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_sum_range` | 9.50ms | 10.93ms | 1.2× | 1.7% | PASS |
| mem_reads | `oltp_order_range` | 2.58ms | 2.88ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_distinct_range` | 3.67ms | 3.98ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.88ms | 5.14ms | 1.3× | 1.2% | PASS |
| mem_reads | `select_random_points` | 13.28ms | 11.44ms | 0.9× | 2.3% | PASS |
| mem_reads | `select_random_ranges` | 4.59ms | 4.93ms | 1.1× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 7.70ms | 10.61ms | 1.4× | 1.0% | PASS |
| mem_reads | `groupby_scan` | 30.23ms | 32.05ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 5.76ms | 8.27ms | 1.4× | 1.7% | PASS |
| mem_reads | `index_join_scan` | 3.27ms | 5.35ms | 1.6× | 1.6% | PASS |
| mem_reads | `types_table_scan` | 1.06s | 760.18ms | 0.7× | 1.1% | PASS |
| mem_reads | `table_scan` | 1.23s | 884.67ms | 0.7× | 0.8% | PASS |
| mem_reads | `oltp_read_only` | 108.50ms | 119.12ms | 1.1× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 182.56ms | 275.78ms | 1.5× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 15.40ms | 26.97ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 52.32ms | 94.76ms | 1.8× | 1.7% | PASS |
| mem_writes | `oltp_update_non_index` | 37.11ms | 57.66ms | 1.6× | 1.7% | PASS |
| mem_writes | `oltp_delete_insert` | 46.55ms | 75.43ms | 1.6× | 1.9% | PASS |
| mem_writes | `oltp_write_only` | 22.58ms | 44.97ms | 2.0× | 1.3% | PASS |
| mem_writes | `types_delete_insert` | 25.33ms | 32.99ms | 1.3× | 1.4% | PASS |
| mem_writes | `oltp_read_write` | 70.45ms | 104.77ms | 1.5× | 1.8% | PASS |
| file_reads | `oltp_point_select` | 94.69ms | 46.83ms | 0.5× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 18.03ms | 13.59ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_sum_range` | 17.08ms | 13.02ms | 0.8× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 3.46ms | 3.16ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 4.60ms | 4.29ms | 0.9× | 1.8% | PASS |
| file_reads | `oltp_index_scan` | 11.10ms | 7.34ms | 0.7× | 1.0% | PASS |
| file_reads | `select_random_points` | 21.83ms | 13.54ms | 0.6× | 1.9% | PASS |
| file_reads | `select_random_ranges` | 11.92ms | 6.91ms | 0.6× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 15.04ms | 12.78ms | 0.8× | 1.4% | PASS |
| file_reads | `groupby_scan` | 31.02ms | 32.27ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 9.73ms | 9.72ms | 1.0× | 1.1% | PASS |
| file_reads | `index_join_scan` | 4.26ms | 5.66ms | 1.3× | 2.1% | PASS |
| file_reads | `types_table_scan` | 1.03s | 757.94ms | 0.7× | 0.8% | PASS |
| file_reads | `table_scan` | 1.20s | 874.80ms | 0.7× | 1.8% | PASS |
| file_reads | `oltp_read_only` | 211.05ms | 145.41ms | 0.7× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 197.58ms | 287.25ms | 1.5× | 0.7% | PASS |
| file_writes | `oltp_insert` | 21.88ms | 29.87ms | 1.4× | 1.4% | PASS |
| file_writes | `oltp_update_index` | 79.16ms | 105.26ms | 1.3× | 1.7% | PASS |
| file_writes | `oltp_update_non_index` | 59.07ms | 62.14ms | 1.1× | 2.1% | PASS |
| file_writes | `oltp_delete_insert` | 68.31ms | 83.49ms | 1.2× | 1.4% | PASS |
| file_writes | `oltp_write_only` | 45.52ms | 54.48ms | 1.2× | 3.0% | PASS |
| file_writes | `types_delete_insert` | 40.90ms | 39.59ms | 1.0× | 2.2% | PASS |
| file_writes | `oltp_read_write` | 93.58ms | 113.41ms | 1.2× | 1.9% | PASS |
| ac_reads | `oltp_point_select` | 47.46ms | 46.48ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_range_select` | 13.38ms | 13.58ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_sum_range` | 12.51ms | 13.04ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 3.01ms | 3.17ms | 1.1× | 1.6% | PASS |
| ac_reads | `oltp_distinct_range` | 4.13ms | 4.28ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 6.68ms | 7.35ms | 1.1× | 1.5% | PASS |
| ac_reads | `select_random_points` | 16.43ms | 13.47ms | 0.8× | 1.1% | PASS |
| ac_reads | `select_random_ranges` | 7.21ms | 6.92ms | 1.0× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 10.48ms | 12.77ms | 1.2× | 1.2% | PASS |
| ac_reads | `groupby_scan` | 30.58ms | 32.37ms | 1.1× | 0.9% | PASS |
| ac_reads | `index_join` | 7.39ms | 9.78ms | 1.3× | 1.5% | PASS |
| ac_reads | `index_join_scan` | 3.70ms | 5.65ms | 1.5× | 1.7% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 758.68ms | 0.7× | 1.4% | PASS |
| ac_reads | `table_scan` | 1.20s | 875.68ms | 0.7× | 1.4% | PASS |
| ac_reads | `oltp_read_only` | 142.66ms | 145.55ms | 1.0× | 1.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.01ms | 32.67ms | 1.6× | 7.7% | PASS |
| ac_writes | `oltp_insert_ac` | 22.83ms | 44.19ms | 1.9× | 6.3% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.11ms | 60.00ms | 2.4× | 7.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.32ms | 38.64ms | 1.9× | 6.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.48ms | 48.56ms | 2.2× | 6.3% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.94ms | 47.79ms | 2.2× | 5.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.22ms | 38.12ms | 2.0× | 5.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.13ms | 54.63ms | 2.0× | 4.9% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.55ms | 23.74ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_range_select` | 12.44ms | 11.27ms | 0.9× | 2.1% | PASS |
| mem_reads | `oltp_sum_range` | 12.31ms | 10.78ms | 0.9× | 1.7% | PASS |
| mem_reads | `oltp_order_range` | 2.46ms | 2.43ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_distinct_range` | 3.08ms | 3.12ms | 1.0× | 1.3% | PASS |
| mem_reads | `oltp_index_scan` | 2.91ms | 4.72ms | 1.6× | 3.1% | PASS |
| mem_reads | `select_random_points` | 18.64ms | 16.98ms | 0.9× | 1.9% | PASS |
| mem_reads | `select_random_ranges` | 4.87ms | 4.45ms | 0.9× | 1.9% | PASS |
| mem_reads | `covering_index_scan` | 4.58ms | 6.85ms | 1.5× | 2.5% | PASS |
| mem_reads | `groupby_scan` | 23.01ms | 23.43ms | 1.0× | 2.0% | PASS |
| mem_reads | `index_join` | 9.63ms | 7.86ms | 0.8× | 3.3% | PASS |
| mem_reads | `index_join_scan` | 2.75ms | 5.59ms | 2.0× | 2.8% | PASS |
| mem_reads | `types_table_scan` | 739.42ms | 551.91ms | 0.7× | 2.7% | PASS |
| mem_reads | `table_scan` | 842.07ms | 606.88ms | 0.7× | 3.7% | PASS |
| mem_reads | `oltp_read_only` | 93.15ms | 92.93ms | 1.0× | 1.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 139.22ms | 191.67ms | 1.4× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 11.14ms | 23.82ms | 2.1× | 2.5% | PASS |
| mem_writes | `oltp_update_index` | 47.11ms | 94.43ms | 2.0× | 2.8% | PASS |
| mem_writes | `oltp_update_non_index` | 34.47ms | 56.14ms | 1.6× | 1.7% | PASS |
| mem_writes | `oltp_delete_insert` | 39.11ms | 69.12ms | 1.8× | 1.7% | PASS |
| mem_writes | `oltp_write_only` | 20.39ms | 40.09ms | 2.0× | 2.0% | PASS |
| mem_writes | `types_delete_insert` | 27.93ms | 32.46ms | 1.2× | 2.9% | PASS |
| mem_writes | `oltp_read_write` | 66.50ms | 91.94ms | 1.4× | 2.6% | PASS |
| file_reads | `oltp_point_select` | 45.67ms | 29.07ms | 0.6× | 1.3% | PASS |
| file_reads | `oltp_range_select` | 15.12ms | 12.09ms | 0.8× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 15.02ms | 11.57ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_order_range` | 2.75ms | 2.56ms | 0.9× | 2.2% | PASS |
| file_reads | `oltp_distinct_range` | 3.39ms | 3.23ms | 1.0× | 2.2% | PASS |
| file_reads | `oltp_index_scan` | 5.22ms | 5.23ms | 1.0× | 2.5% | PASS |
| file_reads | `select_random_points` | 20.87ms | 17.25ms | 0.8× | 2.1% | PASS |
| file_reads | `select_random_ranges` | 6.95ms | 4.93ms | 0.7× | 3.4% | PASS |
| file_reads | `covering_index_scan` | 6.83ms | 7.37ms | 1.1× | 2.3% | PASS |
| file_reads | `groupby_scan` | 22.74ms | 23.19ms | 1.0× | 1.1% | PASS |
| file_reads | `index_join` | 11.13ms | 8.17ms | 0.7× | 3.2% | PASS |
| file_reads | `index_join_scan` | 3.10ms | 5.89ms | 1.9× | 4.0% | PASS |
| file_reads | `types_table_scan` | 736.64ms | 543.96ms | 0.7× | 1.6% | PASS |
| file_reads | `table_scan` | 850.38ms | 616.47ms | 0.7× | 4.2% | PASS |
| file_reads | `oltp_read_only` | 129.43ms | 101.63ms | 0.8× | 2.2% | PASS |
| file_writes | `oltp_bulk_insert` | 213.02ms | 264.89ms | 1.2× | 4.9% | PASS |
| file_writes | `oltp_insert` | 19.94ms | 46.86ms | 2.4× | 1.9% | FAIL |
| file_writes | `oltp_update_index` | 156.66ms | 179.78ms | 1.1× | 5.3% | PASS |
| file_writes | `oltp_update_non_index` | 128.77ms | 113.60ms | 0.9× | 4.5% | PASS |
| file_writes | `oltp_delete_insert` | 160.95ms | 139.96ms | 0.9× | 3.0% | PASS |
| file_writes | `oltp_write_only` | 108.39ms | 96.60ms | 0.9× | 5.9% | PASS |
| file_writes | `types_delete_insert` | 121.38ms | 69.87ms | 0.6× | 9.6% | PASS |
| file_writes | `oltp_read_write` | 160.64ms | 147.23ms | 0.9× | 4.2% | PASS |
| ac_reads | `oltp_point_select` | 32.10ms | 29.05ms | 0.9× | 1.8% | PASS |
| ac_reads | `oltp_range_select` | 13.24ms | 11.79ms | 0.9× | 2.3% | PASS |
| ac_reads | `oltp_sum_range` | 13.22ms | 11.31ms | 0.9× | 2.1% | PASS |
| ac_reads | `oltp_order_range` | 2.63ms | 2.55ms | 1.0× | 4.2% | PASS |
| ac_reads | `oltp_distinct_range` | 3.22ms | 3.21ms | 1.0× | 2.4% | PASS |
| ac_reads | `oltp_index_scan` | 3.81ms | 5.24ms | 1.4× | 2.2% | PASS |
| ac_reads | `select_random_points` | 19.66ms | 17.36ms | 0.9× | 2.9% | PASS |
| ac_reads | `select_random_ranges` | 5.71ms | 4.91ms | 0.9× | 3.1% | PASS |
| ac_reads | `covering_index_scan` | 5.44ms | 7.38ms | 1.4× | 1.4% | PASS |
| ac_reads | `groupby_scan` | 22.83ms | 23.41ms | 1.0× | 1.2% | PASS |
| ac_reads | `index_join` | 10.78ms | 8.25ms | 0.8× | 2.5% | PASS |
| ac_reads | `index_join_scan` | 2.98ms | 5.95ms | 2.0× | 5.1% | PASS |
| ac_reads | `types_table_scan` | 736.51ms | 544.71ms | 0.7× | 1.9% | PASS |
| ac_reads | `table_scan` | 853.74ms | 611.06ms | 0.7× | 3.7% | PASS |
| ac_reads | `oltp_read_only` | 102.11ms | 99.14ms | 1.0× | 2.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 31.77ms | 35.36ms | 1.1× | 5.4% | PASS |
| ac_writes | `oltp_insert_ac` | 33.85ms | 43.24ms | 1.3× | 3.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 33.80ms | 62.38ms | 1.8× | 5.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 31.04ms | 40.68ms | 1.3× | 3.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 34.23ms | 52.90ms | 1.5× | 4.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 32.78ms | 49.91ms | 1.5× | 3.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 31.82ms | 41.35ms | 1.3× | 4.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 37.38ms | 54.63ms | 1.5× | 3.3% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.75ms | 28.67ms | 1.0× | 1.4% | PASS |
| mem_reads | `oltp_range_select` | 13.98ms | 12.22ms | 0.9× | 1.5% | PASS |
| mem_reads | `oltp_sum_range` | 12.58ms | 11.53ms | 0.9× | 1.6% | PASS |
| mem_reads | `oltp_order_range` | 2.82ms | 2.73ms | 1.0× | 0.7% | PASS |
| mem_reads | `oltp_distinct_range` | 3.62ms | 3.56ms | 1.0× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 3.26ms | 5.01ms | 1.5× | 1.2% | PASS |
| mem_reads | `select_random_points` | 17.56ms | 15.85ms | 0.9× | 3.0% | PASS |
| mem_reads | `select_random_ranges` | 5.51ms | 4.92ms | 0.9× | 1.6% | PASS |
| mem_reads | `covering_index_scan` | 6.02ms | 8.12ms | 1.3× | 1.0% | PASS |
| mem_reads | `groupby_scan` | 28.82ms | 28.96ms | 1.0× | 0.9% | PASS |
| mem_reads | `index_join` | 8.96ms | 8.02ms | 0.9× | 3.6% | PASS |
| mem_reads | `index_join_scan` | 3.04ms | 5.18ms | 1.7× | 1.7% | PASS |
| mem_reads | `types_table_scan` | 860.87ms | 726.47ms | 0.8× | 0.6% | PASS |
| mem_reads | `table_scan` | 1.08s | 836.39ms | 0.8× | 2.1% | PASS |
| mem_reads | `oltp_read_only` | 112.04ms | 108.70ms | 1.0× | 2.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 188.78ms | 255.30ms | 1.4× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 14.62ms | 29.53ms | 2.0× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 52.06ms | 101.03ms | 1.9× | 1.4% | PASS |
| mem_writes | `oltp_update_non_index` | 39.60ms | 62.00ms | 1.6× | 1.6% | PASS |
| mem_writes | `oltp_delete_insert` | 42.50ms | 75.00ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_write_only` | 22.94ms | 44.32ms | 1.9× | 1.0% | PASS |
| mem_writes | `types_delete_insert` | 30.98ms | 36.58ms | 1.2× | 2.1% | PASS |
| mem_writes | `oltp_read_write` | 74.01ms | 100.26ms | 1.4× | 1.3% | PASS |
| file_reads | `oltp_point_select` | 97.93ms | 44.69ms | 0.5× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 20.76ms | 13.70ms | 0.7× | 1.8% | PASS |
| file_reads | `oltp_sum_range` | 19.93ms | 13.16ms | 0.7× | 2.3% | PASS |
| file_reads | `oltp_order_range` | 3.62ms | 2.97ms | 0.8× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 4.41ms | 3.79ms | 0.9× | 0.7% | PASS |
| file_reads | `oltp_index_scan` | 10.47ms | 6.79ms | 0.6× | 0.9% | PASS |
| file_reads | `select_random_points` | 24.80ms | 17.55ms | 0.7× | 1.8% | PASS |
| file_reads | `select_random_ranges` | 12.64ms | 6.65ms | 0.5× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 13.42ms | 10.06ms | 0.7× | 0.8% | PASS |
| file_reads | `groupby_scan` | 29.47ms | 29.26ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 12.92ms | 9.23ms | 0.7× | 1.0% | PASS |
| file_reads | `index_join_scan` | 3.98ms | 5.46ms | 1.4× | 1.9% | PASS |
| file_reads | `types_table_scan` | 871.45ms | 728.55ms | 0.8× | 1.3% | PASS |
| file_reads | `table_scan` | 968.71ms | 796.11ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_read_only` | 209.22ms | 129.85ms | 0.6× | 0.8% | PASS |
| file_writes | `oltp_bulk_insert` | 257.75ms | 336.13ms | 1.3× | 5.6% | PASS |
| file_writes | `oltp_insert` | 32.31ms | 52.57ms | 1.6× | 5.7% | PASS |
| file_writes | `oltp_update_index` | 164.81ms | 187.03ms | 1.1× | 6.0% | PASS |
| file_writes | `oltp_update_non_index` | 138.46ms | 121.73ms | 0.9× | 2.3% | PASS |
| file_writes | `oltp_delete_insert` | 166.84ms | 146.12ms | 0.9× | 2.6% | PASS |
| file_writes | `oltp_write_only` | 118.52ms | 99.67ms | 0.8× | 3.6% | PASS |
| file_writes | `types_delete_insert` | 125.07ms | 77.42ms | 0.6× | 5.5% | PASS |
| file_writes | `oltp_read_write` | 178.52ms | 161.40ms | 0.9× | 3.5% | PASS |
| ac_reads | `oltp_point_select` | 52.53ms | 45.36ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_range_select` | 16.89ms | 14.05ms | 0.8× | 2.3% | PASS |
| ac_reads | `oltp_sum_range` | 15.57ms | 13.51ms | 0.9× | 2.0% | PASS |
| ac_reads | `oltp_order_range` | 3.21ms | 3.00ms | 0.9× | 1.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.99ms | 3.80ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 5.98ms | 6.85ms | 1.1× | 0.7% | PASS |
| ac_reads | `select_random_points` | 21.25ms | 18.08ms | 0.9× | 3.1% | PASS |
| ac_reads | `select_random_ranges` | 8.19ms | 6.70ms | 0.8× | 1.3% | PASS |
| ac_reads | `covering_index_scan` | 8.84ms | 10.13ms | 1.1× | 1.0% | PASS |
| ac_reads | `groupby_scan` | 29.35ms | 29.48ms | 1.0× | 1.2% | PASS |
| ac_reads | `index_join` | 10.96ms | 9.47ms | 0.9× | 2.2% | PASS |
| ac_reads | `index_join_scan` | 3.63ms | 5.66ms | 1.6× | 2.7% | PASS |
| ac_reads | `types_table_scan` | 995.14ms | 783.41ms | 0.8× | 2.4% | PASS |
| ac_reads | `table_scan` | 1.11s | 847.44ms | 0.8× | 1.3% | PASS |
| ac_reads | `oltp_read_only` | 156.98ms | 137.50ms | 0.9× | 1.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.67ms | 27.26ms | 1.5× | 7.5% | PASS |
| ac_writes | `oltp_insert_ac` | 19.84ms | 51.73ms | 2.6× | 5.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.71ms | 71.72ms | 3.5× | 5.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.50ms | 39.66ms | 2.3× | 7.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 20.04ms | 53.14ms | 2.7× | 8.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.57ms | 53.01ms | 2.7× | 5.4% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.13ms | 39.61ms | 2.2× | 6.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.68ms | 58.48ms | 2.4× | 4.2% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 29.10ms | 32.43ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_range_select` | 17.65ms | 21.01ms | 1.2× | 0.9% | PASS |
| mem_reads | `oltp_sum_range` | 16.61ms | 18.91ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 3.46ms | 3.79ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_distinct_range` | 4.39ms | 4.84ms | 1.1× | 0.6% | PASS |
| mem_reads | `oltp_index_scan` | 4.15ms | 5.54ms | 1.3× | 0.7% | PASS |
| mem_reads | `select_random_points` | 26.72ms | 27.56ms | 1.0× | 0.8% | PASS |
| mem_reads | `select_random_ranges` | 6.50ms | 7.54ms | 1.2× | 0.6% | PASS |
| mem_reads | `covering_index_scan` | 6.56ms | 9.55ms | 1.5× | 0.6% | PASS |
| mem_reads | `groupby_scan` | 36.05ms | 37.74ms | 1.0× | 0.4% | PASS |
| mem_reads | `index_join` | 7.19ms | 10.47ms | 1.5× | 0.8% | PASS |
| mem_reads | `index_join_scan` | 3.51ms | 5.87ms | 1.7× | 1.1% | PASS |
| mem_reads | `types_table_scan` | 1.10s | 833.34ms | 0.8× | 1.3% | PASS |
| mem_reads | `table_scan` | 1.35s | 904.77ms | 0.7× | 0.8% | PASS |
| mem_reads | `oltp_read_only` | 141.07ms | 156.75ms | 1.1× | 0.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 208.53ms | 266.69ms | 1.3× | 0.4% | PASS |
| mem_writes | `oltp_insert` | 16.75ms | 29.53ms | 1.8× | 0.6% | PASS |
| mem_writes | `oltp_update_index` | 60.04ms | 113.69ms | 1.9× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 43.91ms | 70.42ms | 1.6× | 1.0% | PASS |
| mem_writes | `oltp_delete_insert` | 43.62ms | 81.54ms | 1.9× | 0.6% | PASS |
| mem_writes | `oltp_write_only` | 23.43ms | 48.00ms | 2.0× | 1.1% | PASS |
| mem_writes | `types_delete_insert` | 27.78ms | 41.36ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_read_write` | 88.47ms | 128.29ms | 1.5× | 1.0% | PASS |
| file_reads | `oltp_point_select` | 59.43ms | 39.28ms | 0.7× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 21.51ms | 21.96ms | 1.0× | 0.6% | PASS |
| file_reads | `oltp_sum_range` | 20.43ms | 19.90ms | 1.0× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 3.89ms | 3.95ms | 1.0× | 1.0% | PASS |
| file_reads | `oltp_distinct_range` | 4.85ms | 5.00ms | 1.0× | 0.6% | PASS |
| file_reads | `oltp_index_scan` | 7.56ms | 6.46ms | 0.9× | 1.0% | PASS |
| file_reads | `select_random_points` | 30.55ms | 28.53ms | 0.9× | 0.8% | PASS |
| file_reads | `select_random_ranges` | 9.91ms | 8.46ms | 0.9× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 9.97ms | 10.57ms | 1.1× | 0.9% | PASS |
| file_reads | `groupby_scan` | 36.75ms | 38.15ms | 1.0× | 0.4% | PASS |
| file_reads | `index_join` | 9.38ms | 11.39ms | 1.2× | 1.3% | PASS |
| file_reads | `index_join_scan` | 4.01ms | 6.10ms | 1.5× | 1.0% | PASS |
| file_reads | `types_table_scan` | 1.10s | 881.21ms | 0.8× | 2.1% | PASS |
| file_reads | `table_scan` | 1.35s | 904.48ms | 0.7× | 0.6% | PASS |
| file_reads | `oltp_read_only` | 186.10ms | 166.54ms | 0.9× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 269.45ms | 330.21ms | 1.2× | 0.8% | PASS |
| file_writes | `oltp_insert` | 33.66ms | 50.17ms | 1.5× | 2.1% | PASS |
| file_writes | `oltp_update_index` | 179.01ms | 184.30ms | 1.0× | 1.1% | PASS |
| file_writes | `oltp_update_non_index` | 149.49ms | 124.22ms | 0.8× | 1.7% | PASS |
| file_writes | `oltp_delete_insert` | 147.97ms | 144.79ms | 1.0× | 1.3% | PASS |
| file_writes | `oltp_write_only` | 106.60ms | 102.27ms | 1.0× | 1.1% | PASS |
| file_writes | `types_delete_insert` | 96.97ms | 82.42ms | 0.8× | 5.2% | PASS |
| file_writes | `oltp_read_write` | 172.81ms | 183.19ms | 1.1× | 1.6% | PASS |
| ac_reads | `oltp_point_select` | 38.92ms | 39.25ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_range_select` | 19.17ms | 21.87ms | 1.1× | 0.7% | PASS |
| ac_reads | `oltp_sum_range` | 18.11ms | 19.88ms | 1.1× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 3.66ms | 3.96ms | 1.1× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 4.63ms | 5.01ms | 1.1× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 5.61ms | 6.51ms | 1.2× | 1.1% | PASS |
| ac_reads | `select_random_points` | 28.51ms | 28.65ms | 1.0× | 0.8% | PASS |
| ac_reads | `select_random_ranges` | 7.83ms | 8.45ms | 1.1× | 0.8% | PASS |
| ac_reads | `covering_index_scan` | 7.86ms | 10.55ms | 1.3× | 0.6% | PASS |
| ac_reads | `groupby_scan` | 36.36ms | 38.04ms | 1.0× | 0.4% | PASS |
| ac_reads | `index_join` | 8.24ms | 11.15ms | 1.4× | 1.0% | PASS |
| ac_reads | `index_join_scan` | 3.79ms | 6.04ms | 1.6× | 1.4% | PASS |
| ac_reads | `types_table_scan` | 1.06s | 804.19ms | 0.8× | 1.3% | PASS |
| ac_reads | `table_scan` | 1.28s | 888.36ms | 0.7× | 2.0% | PASS |
| ac_reads | `oltp_read_only` | 152.86ms | 164.27ms | 1.1× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 29.52ms | 38.93ms | 1.3× | 2.8% | PASS |
| ac_writes | `oltp_insert_ac` | 31.63ms | 62.28ms | 2.0× | 3.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 33.00ms | 81.90ms | 2.5× | 4.2% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 29.76ms | 52.20ms | 1.8× | 4.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 30.91ms | 67.78ms | 2.2× | 3.2% | PASS |
| ac_writes | `oltp_write_only_ac` | 31.93ms | 65.09ms | 2.0× | 3.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 29.43ms | 54.14ms | 1.8× | 4.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 36.49ms | 76.00ms | 2.1× | 3.0% | PASS |

</details>

</details>

## Version-control latency

Wall time: 5m 35s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 21.70ms | 38.00ms | 57.1% | 1.6% | PASS |
| `status_dirty_many_tables` | 24.55ms | 42.00ms | 58.5% | 1.7% | PASS |
| `diff_regular_working_one_table` | 21.46ms | 33.00ms | 65.0% | 1.2% | PASS |
| `diff_regular_working_many_tables` | 26.17ms | 50.00ms | 52.3% | 1.2% | PASS |
| `diff_stat_working_many_tables` | 25.82ms | 48.00ms | 53.8% | 0.6% | PASS |
| `diff_schema_working_many_tables` | 26.33ms | 48.00ms | 54.9% | 0.8% | PASS |
| `branch_list_many_branches` | 16.68ms | 25.00ms | 66.7% | 1.9% | PASS |
| `branch_create_delete` | 18.66ms | 27.00ms | 69.1% | 2.6% | PASS |
| `at_literal_deep_history` | 18.47ms | 28.00ms | 66.0% | 1.8% | PASS |
| `diff_literal_deep_history` | 18.22ms | 28.00ms | 65.1% | 4.5% | PASS |
| `history_literal_deep_history` | 18.20ms | 30.00ms | 60.7% | 1.9% | PASS |
| `checkout_branch_clean` | 21.81ms | 43.00ms | 50.7% | 1.1% | PASS |
| `merge_data_no_conflicts` | 20.73ms | 33.00ms | 62.8% | 2.0% | PASS |
| `merge_data_secondary_index` | 646.16ms | 944.00ms | 68.4% | 1.2% | PASS |
| `merge_schema_no_conflicts` | 16.45ms | 24.00ms | 68.5% | 2.9% | PASS |
| `merge_data_conflicts` | 23.50ms | 33.00ms | 71.2% | 2.4% | PASS |
| `merge_data_conflicts_with_resolve` | 23.48ms | 34.00ms | 69.1% | 1.7% | PASS |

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
| copy_fsync | candidate | 398.444 | 392.899–552.174 | 32.286 | 250.98 | 107968301 |
| push_initial | candidate | 705.292 | 697.044–723.031 | 340.908 | 141.79 | 107956807 |
| clone_initial | candidate | 853.985 | 847.700–875.977 | 351.725 | 117.10 | 108475105 |
| push_noop | candidate | 0.548 | 0.494–0.557 | 0.269 | — | 0 |
| fetch_noop | candidate | 0.129 | 0.114–0.234 | 0.130 | — | 0 |
| push_incremental | candidate | 62.543 | 58.492–100.544 | 45.340 | 15.99 | 7909775 |
| fetch_incremental | candidate | 69.960 | 68.704–73.335 | 52.744 | 14.29 | 7910084 |
| pull_fast_forward | candidate | 70.922 | 66.981–75.226 | 53.335 | 14.10 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.51 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.41 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.76 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.76 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.76 | 10.741 | 7.910 | 1375 | 125 |
| fetch_incremental | candidate | 41.76 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.76 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 2655.610 | 2649.189–2660.066 | 402.026 | 376.56 | 1087718066 |
| push_initial | candidate | 7391.742 | 7230.314–7444.950 | 5187.036 | 135.29 | 1079566310 |
| clone_initial | candidate | 5690.928 | 5689.920–5768.621 | 5454.093 | 175.72 | 1102407396 |
| push_noop | candidate | 0.906 | 0.792–0.911 | 0.363 | — | 0 |
| fetch_noop | candidate | 0.179 | 0.147–0.179 | 0.180 | — | 0 |
| push_incremental | candidate | 258.817 | 252.774–261.714 | 247.341 | 3.86 | 15806003 |
| fetch_incremental | candidate | 261.925 | 261.771–262.616 | 255.447 | 3.82 | 15806513 |
| pull_fast_forward | candidate | 264.524 | 262.379–284.960 | 257.753 | 3.78 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 135.94 | 2091.167 | 1087.622 | 263324 | 20541 |
| clone_initial | candidate | 131.51 | 2177.965 | 1133.868 | 283990 | 32259 |
| push_noop | candidate | 44.38 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.38 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.24 | 46.407 | 15.928 | 10034 | 313 |
| fetch_incremental | candidate | 50.41 | 61.983 | 15.928 | 13832 | 313 |
| pull_fast_forward | candidate | 50.43 | 61.986 | 16.978 | 13848 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
