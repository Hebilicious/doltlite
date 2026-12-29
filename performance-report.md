# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-29 19:16 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/52575041568)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.12× | 1.2% | **PASS** |
| Writes | 1.70× | 1.0% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.91× | 1.2% | **PASS** |
| Writes | 1.22× | 1.8% | **FAIL** |
| Autocommit writes | 1.80× | 3.8% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.17× | 1.1% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.07× | 1.5% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.10× | 1.4% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.15× | 0.7% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.73× | 1.0% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.69× | 1.0% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.74× | 1.5% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.66× | 0.8% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.96× | 1.3% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.89× | 1.5% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.82× | 1.5% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.98× | 0.8% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.42× | 1.3% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.12× | 3.9% | **FAIL** |
| File-backed | Writes | blobpk | 8 | 55 | 1.29× | 1.9% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.04× | 1.1% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.13× | 1.2% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 1.00× | 1.8% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.03× | 1.5% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.11× | 0.7% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.06× | 4.4% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 1.44× | 3.7% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 2.01× | 5.5% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 1.68× | 2.6% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 22.06ms | 26.62ms | 1.2× | 1.5% | PASS |
| mem_reads | `oltp_range_select` | 9.21ms | 10.56ms | 1.1× | 0.9% | PASS |
| mem_reads | `oltp_sum_range` | 8.58ms | 9.98ms | 1.2× | 1.0% | PASS |
| mem_reads | `oltp_order_range` | 2.37ms | 2.55ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_distinct_range` | 3.19ms | 3.48ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_index_scan` | 3.52ms | 4.65ms | 1.3× | 1.3% | PASS |
| mem_reads | `select_random_points` | 11.62ms | 10.70ms | 0.9× | 1.4% | PASS |
| mem_reads | `select_random_ranges` | 4.00ms | 4.38ms | 1.1× | 0.8% | PASS |
| mem_reads | `covering_index_scan` | 6.51ms | 9.03ms | 1.4× | 1.1% | PASS |
| mem_reads | `groupby_scan` | 27.30ms | 28.02ms | 1.0× | 0.5% | PASS |
| mem_reads | `index_join` | 4.99ms | 7.53ms | 1.5× | 1.1% | PASS |
| mem_reads | `index_join_scan` | 2.68ms | 4.88ms | 1.8× | 1.1% | PASS |
| mem_reads | `types_table_scan` | 907.65ms | 721.21ms | 0.8× | 0.6% | PASS |
| mem_reads | `table_scan` | 1.03s | 844.64ms | 0.8× | 1.1% | PASS |
| mem_reads | `oltp_read_only` | 93.39ms | 105.87ms | 1.1× | 0.9% | PASS |
| mem_writes | `oltp_bulk_insert` | 156.29ms | 241.70ms | 1.5× | 0.7% | PASS |
| mem_writes | `oltp_insert` | 13.30ms | 23.46ms | 1.8× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 44.61ms | 88.64ms | 2.0× | 1.1% | PASS |
| mem_writes | `oltp_update_non_index` | 30.05ms | 51.19ms | 1.7× | 0.9% | PASS |
| mem_writes | `oltp_delete_insert` | 39.22ms | 68.09ms | 1.7× | 1.1% | PASS |
| mem_writes | `oltp_write_only` | 18.55ms | 39.01ms | 2.1× | 1.0% | PASS |
| mem_writes | `types_delete_insert` | 20.86ms | 29.62ms | 1.4× | 1.0% | PASS |
| mem_writes | `oltp_read_write` | 58.18ms | 92.10ms | 1.6× | 1.3% | PASS |
| file_reads | `oltp_point_select` | 50.24ms | 33.51ms | 0.7× | 1.1% | PASS |
| file_reads | `oltp_range_select` | 12.06ms | 11.43ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 11.42ms | 10.91ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_order_range` | 2.72ms | 2.77ms | 1.0× | 1.9% | PASS |
| file_reads | `oltp_distinct_range` | 3.56ms | 3.68ms | 1.0× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 6.50ms | 5.61ms | 0.9× | 1.2% | PASS |
| file_reads | `select_random_points` | 14.83ms | 11.71ms | 0.8× | 1.7% | PASS |
| file_reads | `select_random_ranges` | 6.91ms | 5.32ms | 0.8× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 9.75ms | 10.13ms | 1.0× | 1.6% | PASS |
| file_reads | `groupby_scan` | 27.58ms | 28.27ms | 1.0× | 0.7% | PASS |
| file_reads | `index_join` | 6.83ms | 8.33ms | 1.2× | 1.2% | PASS |
| file_reads | `index_join_scan` | 3.13ms | 5.07ms | 1.6× | 1.5% | PASS |
| file_reads | `types_table_scan` | 912.62ms | 720.60ms | 0.8× | 0.5% | PASS |
| file_reads | `table_scan` | 1.04s | 843.90ms | 0.8× | 1.2% | PASS |
| file_reads | `oltp_read_only` | 134.22ms | 116.05ms | 0.9× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 168.13ms | 252.52ms | 1.5× | 0.6% | PASS |
| file_writes | `oltp_insert` | 17.49ms | 26.36ms | 1.5× | 1.4% | PASS |
| file_writes | `oltp_update_index` | 60.14ms | 95.16ms | 1.6× | 1.2% | PASS |
| file_writes | `oltp_update_non_index` | 43.47ms | 55.15ms | 1.3× | 1.8% | PASS |
| file_writes | `oltp_delete_insert` | 51.27ms | 73.01ms | 1.4× | 1.2% | PASS |
| file_writes | `oltp_write_only` | 31.00ms | 47.18ms | 1.5× | 2.1% | PASS |
| file_writes | `types_delete_insert` | 30.25ms | 34.92ms | 1.2× | 1.7% | PASS |
| file_writes | `oltp_read_write` | 71.52ms | 99.86ms | 1.4× | 1.2% | PASS |
| ac_reads | `oltp_point_select` | 30.90ms | 33.32ms | 1.1× | 1.5% | PASS |
| ac_reads | `oltp_range_select` | 10.12ms | 11.43ms | 1.1× | 1.0% | PASS |
| ac_reads | `oltp_sum_range` | 9.58ms | 10.92ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_order_range` | 2.51ms | 2.74ms | 1.1× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 3.35ms | 3.71ms | 1.1× | 1.6% | PASS |
| ac_reads | `oltp_index_scan` | 4.65ms | 5.61ms | 1.2× | 1.2% | PASS |
| ac_reads | `select_random_points` | 12.95ms | 11.72ms | 0.9× | 1.0% | PASS |
| ac_reads | `select_random_ranges` | 5.04ms | 5.32ms | 1.1× | 1.4% | PASS |
| ac_reads | `covering_index_scan` | 7.65ms | 10.16ms | 1.3× | 1.3% | PASS |
| ac_reads | `groupby_scan` | 27.48ms | 28.32ms | 1.0× | 0.5% | PASS |
| ac_reads | `index_join` | 5.79ms | 8.40ms | 1.5× | 1.6% | PASS |
| ac_reads | `index_join_scan` | 2.94ms | 5.07ms | 1.7× | 1.2% | PASS |
| ac_reads | `types_table_scan` | 907.22ms | 720.55ms | 0.8× | 0.6% | PASS |
| ac_reads | `table_scan` | 1.04s | 843.35ms | 0.8× | 1.0% | PASS |
| ac_reads | `oltp_read_only` | 105.57ms | 116.19ms | 1.1× | 0.7% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 14.16ms | 21.39ms | 1.5× | 3.4% | PASS |
| ac_writes | `oltp_insert_ac` | 16.31ms | 32.56ms | 2.0× | 7.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 17.91ms | 45.28ms | 2.5× | 4.6% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 14.76ms | 27.48ms | 1.9× | 4.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 16.09ms | 35.92ms | 2.2× | 5.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 16.25ms | 35.88ms | 2.2× | 3.8% | PASS |
| ac_writes | `types_delete_insert_ac` | 14.40ms | 27.74ms | 1.9× | 4.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 19.43ms | 41.43ms | 2.1× | 1.6% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 29.88ms | 27.81ms | 0.9× | 1.3% | PASS |
| mem_reads | `oltp_range_select` | 13.89ms | 12.80ms | 0.9× | 1.2% | PASS |
| mem_reads | `oltp_sum_range` | 14.13ms | 12.37ms | 0.9× | 1.2% | PASS |
| mem_reads | `oltp_order_range` | 2.77ms | 2.78ms | 1.0× | 1.7% | PASS |
| mem_reads | `oltp_distinct_range` | 3.47ms | 3.58ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_index_scan` | 3.22ms | 5.21ms | 1.6× | 2.2% | PASS |
| mem_reads | `select_random_points` | 21.36ms | 19.03ms | 0.9× | 1.8% | PASS |
| mem_reads | `select_random_ranges` | 5.40ms | 5.03ms | 0.9× | 1.7% | PASS |
| mem_reads | `covering_index_scan` | 5.22ms | 7.76ms | 1.5× | 1.5% | PASS |
| mem_reads | `groupby_scan` | 26.09ms | 26.78ms | 1.0× | 0.6% | PASS |
| mem_reads | `index_join` | 10.56ms | 8.88ms | 0.8× | 2.0% | PASS |
| mem_reads | `index_join_scan` | 3.01ms | 6.10ms | 2.0× | 3.1% | PASS |
| mem_reads | `types_table_scan` | 842.05ms | 629.70ms | 0.7× | 1.4% | PASS |
| mem_reads | `table_scan` | 979.90ms | 710.35ms | 0.7× | 3.0% | PASS |
| mem_reads | `oltp_read_only` | 116.11ms | 111.62ms | 1.0× | 1.3% | PASS |
| mem_writes | `oltp_bulk_insert` | 161.23ms | 222.27ms | 1.4× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 12.92ms | 27.77ms | 2.1× | 0.9% | PASS |
| mem_writes | `oltp_update_index` | 53.59ms | 109.84ms | 2.0× | 1.1% | PASS |
| mem_writes | `oltp_update_non_index` | 39.13ms | 64.45ms | 1.6× | 1.0% | PASS |
| mem_writes | `oltp_delete_insert` | 44.65ms | 79.61ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_write_only` | 23.30ms | 46.48ms | 2.0× | 1.5% | PASS |
| mem_writes | `types_delete_insert` | 32.64ms | 38.75ms | 1.2× | 1.3% | PASS |
| mem_writes | `oltp_read_write` | 80.38ms | 108.84ms | 1.4× | 1.4% | PASS |
| file_reads | `oltp_point_select` | 54.21ms | 33.53ms | 0.6× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 16.46ms | 13.39ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_sum_range` | 16.42ms | 12.78ms | 0.8× | 0.7% | PASS |
| file_reads | `oltp_order_range` | 3.06ms | 2.86ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_distinct_range` | 3.83ms | 3.67ms | 1.0× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 6.05ms | 5.88ms | 1.0× | 1.9% | PASS |
| file_reads | `select_random_points` | 24.54ms | 19.70ms | 0.8× | 1.6% | PASS |
| file_reads | `select_random_ranges` | 8.03ms | 5.63ms | 0.7× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 8.08ms | 8.52ms | 1.1× | 1.1% | PASS |
| file_reads | `groupby_scan` | 26.47ms | 26.85ms | 1.0× | 0.5% | PASS |
| file_reads | `index_join` | 12.49ms | 9.31ms | 0.7× | 1.7% | PASS |
| file_reads | `index_join_scan` | 3.51ms | 6.34ms | 1.8× | 3.3% | PASS |
| file_reads | `types_table_scan` | 873.33ms | 639.13ms | 0.7× | 3.3% | PASS |
| file_reads | `table_scan` | 1.10s | 724.03ms | 0.7× | 8.0% | PASS |
| file_reads | `oltp_read_only` | 152.88ms | 118.99ms | 0.8× | 1.6% | PASS |
| file_writes | `oltp_bulk_insert` | 236.44ms | 291.52ms | 1.2× | 2.9% | PASS |
| file_writes | `oltp_insert` | 20.61ms | 47.49ms | 2.3× | 7.0% | FAIL |
| file_writes | `oltp_update_index` | 167.56ms | 190.90ms | 1.1× | 2.8% | PASS |
| file_writes | `oltp_update_non_index` | 134.64ms | 121.06ms | 0.9× | 4.3% | PASS |
| file_writes | `oltp_delete_insert` | 171.20ms | 149.76ms | 0.9× | 0.6% | PASS |
| file_writes | `oltp_write_only` | 111.11ms | 100.73ms | 0.9× | 4.6% | PASS |
| file_writes | `types_delete_insert` | 129.83ms | 76.49ms | 0.6× | 6.5% | PASS |
| file_writes | `oltp_read_write` | 170.71ms | 164.26ms | 1.0× | 3.5% | PASS |
| ac_reads | `oltp_point_select` | 38.38ms | 33.73ms | 0.9× | 1.4% | PASS |
| ac_reads | `oltp_range_select` | 15.22ms | 13.64ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_sum_range` | 15.36ms | 13.09ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 2.90ms | 2.91ms | 1.0× | 2.2% | PASS |
| ac_reads | `oltp_distinct_range` | 3.64ms | 3.66ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 4.34ms | 5.89ms | 1.4× | 2.0% | PASS |
| ac_reads | `select_random_points` | 23.38ms | 19.94ms | 0.9× | 1.5% | PASS |
| ac_reads | `select_random_ranges` | 6.68ms | 5.69ms | 0.9× | 1.8% | PASS |
| ac_reads | `covering_index_scan` | 6.35ms | 8.60ms | 1.4× | 1.0% | PASS |
| ac_reads | `groupby_scan` | 26.47ms | 27.13ms | 1.0× | 0.7% | PASS |
| ac_reads | `index_join` | 11.98ms | 9.39ms | 0.8× | 2.3% | PASS |
| ac_reads | `index_join_scan` | 3.31ms | 6.50ms | 2.0× | 3.6% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 667.59ms | 0.6× | 5.3% | PASS |
| ac_reads | `table_scan` | 1.28s | 796.25ms | 0.6× | 6.5% | PASS |
| ac_reads | `oltp_read_only` | 131.81ms | 121.67ms | 0.9× | 2.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 34.22ms | 37.97ms | 1.1× | 4.1% | PASS |
| ac_writes | `oltp_insert_ac` | 36.87ms | 48.12ms | 1.3× | 4.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 36.20ms | 65.01ms | 1.8× | 4.0% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 33.09ms | 43.96ms | 1.3× | 3.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 35.58ms | 56.22ms | 1.6× | 3.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 35.90ms | 53.59ms | 1.5× | 2.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 34.38ms | 44.37ms | 1.3× | 3.1% | PASS |
| ac_writes | `oltp_read_write_ac` | 39.89ms | 60.21ms | 1.5× | 2.9% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 34.34ms | 37.09ms | 1.1× | 1.4% | PASS |
| mem_reads | `oltp_range_select` | 15.97ms | 15.12ms | 0.9× | 2.1% | PASS |
| mem_reads | `oltp_sum_range` | 14.24ms | 14.56ms | 1.0× | 1.8% | PASS |
| mem_reads | `oltp_order_range` | 3.15ms | 3.25ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 4.29ms | 4.36ms | 1.0× | 1.1% | PASS |
| mem_reads | `oltp_index_scan` | 3.93ms | 6.25ms | 1.6× | 1.7% | PASS |
| mem_reads | `select_random_points` | 20.76ms | 20.86ms | 1.0× | 1.9% | PASS |
| mem_reads | `select_random_ranges` | 6.59ms | 6.60ms | 1.0× | 1.9% | PASS |
| mem_reads | `covering_index_scan` | 7.70ms | 11.06ms | 1.4× | 1.2% | PASS |
| mem_reads | `groupby_scan` | 34.07ms | 34.12ms | 1.0× | 1.4% | PASS |
| mem_reads | `index_join` | 10.03ms | 10.12ms | 1.0× | 2.2% | PASS |
| mem_reads | `index_join_scan` | 3.66ms | 6.21ms | 1.7× | 2.0% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 877.17ms | 0.8× | 0.8% | PASS |
| mem_reads | `table_scan` | 1.17s | 991.01ms | 0.8× | 1.4% | PASS |
| mem_reads | `oltp_read_only` | 132.01ms | 138.09ms | 1.0× | 1.4% | PASS |
| mem_writes | `oltp_bulk_insert` | 246.05ms | 341.66ms | 1.4× | 1.0% | PASS |
| mem_writes | `oltp_insert` | 18.86ms | 39.70ms | 2.1× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 68.91ms | 141.51ms | 2.1× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 50.57ms | 84.34ms | 1.7× | 1.8% | PASS |
| mem_writes | `oltp_delete_insert` | 54.45ms | 102.47ms | 1.9× | 1.4% | PASS |
| mem_writes | `oltp_write_only` | 28.83ms | 60.50ms | 2.1× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 39.03ms | 51.79ms | 1.3× | 1.7% | PASS |
| mem_writes | `oltp_read_write` | 98.21ms | 137.87ms | 1.4× | 1.7% | PASS |
| file_reads | `oltp_point_select` | 106.49ms | 55.43ms | 0.5× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 23.97ms | 17.18ms | 0.7× | 2.0% | PASS |
| file_reads | `oltp_sum_range` | 22.75ms | 17.01ms | 0.7× | 1.9% | PASS |
| file_reads | `oltp_order_range` | 4.27ms | 3.57ms | 0.8× | 1.6% | PASS |
| file_reads | `oltp_distinct_range` | 5.35ms | 4.70ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_index_scan` | 11.23ms | 8.38ms | 0.7× | 1.5% | PASS |
| file_reads | `select_random_points` | 31.34ms | 24.04ms | 0.8× | 2.5% | PASS |
| file_reads | `select_random_ranges` | 14.22ms | 8.62ms | 0.6× | 1.2% | PASS |
| file_reads | `covering_index_scan` | 15.37ms | 13.34ms | 0.9× | 1.1% | PASS |
| file_reads | `groupby_scan` | 35.26ms | 34.44ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 14.24ms | 11.65ms | 0.8× | 2.3% | PASS |
| file_reads | `index_join_scan` | 4.71ms | 6.67ms | 1.4× | 1.9% | PASS |
| file_reads | `types_table_scan` | 1.05s | 884.08ms | 0.8× | 1.6% | PASS |
| file_reads | `table_scan` | 1.26s | 1.03s | 0.8× | 1.3% | PASS |
| file_reads | `oltp_read_only` | 253.56ms | 172.28ms | 0.7× | 1.1% | PASS |
| file_writes | `oltp_bulk_insert` | 268.65ms | 358.90ms | 1.3× | 1.3% | PASS |
| file_writes | `oltp_insert` | 26.39ms | 44.66ms | 1.7× | 1.9% | PASS |
| file_writes | `oltp_update_index` | 105.21ms | 161.50ms | 1.5× | 1.8% | PASS |
| file_writes | `oltp_update_non_index` | 91.30ms | 100.05ms | 1.1× | 6.2% | PASS |
| file_writes | `oltp_delete_insert` | 92.23ms | 119.65ms | 1.3× | 1.5% | PASS |
| file_writes | `oltp_write_only` | 61.54ms | 75.38ms | 1.2× | 3.2% | PASS |
| file_writes | `types_delete_insert` | 66.31ms | 62.34ms | 0.9× | 2.3% | PASS |
| file_writes | `oltp_read_write` | 131.86ms | 152.02ms | 1.2× | 1.7% | PASS |
| ac_reads | `oltp_point_select` | 57.92ms | 55.10ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 19.24ms | 17.19ms | 0.9× | 2.5% | PASS |
| ac_reads | `oltp_sum_range` | 17.76ms | 16.81ms | 0.9× | 1.9% | PASS |
| ac_reads | `oltp_order_range` | 3.81ms | 3.60ms | 0.9× | 1.5% | PASS |
| ac_reads | `oltp_distinct_range` | 4.89ms | 4.72ms | 1.0× | 1.4% | PASS |
| ac_reads | `oltp_index_scan` | 6.62ms | 8.39ms | 1.3× | 1.9% | PASS |
| ac_reads | `select_random_points` | 24.36ms | 23.41ms | 1.0× | 2.4% | PASS |
| ac_reads | `select_random_ranges` | 9.02ms | 8.56ms | 0.9× | 1.7% | PASS |
| ac_reads | `covering_index_scan` | 10.50ms | 13.23ms | 1.3× | 1.1% | PASS |
| ac_reads | `groupby_scan` | 34.51ms | 34.32ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 11.76ms | 11.61ms | 1.0× | 1.8% | PASS |
| ac_reads | `index_join_scan` | 4.20ms | 6.60ms | 1.6× | 1.6% | PASS |
| ac_reads | `types_table_scan` | 1.03s | 870.62ms | 0.8× | 0.5% | PASS |
| ac_reads | `table_scan` | 1.14s | 984.93ms | 0.9× | 0.4% | PASS |
| ac_reads | `oltp_read_only` | 173.60ms | 167.97ms | 1.0× | 1.3% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.59ms | 33.91ms | 1.5× | 5.6% | PASS |
| ac_writes | `oltp_insert_ac` | 24.62ms | 51.16ms | 2.1× | 4.7% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.75ms | 68.19ms | 2.6× | 5.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.23ms | 41.75ms | 1.9× | 6.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.40ms | 54.93ms | 2.1× | 5.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.34ms | 53.10ms | 2.2× | 3.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.50ms | 42.76ms | 1.8× | 5.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.01ms | 61.17ms | 1.9× | 5.1% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.15ms | 31.39ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_range_select` | 17.20ms | 20.33ms | 1.2× | 0.5% | PASS |
| mem_reads | `oltp_sum_range` | 16.08ms | 18.31ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_order_range` | 3.31ms | 3.63ms | 1.1× | 0.7% | PASS |
| mem_reads | `oltp_distinct_range` | 4.23ms | 4.66ms | 1.1× | 0.6% | PASS |
| mem_reads | `oltp_index_scan` | 3.97ms | 5.15ms | 1.3× | 1.5% | PASS |
| mem_reads | `select_random_points` | 25.38ms | 26.22ms | 1.0× | 0.7% | PASS |
| mem_reads | `select_random_ranges` | 6.25ms | 7.23ms | 1.2× | 0.6% | PASS |
| mem_reads | `covering_index_scan` | 6.33ms | 9.15ms | 1.4× | 0.7% | PASS |
| mem_reads | `groupby_scan` | 34.54ms | 36.26ms | 1.0× | 0.4% | PASS |
| mem_reads | `index_join` | 6.93ms | 9.82ms | 1.4× | 0.8% | PASS |
| mem_reads | `index_join_scan` | 3.35ms | 5.46ms | 1.6× | 1.1% | PASS |
| mem_reads | `types_table_scan` | 970.39ms | 752.30ms | 0.8× | 0.3% | PASS |
| mem_reads | `table_scan` | 1.12s | 838.59ms | 0.8× | 0.7% | PASS |
| mem_reads | `oltp_read_only` | 132.13ms | 149.37ms | 1.1× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 201.30ms | 257.61ms | 1.3× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 16.10ms | 27.75ms | 1.7× | 0.7% | PASS |
| mem_writes | `oltp_update_index` | 56.21ms | 104.30ms | 1.9× | 0.9% | PASS |
| mem_writes | `oltp_update_non_index` | 40.87ms | 65.16ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_delete_insert` | 41.34ms | 76.03ms | 1.8× | 0.9% | PASS |
| mem_writes | `oltp_write_only` | 22.11ms | 44.20ms | 2.0× | 1.3% | PASS |
| mem_writes | `types_delete_insert` | 26.37ms | 39.31ms | 1.5× | 0.7% | PASS |
| mem_writes | `oltp_read_write` | 81.22ms | 120.39ms | 1.5× | 0.8% | PASS |
| file_reads | `oltp_point_select` | 56.28ms | 37.32ms | 0.7× | 0.8% | PASS |
| file_reads | `oltp_range_select` | 20.33ms | 21.05ms | 1.0× | 0.8% | PASS |
| file_reads | `oltp_sum_range` | 19.15ms | 19.09ms | 1.0× | 0.7% | PASS |
| file_reads | `oltp_order_range` | 3.72ms | 3.79ms | 1.0× | 1.2% | PASS |
| file_reads | `oltp_distinct_range` | 4.65ms | 4.78ms | 1.0× | 1.0% | PASS |
| file_reads | `oltp_index_scan` | 7.10ms | 6.12ms | 0.9× | 1.0% | PASS |
| file_reads | `select_random_points` | 28.70ms | 26.97ms | 0.9× | 0.7% | PASS |
| file_reads | `select_random_ranges` | 9.39ms | 8.05ms | 0.9× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 9.44ms | 10.07ms | 1.1× | 0.6% | PASS |
| file_reads | `groupby_scan` | 35.04ms | 36.59ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 8.85ms | 10.59ms | 1.2× | 0.8% | PASS |
| file_reads | `index_join_scan` | 3.84ms | 5.81ms | 1.5× | 1.5% | PASS |
| file_reads | `types_table_scan` | 968.95ms | 751.60ms | 0.8× | 0.4% | PASS |
| file_reads | `table_scan` | 1.11s | 838.09ms | 0.8× | 0.5% | PASS |
| file_reads | `oltp_read_only` | 172.11ms | 157.09ms | 0.9× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 250.65ms | 313.68ms | 1.3× | 2.1% | PASS |
| file_writes | `oltp_insert` | 30.19ms | 37.53ms | 1.2× | 1.0% | PASS |
| file_writes | `oltp_update_index` | 161.21ms | 169.67ms | 1.1× | 1.3% | PASS |
| file_writes | `oltp_update_non_index` | 130.60ms | 117.33ms | 0.9× | 0.4% | PASS |
| file_writes | `oltp_delete_insert` | 130.85ms | 129.44ms | 1.0× | 0.3% | PASS |
| file_writes | `oltp_write_only` | 91.21ms | 89.41ms | 1.0× | 0.4% | PASS |
| file_writes | `types_delete_insert` | 89.98ms | 72.40ms | 0.8× | 3.1% | PASS |
| file_writes | `oltp_read_write` | 151.47ms | 169.43ms | 1.1× | 4.0% | PASS |
| ac_reads | `oltp_point_select` | 37.22ms | 37.54ms | 1.0× | 0.5% | PASS |
| ac_reads | `oltp_range_select` | 18.45ms | 21.10ms | 1.1× | 0.6% | PASS |
| ac_reads | `oltp_sum_range` | 17.42ms | 19.16ms | 1.1× | 0.7% | PASS |
| ac_reads | `oltp_order_range` | 3.55ms | 3.83ms | 1.1× | 0.9% | PASS |
| ac_reads | `oltp_distinct_range` | 4.45ms | 4.82ms | 1.1× | 0.8% | PASS |
| ac_reads | `oltp_index_scan` | 5.30ms | 6.19ms | 1.2× | 0.9% | PASS |
| ac_reads | `select_random_points` | 26.98ms | 27.15ms | 1.0× | 0.6% | PASS |
| ac_reads | `select_random_ranges` | 7.50ms | 8.13ms | 1.1× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 7.54ms | 10.13ms | 1.3× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 34.92ms | 36.68ms | 1.1× | 0.4% | PASS |
| ac_reads | `index_join` | 7.89ms | 10.57ms | 1.3× | 0.7% | PASS |
| ac_reads | `index_join_scan` | 3.67ms | 5.76ms | 1.6× | 1.1% | PASS |
| ac_reads | `types_table_scan` | 968.85ms | 751.96ms | 0.8× | 0.3% | PASS |
| ac_reads | `table_scan` | 1.11s | 837.80ms | 0.8× | 0.3% | PASS |
| ac_reads | `oltp_read_only` | 142.30ms | 156.41ms | 1.1× | 0.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 27.93ms | 37.99ms | 1.4× | 2.7% | PASS |
| ac_writes | `oltp_insert_ac` | 30.19ms | 50.65ms | 1.7× | 3.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 31.03ms | 63.17ms | 2.0× | 2.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 28.07ms | 43.84ms | 1.6× | 2.1% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 29.50ms | 52.91ms | 1.8× | 2.8% | PASS |
| ac_writes | `oltp_write_only_ac` | 29.75ms | 52.15ms | 1.8× | 2.3% | PASS |
| ac_writes | `types_delete_insert_ac` | 27.80ms | 40.63ms | 1.5× | 3.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 34.34ms | 60.31ms | 1.8× | 2.6% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 47s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 22.52ms | 38.00ms | 59.3% | 1.3% | PASS |
| `status_dirty_many_tables` | 25.04ms | 42.00ms | 59.6% | 0.9% | PASS |
| `diff_regular_working_one_table` | 21.27ms | 33.00ms | 64.5% | 1.3% | PASS |
| `diff_regular_working_many_tables` | 27.75ms | 50.00ms | 55.5% | 1.0% | PASS |
| `diff_stat_working_many_tables` | 27.41ms | 48.00ms | 57.1% | 0.9% | PASS |
| `diff_schema_working_many_tables` | 27.86ms | 48.00ms | 58.0% | 1.1% | PASS |
| `branch_list_many_branches` | 15.02ms | 25.00ms | 60.1% | 1.0% | PASS |
| `branch_create_delete` | 16.31ms | 27.00ms | 60.4% | 1.3% | PASS |
| `at_literal_deep_history` | 16.38ms | 28.00ms | 58.5% | 1.1% | PASS |
| `diff_literal_deep_history` | 16.43ms | 28.00ms | 58.7% | 1.2% | PASS |
| `history_literal_deep_history` | 17.18ms | 30.00ms | 57.3% | 1.0% | PASS |
| `checkout_branch_clean` | 21.88ms | 43.00ms | 50.9% | 0.9% | PASS |
| `merge_data_no_conflicts` | 18.18ms | 33.00ms | 55.1% | 1.3% | PASS |
| `merge_data_secondary_index` | 619.24ms | 944.00ms | 65.6% | 1.0% | PASS |
| `merge_schema_no_conflicts` | 14.54ms | 24.00ms | 60.6% | 1.3% | PASS |
| `merge_data_conflicts` | 20.02ms | 33.00ms | 60.7% | 0.9% | PASS |
| `merge_data_conflicts_with_resolve` | 20.68ms | 34.00ms | 60.8% | 0.7% | PASS |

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
| copy_fsync | candidate | 48.195 | 46.620–61.066 | 46.164 | 2074.90 | 107968301 |
| push_initial | candidate | 300.265 | 299.212–304.376 | 298.842 | 333.04 | 107956807 |
| clone_initial | candidate | 333.615 | 330.591–339.955 | 322.466 | 299.75 | 108475105 |
| push_noop | candidate | 0.373 | 0.327–0.380 | 0.214 | — | 0 |
| fetch_noop | candidate | 0.087 | 0.077–0.120 | 0.088 | — | 0 |
| push_incremental | candidate | 42.023 | 41.158–43.742 | 40.675 | 23.80 | 7909775 |
| fetch_incremental | candidate | 48.469 | 48.291–49.629 | 47.384 | 20.63 | 7910084 |
| pull_fast_forward | candidate | 49.458 | 48.573–50.657 | 48.118 | 20.22 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.62 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.64 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.57 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.57 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.57 | 10.738 | 7.910 | 1374 | 125 |
| fetch_incremental | candidate | 41.57 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.57 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 5656.867 | 5640.784–5846.218 | 310.585 | 176.78 | 1087718066 |
| push_initial | candidate | 8508.157 | 8397.571–8533.991 | 3425.748 | 117.53 | 1079566310 |
| clone_initial | candidate | 8631.739 | 8491.174–8648.448 | 3552.063 | 115.85 | 1102407396 |
| push_noop | candidate | 0.624 | 0.599–0.663 | 0.267 | — | 0 |
| fetch_noop | candidate | 0.111 | 0.110–0.131 | 0.113 | — | 0 |
| push_incremental | candidate | 268.060 | 252.513–268.983 | 194.586 | 3.73 | 15806003 |
| fetch_incremental | candidate | 243.562 | 243.461–260.769 | 178.277 | 4.11 | 15806513 |
| pull_fast_forward | candidate | 248.971 | 236.527–249.698 | 170.364 | 4.02 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.68 | 2091.916 | 1087.622 | 263507 | 20541 |
| clone_initial | candidate | 131.70 | 2178.714 | 1133.868 | 284173 | 32259 |
| push_noop | candidate | 44.36 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.36 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.40 | 46.481 | 15.928 | 10052 | 313 |
| fetch_incremental | candidate | 50.47 | 62.057 | 15.928 | 13850 | 313 |
| pull_fast_forward | candidate | 50.61 | 62.060 | 16.978 | 13866 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
