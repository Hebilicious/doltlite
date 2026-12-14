# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-14 02:57 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/49190436320)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.10× | 1.5% | **PASS** |
| Writes | 1.63× | 1.2% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.85× | 1.6% | **PASS** |
| Writes | 1.13× | 3.3% | **FAIL** |
| Autocommit writes | 1.77× | 3.8% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.12× | 1.0% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 1.01× | 2.9% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.11× | 1.8% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.16× | 1.5% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.56× | 1.0% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.64× | 2.7% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.67× | 1.1% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.64× | 1.1% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.92× | 1.6% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.76× | 2.3% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.76× | 0.9% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.98× | 1.5% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 1.32× | 2.2% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 1.07× | 5.5% | **FAIL** |
| File-backed | Writes | blobpk | 8 | 55 | 1.06× | 1.8% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.07× | 4.8% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.06× | 1.2% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 0.97× | 2.9% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.01× | 1.1% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.11× | 1.6% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 2.08× | 1.9% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 1.70× | 4.8% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 1.65× | 1.8% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 1.64× | 4.2% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.94ms | 17.93ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_range_select` | 7.94ms | 8.54ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_sum_range` | 7.22ms | 8.10ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_order_range` | 2.01ms | 2.12ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 2.65ms | 2.86ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_index_scan` | 2.79ms | 3.59ms | 1.3× | 1.5% | PASS |
| mem_reads | `select_random_points` | 10.38ms | 9.28ms | 0.9× | 1.2% | PASS |
| mem_reads | `select_random_ranges` | 3.13ms | 3.25ms | 1.0× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 4.79ms | 6.71ms | 1.4× | 0.4% | PASS |
| mem_reads | `groupby_scan` | 21.38ms | 22.56ms | 1.1× | 0.7% | PASS |
| mem_reads | `index_join` | 4.23ms | 6.12ms | 1.4× | 1.0% | PASS |
| mem_reads | `index_join_scan` | 2.33ms | 4.12ms | 1.8× | 4.2% | PASS |
| mem_reads | `types_table_scan` | 755.63ms | 503.62ms | 0.7× | 0.2% | PASS |
| mem_reads | `table_scan` | 855.30ms | 581.77ms | 0.7× | 0.4% | PASS |
| mem_reads | `oltp_read_only` | 70.42ms | 78.91ms | 1.1× | 0.5% | PASS |
| mem_writes | `oltp_bulk_insert` | 108.52ms | 159.63ms | 1.5× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 9.76ms | 16.23ms | 1.7× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 33.63ms | 59.91ms | 1.8× | 1.6% | PASS |
| mem_writes | `oltp_update_non_index` | 22.69ms | 35.32ms | 1.6× | 1.2% | PASS |
| mem_writes | `oltp_delete_insert` | 31.23ms | 47.39ms | 1.5× | 0.8% | PASS |
| mem_writes | `oltp_write_only` | 15.21ms | 27.86ms | 1.8× | 1.1% | PASS |
| mem_writes | `types_delete_insert` | 16.14ms | 19.68ms | 1.2× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 43.64ms | 64.35ms | 1.5× | 0.9% | PASS |
| file_reads | `oltp_point_select` | 37.04ms | 22.47ms | 0.6× | 0.9% | PASS |
| file_reads | `oltp_range_select` | 9.56ms | 8.80ms | 0.9× | 2.8% | PASS |
| file_reads | `oltp_sum_range` | 8.96ms | 8.36ms | 0.9× | 1.8% | PASS |
| file_reads | `oltp_order_range` | 2.20ms | 2.13ms | 1.0× | 2.0% | PASS |
| file_reads | `oltp_distinct_range` | 2.83ms | 2.83ms | 1.0× | 1.8% | PASS |
| file_reads | `oltp_index_scan` | 4.90ms | 3.85ms | 0.8× | 2.0% | PASS |
| file_reads | `select_random_points` | 12.42ms | 9.56ms | 0.8× | 2.5% | PASS |
| file_reads | `select_random_ranges` | 5.34ms | 3.75ms | 0.7× | 1.6% | PASS |
| file_reads | `covering_index_scan` | 7.08ms | 7.26ms | 1.0× | 0.5% | PASS |
| file_reads | `groupby_scan` | 22.09ms | 22.67ms | 1.0× | 0.5% | PASS |
| file_reads | `index_join` | 5.52ms | 6.64ms | 1.2× | 1.3% | PASS |
| file_reads | `index_join_scan` | 2.69ms | 4.46ms | 1.7× | 2.4% | PASS |
| file_reads | `types_table_scan` | 764.61ms | 507.00ms | 0.7× | 0.3% | PASS |
| file_reads | `table_scan` | 855.22ms | 579.35ms | 0.7× | 0.5% | PASS |
| file_reads | `oltp_read_only` | 102.57ms | 86.62ms | 0.8× | 1.0% | PASS |
| file_writes | `oltp_bulk_insert` | 118.42ms | 170.47ms | 1.4× | 0.8% | PASS |
| file_writes | `oltp_insert` | 13.31ms | 18.75ms | 1.4× | 2.3% | PASS |
| file_writes | `oltp_update_index` | 48.96ms | 73.54ms | 1.5× | 1.6% | PASS |
| file_writes | `oltp_update_non_index` | 35.25ms | 41.18ms | 1.2× | 2.2% | PASS |
| file_writes | `oltp_delete_insert` | 42.21ms | 55.26ms | 1.3× | 2.5% | PASS |
| file_writes | `oltp_write_only` | 25.82ms | 35.78ms | 1.4× | 2.8% | PASS |
| file_writes | `types_delete_insert` | 24.11ms | 24.95ms | 1.0× | 2.2% | PASS |
| file_writes | `oltp_read_write` | 56.37ms | 75.09ms | 1.3× | 1.3% | PASS |
| ac_reads | `oltp_point_select` | 23.09ms | 23.02ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_range_select` | 9.10ms | 9.31ms | 1.0× | 1.2% | PASS |
| ac_reads | `oltp_sum_range` | 8.15ms | 8.84ms | 1.1× | 1.2% | PASS |
| ac_reads | `oltp_order_range` | 2.15ms | 2.21ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_distinct_range` | 2.81ms | 2.93ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_index_scan` | 3.57ms | 4.12ms | 1.2× | 2.0% | PASS |
| ac_reads | `select_random_points` | 11.23ms | 9.88ms | 0.9× | 2.3% | PASS |
| ac_reads | `select_random_ranges` | 3.91ms | 3.73ms | 1.0× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 5.56ms | 7.14ms | 1.3× | 0.5% | PASS |
| ac_reads | `groupby_scan` | 21.91ms | 22.49ms | 1.0× | 0.5% | PASS |
| ac_reads | `index_join` | 4.82ms | 6.52ms | 1.4× | 1.4% | PASS |
| ac_reads | `index_join_scan` | 2.56ms | 4.32ms | 1.7× | 1.2% | PASS |
| ac_reads | `types_table_scan` | 755.40ms | 503.47ms | 0.7× | 0.3% | PASS |
| ac_reads | `table_scan` | 853.39ms | 578.00ms | 0.7× | 0.4% | PASS |
| ac_reads | `oltp_read_only` | 78.36ms | 84.60ms | 1.1× | 0.9% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.41ms | 12.82ms | 1.5× | 1.1% | PASS |
| ac_writes | `oltp_insert_ac` | 9.51ms | 19.30ms | 2.0× | 1.6% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.24ms | 27.69ms | 2.7× | 1.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.60ms | 15.99ms | 1.9× | 1.0% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.39ms | 21.77ms | 2.3× | 2.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.86ms | 22.48ms | 2.3× | 4.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.80ms | 18.84ms | 1.9× | 9.0% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.95ms | 25.46ms | 2.1× | 2.1% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.14ms | 25.20ms | 0.9× | 2.9% | PASS |
| mem_reads | `oltp_range_select` | 12.23ms | 10.45ms | 0.9× | 2.3% | PASS |
| mem_reads | `oltp_sum_range` | 11.74ms | 10.33ms | 0.9× | 3.4% | PASS |
| mem_reads | `oltp_order_range` | 2.47ms | 2.37ms | 1.0× | 2.0% | PASS |
| mem_reads | `oltp_distinct_range` | 2.97ms | 2.85ms | 1.0× | 1.8% | PASS |
| mem_reads | `oltp_index_scan` | 2.79ms | 4.57ms | 1.6× | 3.6% | PASS |
| mem_reads | `select_random_points` | 20.15ms | 15.61ms | 0.8× | 4.8% | PASS |
| mem_reads | `select_random_ranges` | 4.87ms | 4.08ms | 0.8× | 2.8% | PASS |
| mem_reads | `covering_index_scan` | 4.14ms | 5.98ms | 1.4× | 2.1% | PASS |
| mem_reads | `groupby_scan` | 21.11ms | 20.17ms | 1.0× | 1.3% | PASS |
| mem_reads | `index_join` | 8.00ms | 6.32ms | 0.8× | 4.9% | PASS |
| mem_reads | `index_join_scan` | 2.72ms | 4.94ms | 1.8× | 5.9% | PASS |
| mem_reads | `types_table_scan` | 710.77ms | 501.76ms | 0.7× | 2.5% | PASS |
| mem_reads | `table_scan` | 980.68ms | 673.64ms | 0.7× | 4.3% | PASS |
| mem_reads | `oltp_read_only` | 99.39ms | 86.32ms | 0.9× | 4.7% | PASS |
| mem_writes | `oltp_bulk_insert` | 140.96ms | 194.07ms | 1.4× | 1.6% | PASS |
| mem_writes | `oltp_insert` | 10.59ms | 23.16ms | 2.2× | 1.9% | PASS |
| mem_writes | `oltp_update_index` | 44.91ms | 88.47ms | 2.0× | 2.3% | PASS |
| mem_writes | `oltp_update_non_index` | 32.83ms | 51.12ms | 1.6× | 3.5% | PASS |
| mem_writes | `oltp_delete_insert` | 36.64ms | 63.30ms | 1.7× | 3.1% | PASS |
| mem_writes | `oltp_write_only` | 19.14ms | 37.21ms | 1.9× | 2.2% | PASS |
| mem_writes | `types_delete_insert` | 27.46ms | 30.61ms | 1.1× | 4.0% | PASS |
| mem_writes | `oltp_read_write` | 68.71ms | 86.02ms | 1.3× | 3.9% | PASS |
| file_reads | `oltp_point_select` | 76.40ms | 36.04ms | 0.5× | 2.5% | PASS |
| file_reads | `oltp_range_select` | 16.46ms | 11.03ms | 0.7× | 2.3% | PASS |
| file_reads | `oltp_sum_range` | 16.39ms | 10.96ms | 0.7× | 2.9% | PASS |
| file_reads | `oltp_order_range` | 3.01ms | 2.45ms | 0.8× | 1.5% | PASS |
| file_reads | `oltp_distinct_range` | 3.38ms | 2.87ms | 0.8× | 2.2% | PASS |
| file_reads | `oltp_index_scan` | 8.50ms | 5.92ms | 0.7× | 1.9% | PASS |
| file_reads | `select_random_points` | 22.11ms | 15.54ms | 0.7× | 3.4% | PASS |
| file_reads | `select_random_ranges` | 10.26ms | 5.51ms | 0.5× | 1.9% | PASS |
| file_reads | `covering_index_scan` | 9.93ms | 8.04ms | 0.8× | 2.3% | PASS |
| file_reads | `groupby_scan` | 21.71ms | 19.86ms | 0.9× | 2.2% | PASS |
| file_reads | `index_join` | 11.26ms | 7.87ms | 0.7× | 4.7% | PASS |
| file_reads | `index_join_scan` | 3.52ms | 5.30ms | 1.5× | 7.1% | PASS |
| file_reads | `types_table_scan` | 759.76ms | 518.95ms | 0.7× | 2.5% | PASS |
| file_reads | `table_scan` | 884.76ms | 595.23ms | 0.7× | 5.3% | PASS |
| file_reads | `oltp_read_only` | 168.36ms | 103.57ms | 0.6× | 2.3% | PASS |
| file_writes | `oltp_bulk_insert` | 220.50ms | 269.57ms | 1.2× | 5.8% | PASS |
| file_writes | `oltp_insert` | 19.90ms | 46.60ms | 2.3× | 7.6% | FAIL |
| file_writes | `oltp_update_index` | 165.07ms | 172.67ms | 1.0× | 5.3% | PASS |
| file_writes | `oltp_update_non_index` | 141.78ms | 116.88ms | 0.8× | 4.2% | PASS |
| file_writes | `oltp_delete_insert` | 174.16ms | 138.01ms | 0.8× | 4.7% | PASS |
| file_writes | `oltp_write_only` | 114.50ms | 99.44ms | 0.9× | 4.0% | PASS |
| file_writes | `types_delete_insert` | 132.31ms | 76.95ms | 0.6× | 6.7% | PASS |
| file_writes | `oltp_read_write` | 153.21ms | 139.33ms | 0.9× | 5.6% | PASS |
| ac_reads | `oltp_point_select` | 50.52ms | 43.17ms | 0.9× | 3.8% | PASS |
| ac_reads | `oltp_range_select` | 12.75ms | 11.24ms | 0.9× | 4.1% | PASS |
| ac_reads | `oltp_sum_range` | 13.55ms | 11.82ms | 0.9× | 5.8% | PASS |
| ac_reads | `oltp_order_range` | 2.50ms | 2.35ms | 0.9× | 2.9% | PASS |
| ac_reads | `oltp_distinct_range` | 2.93ms | 2.82ms | 1.0× | 2.5% | PASS |
| ac_reads | `oltp_index_scan` | 4.53ms | 5.72ms | 1.3× | 3.0% | PASS |
| ac_reads | `select_random_points` | 18.04ms | 15.91ms | 0.9× | 2.9% | PASS |
| ac_reads | `select_random_ranges` | 6.61ms | 5.60ms | 0.8× | 1.5% | PASS |
| ac_reads | `covering_index_scan` | 6.23ms | 7.94ms | 1.3× | 2.4% | PASS |
| ac_reads | `groupby_scan` | 21.20ms | 20.48ms | 1.0× | 1.5% | PASS |
| ac_reads | `index_join` | 9.63ms | 7.83ms | 0.8× | 5.9% | PASS |
| ac_reads | `index_join_scan` | 3.12ms | 4.98ms | 1.6× | 5.7% | PASS |
| ac_reads | `types_table_scan` | 686.01ms | 481.24ms | 0.7× | 1.3% | PASS |
| ac_reads | `table_scan` | 781.49ms | 559.94ms | 0.7× | 2.5% | PASS |
| ac_reads | `oltp_read_only` | 121.63ms | 105.29ms | 0.9× | 3.6% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.18ms | 27.78ms | 1.3× | 4.5% | PASS |
| ac_writes | `oltp_insert_ac` | 24.05ms | 35.90ms | 1.5× | 5.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.93ms | 58.36ms | 2.3× | 3.9% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.42ms | 32.73ms | 1.5× | 3.8% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.86ms | 45.57ms | 1.9× | 5.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.29ms | 42.75ms | 1.8× | 5.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.71ms | 33.50ms | 1.5× | 5.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.40ms | 48.86ms | 1.7× | 3.7% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.58ms | 20.27ms | 1.0× | 2.2% | PASS |
| mem_reads | `oltp_range_select` | 8.33ms | 8.69ms | 1.0× | 1.8% | PASS |
| mem_reads | `oltp_sum_range` | 7.99ms | 8.40ms | 1.1× | 2.8% | PASS |
| mem_reads | `oltp_order_range` | 1.85ms | 1.97ms | 1.1× | 1.8% | PASS |
| mem_reads | `oltp_distinct_range` | 2.33ms | 2.43ms | 1.0× | 2.1% | PASS |
| mem_reads | `oltp_index_scan` | 2.30ms | 3.53ms | 1.5× | 1.1% | PASS |
| mem_reads | `select_random_points` | 12.01ms | 12.04ms | 1.0× | 1.9% | PASS |
| mem_reads | `select_random_ranges` | 3.62ms | 3.55ms | 1.0× | 3.4% | PASS |
| mem_reads | `covering_index_scan` | 3.86ms | 5.35ms | 1.4× | 1.2% | PASS |
| mem_reads | `groupby_scan` | 18.57ms | 18.73ms | 1.0× | 1.1% | PASS |
| mem_reads | `index_join` | 6.67ms | 5.83ms | 0.9× | 2.2% | PASS |
| mem_reads | `index_join_scan` | 1.97ms | 4.30ms | 2.2× | 1.5% | PASS |
| mem_reads | `types_table_scan` | 640.48ms | 458.00ms | 0.7× | 0.4% | PASS |
| mem_reads | `table_scan` | 721.30ms | 521.44ms | 0.7× | 0.6% | PASS |
| mem_reads | `oltp_read_only` | 69.95ms | 71.08ms | 1.0× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 139.31ms | 189.16ms | 1.4× | 1.3% | PASS |
| mem_writes | `oltp_insert` | 10.92ms | 22.20ms | 2.0× | 1.0% | PASS |
| mem_writes | `oltp_update_index` | 37.19ms | 73.23ms | 2.0× | 0.9% | PASS |
| mem_writes | `oltp_update_non_index` | 28.47ms | 45.79ms | 1.6× | 1.0% | PASS |
| mem_writes | `oltp_delete_insert` | 30.48ms | 54.30ms | 1.8× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 16.55ms | 32.90ms | 2.0× | 1.3% | PASS |
| mem_writes | `types_delete_insert` | 22.33ms | 26.02ms | 1.2× | 1.1% | PASS |
| mem_writes | `oltp_read_write` | 50.03ms | 71.01ms | 1.4× | 1.0% | PASS |
| file_reads | `oltp_point_select` | 71.55ms | 33.67ms | 0.5× | 0.7% | PASS |
| file_reads | `oltp_range_select` | 14.68ms | 10.16ms | 0.7× | 1.3% | PASS |
| file_reads | `oltp_sum_range` | 14.04ms | 9.79ms | 0.7× | 0.9% | PASS |
| file_reads | `oltp_order_range` | 2.58ms | 2.17ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_distinct_range` | 3.04ms | 2.62ms | 0.9× | 0.8% | PASS |
| file_reads | `oltp_index_scan` | 7.87ms | 5.18ms | 0.7× | 1.6% | PASS |
| file_reads | `select_random_points` | 18.73ms | 13.44ms | 0.7× | 0.9% | PASS |
| file_reads | `select_random_ranges` | 9.40ms | 5.01ms | 0.5× | 0.8% | PASS |
| file_reads | `covering_index_scan` | 9.47ms | 7.12ms | 0.8× | 1.6% | PASS |
| file_reads | `groupby_scan` | 19.64ms | 18.89ms | 1.0× | 0.6% | PASS |
| file_reads | `index_join` | 10.16ms | 7.29ms | 0.7× | 1.2% | PASS |
| file_reads | `index_join_scan` | 3.06ms | 4.44ms | 1.4× | 0.9% | PASS |
| file_reads | `types_table_scan` | 642.49ms | 458.80ms | 0.7× | 0.3% | PASS |
| file_reads | `table_scan` | 724.81ms | 521.95ms | 0.7× | 0.5% | PASS |
| file_reads | `oltp_read_only` | 142.83ms | 89.59ms | 0.6× | 0.8% | PASS |
| file_writes | `oltp_bulk_insert` | 199.86ms | 246.29ms | 1.2× | 2.1% | PASS |
| file_writes | `oltp_insert` | 19.11ms | 42.94ms | 2.2× | 3.2% | PASS |
| file_writes | `oltp_update_index` | 136.97ms | 154.53ms | 1.1× | 2.8% | PASS |
| file_writes | `oltp_update_non_index` | 120.37ms | 99.72ms | 0.8× | 8.4% | PASS |
| file_writes | `oltp_delete_insert` | 141.00ms | 117.39ms | 0.8× | 1.5% | PASS |
| file_writes | `oltp_write_only` | 100.30ms | 79.93ms | 0.8× | 0.4% | PASS |
| file_writes | `types_delete_insert` | 101.70ms | 59.25ms | 0.6× | 1.5% | PASS |
| file_writes | `oltp_read_write` | 140.51ms | 119.61ms | 0.9× | 0.5% | PASS |
| ac_reads | `oltp_point_select` | 36.77ms | 33.77ms | 0.9× | 0.6% | PASS |
| ac_reads | `oltp_range_select` | 10.62ms | 10.12ms | 1.0× | 1.0% | PASS |
| ac_reads | `oltp_sum_range` | 10.19ms | 9.82ms | 1.0× | 0.9% | PASS |
| ac_reads | `oltp_order_range` | 2.13ms | 2.18ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_distinct_range` | 2.62ms | 2.64ms | 1.0× | 1.1% | PASS |
| ac_reads | `oltp_index_scan` | 4.09ms | 5.15ms | 1.3× | 1.3% | PASS |
| ac_reads | `select_random_points` | 15.28ms | 14.22ms | 0.9× | 1.3% | PASS |
| ac_reads | `select_random_ranges` | 5.76ms | 5.22ms | 0.9× | 1.6% | PASS |
| ac_reads | `covering_index_scan` | 5.80ms | 7.17ms | 1.2× | 1.3% | PASS |
| ac_reads | `groupby_scan` | 19.14ms | 18.93ms | 1.0× | 1.1% | PASS |
| ac_reads | `index_join` | 7.96ms | 7.26ms | 0.9× | 1.4% | PASS |
| ac_reads | `index_join_scan` | 2.65ms | 4.47ms | 1.7× | 1.0% | PASS |
| ac_reads | `types_table_scan` | 640.95ms | 459.14ms | 0.7× | 0.4% | PASS |
| ac_reads | `table_scan` | 771.71ms | 557.98ms | 0.7× | 0.4% | PASS |
| ac_reads | `oltp_read_only` | 95.24ms | 90.22ms | 0.9× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 25.16ms | 29.32ms | 1.2× | 1.9% | PASS |
| ac_writes | `oltp_insert_ac` | 27.13ms | 42.77ms | 1.6× | 6.1% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.04ms | 62.07ms | 2.3× | 1.7% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.25ms | 33.56ms | 1.4× | 1.3% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 27.18ms | 43.05ms | 1.6× | 1.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.02ms | 45.04ms | 1.7× | 4.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.05ms | 34.32ms | 1.8× | 1.6% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.55ms | 47.13ms | 1.6× | 2.7% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 29.12ms | 33.01ms | 1.1× | 1.7% | PASS |
| mem_reads | `oltp_range_select` | 17.44ms | 20.74ms | 1.2× | 1.5% | PASS |
| mem_reads | `oltp_sum_range` | 17.08ms | 19.63ms | 1.1× | 1.5% | PASS |
| mem_reads | `oltp_order_range` | 3.47ms | 3.81ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_distinct_range` | 4.34ms | 4.77ms | 1.1× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 4.28ms | 5.60ms | 1.3× | 2.0% | PASS |
| mem_reads | `select_random_points` | 26.15ms | 27.05ms | 1.0× | 2.4% | PASS |
| mem_reads | `select_random_ranges` | 6.80ms | 7.89ms | 1.2× | 2.2% | PASS |
| mem_reads | `covering_index_scan` | 6.53ms | 9.38ms | 1.4× | 1.6% | PASS |
| mem_reads | `groupby_scan` | 35.28ms | 37.21ms | 1.1× | 0.9% | PASS |
| mem_reads | `index_join` | 7.27ms | 10.29ms | 1.4× | 1.3% | PASS |
| mem_reads | `index_join_scan` | 3.61ms | 5.93ms | 1.6× | 1.7% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 794.07ms | 0.8× | 0.8% | PASS |
| mem_reads | `table_scan` | 1.15s | 861.72ms | 0.7× | 0.9% | PASS |
| mem_reads | `oltp_read_only` | 135.55ms | 154.48ms | 1.1× | 0.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 212.98ms | 274.97ms | 1.3× | 0.9% | PASS |
| mem_writes | `oltp_insert` | 16.46ms | 27.89ms | 1.7× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 57.28ms | 104.18ms | 1.8× | 1.0% | PASS |
| mem_writes | `oltp_update_non_index` | 43.93ms | 69.32ms | 1.6× | 1.3% | PASS |
| mem_writes | `oltp_delete_insert` | 44.09ms | 79.79ms | 1.8× | 1.2% | PASS |
| mem_writes | `oltp_write_only` | 22.67ms | 44.66ms | 2.0× | 1.5% | PASS |
| mem_writes | `types_delete_insert` | 26.93ms | 40.05ms | 1.5× | 1.2% | PASS |
| mem_writes | `oltp_read_write` | 87.47ms | 129.34ms | 1.5× | 1.1% | PASS |
| file_reads | `oltp_point_select` | 58.30ms | 38.35ms | 0.7× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 21.52ms | 22.36ms | 1.0× | 1.2% | PASS |
| file_reads | `oltp_sum_range` | 20.50ms | 20.31ms | 1.0× | 1.5% | PASS |
| file_reads | `oltp_order_range` | 3.91ms | 3.98ms | 1.0× | 2.3% | PASS |
| file_reads | `oltp_distinct_range` | 4.93ms | 5.12ms | 1.0× | 1.9% | PASS |
| file_reads | `oltp_index_scan` | 7.63ms | 6.60ms | 0.9× | 2.1% | PASS |
| file_reads | `select_random_points` | 30.15ms | 27.99ms | 0.9× | 2.5% | PASS |
| file_reads | `select_random_ranges` | 10.15ms | 8.71ms | 0.9× | 1.5% | PASS |
| file_reads | `covering_index_scan` | 9.86ms | 10.55ms | 1.1× | 3.0% | PASS |
| file_reads | `groupby_scan` | 35.96ms | 37.64ms | 1.0× | 1.1% | PASS |
| file_reads | `index_join` | 9.33ms | 11.13ms | 1.2× | 2.6% | PASS |
| file_reads | `index_join_scan` | 4.04ms | 6.15ms | 1.5× | 2.0% | PASS |
| file_reads | `types_table_scan` | 1.02s | 790.86ms | 0.8× | 1.2% | PASS |
| file_reads | `table_scan` | 1.18s | 891.70ms | 0.8× | 0.8% | PASS |
| file_reads | `oltp_read_only` | 177.36ms | 162.56ms | 0.9× | 1.4% | PASS |
| file_writes | `oltp_bulk_insert` | 267.91ms | 335.07ms | 1.3× | 3.1% | PASS |
| file_writes | `oltp_insert` | 30.47ms | 43.27ms | 1.4× | 12.7% | PASS |
| file_writes | `oltp_update_index` | 167.94ms | 179.08ms | 1.1× | 3.4% | PASS |
| file_writes | `oltp_update_non_index` | 138.72ms | 119.92ms | 0.9× | 4.2% | PASS |
| file_writes | `oltp_delete_insert` | 140.87ms | 139.38ms | 1.0× | 5.2% | PASS |
| file_writes | `oltp_write_only` | 91.63ms | 89.81ms | 1.0× | 9.5% | PASS |
| file_writes | `types_delete_insert` | 91.33ms | 80.90ms | 0.9× | 9.2% | PASS |
| file_writes | `oltp_read_write` | 165.31ms | 178.79ms | 1.1× | 4.3% | PASS |
| ac_reads | `oltp_point_select` | 39.14ms | 38.84ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_range_select` | 19.52ms | 22.40ms | 1.1× | 1.3% | PASS |
| ac_reads | `oltp_sum_range` | 18.25ms | 20.31ms | 1.1× | 1.6% | PASS |
| ac_reads | `oltp_order_range` | 3.68ms | 3.95ms | 1.1× | 1.8% | PASS |
| ac_reads | `oltp_distinct_range` | 4.62ms | 4.98ms | 1.1× | 1.6% | PASS |
| ac_reads | `oltp_index_scan` | 5.68ms | 6.54ms | 1.2× | 2.6% | PASS |
| ac_reads | `select_random_points` | 28.44ms | 28.86ms | 1.0× | 1.5% | PASS |
| ac_reads | `select_random_ranges` | 7.83ms | 8.45ms | 1.1× | 1.8% | PASS |
| ac_reads | `covering_index_scan` | 8.14ms | 10.89ms | 1.3× | 2.5% | PASS |
| ac_reads | `groupby_scan` | 36.62ms | 38.21ms | 1.0× | 1.0% | PASS |
| ac_reads | `index_join` | 8.48ms | 11.37ms | 1.3× | 2.1% | PASS |
| ac_reads | `index_join_scan` | 3.88ms | 6.18ms | 1.6× | 2.3% | PASS |
| ac_reads | `types_table_scan` | 1.03s | 788.21ms | 0.8× | 0.8% | PASS |
| ac_reads | `table_scan` | 1.18s | 893.76ms | 0.8× | 1.1% | PASS |
| ac_reads | `oltp_read_only` | 153.68ms | 167.66ms | 1.1× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 30.34ms | 40.44ms | 1.3× | 4.9% | PASS |
| ac_writes | `oltp_insert_ac` | 32.73ms | 54.18ms | 1.7× | 4.0% | PASS |
| ac_writes | `oltp_update_index_ac` | 34.04ms | 66.77ms | 2.0× | 4.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 30.71ms | 46.96ms | 1.5× | 4.4% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 32.51ms | 57.55ms | 1.8× | 4.1% | PASS |
| ac_writes | `oltp_write_only_ac` | 32.60ms | 56.02ms | 1.7× | 2.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 30.65ms | 44.43ms | 1.4× | 3.7% | PASS |
| ac_writes | `oltp_read_write_ac` | 38.12ms | 64.20ms | 1.7× | 4.6% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 52s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 22.66ms | 38.00ms | 59.6% | 1.6% | PASS |
| `status_dirty_many_tables` | 25.11ms | 42.00ms | 59.8% | 0.9% | PASS |
| `diff_regular_working_one_table` | 21.80ms | 33.00ms | 66.1% | 1.3% | PASS |
| `diff_regular_working_many_tables` | 28.85ms | 50.00ms | 57.7% | 1.4% | PASS |
| `diff_stat_working_many_tables` | 28.03ms | 48.00ms | 58.4% | 0.9% | PASS |
| `diff_schema_working_many_tables` | 28.76ms | 48.00ms | 59.9% | 1.1% | PASS |
| `branch_list_many_branches` | 16.11ms | 25.00ms | 64.4% | 1.1% | PASS |
| `branch_create_delete` | 17.39ms | 27.00ms | 64.4% | 1.1% | PASS |
| `at_literal_deep_history` | 17.28ms | 28.00ms | 61.7% | 1.3% | PASS |
| `diff_literal_deep_history` | 17.12ms | 28.00ms | 61.1% | 1.1% | PASS |
| `history_literal_deep_history` | 17.69ms | 30.00ms | 59.0% | 1.1% | PASS |
| `checkout_branch_clean` | 22.80ms | 43.00ms | 53.0% | 1.0% | PASS |
| `merge_data_no_conflicts` | 18.86ms | 33.00ms | 57.1% | 0.9% | PASS |
| `merge_data_secondary_index` | 642.48ms | 944.00ms | 68.1% | 0.6% | PASS |
| `merge_schema_no_conflicts` | 15.47ms | 24.00ms | 64.5% | 1.1% | PASS |
| `merge_data_conflicts` | 21.11ms | 33.00ms | 64.0% | 1.1% | PASS |
| `merge_data_conflicts_with_resolve` | 21.80ms | 34.00ms | 64.1% | 1.1% | PASS |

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
| copy_fsync | candidate | 48.470 | 46.934–64.239 | 45.221 | 2063.13 | 107968301 |
| push_initial | candidate | 307.304 | 305.107–311.165 | 306.023 | 325.41 | 107956807 |
| clone_initial | candidate | 342.891 | 338.427–343.222 | 330.977 | 291.64 | 108475105 |
| push_noop | candidate | 0.379 | 0.356–0.389 | 0.203 | — | 0 |
| fetch_noop | candidate | 0.087 | 0.080–0.101 | 0.088 | — | 0 |
| push_incremental | candidate | 42.699 | 42.374–45.473 | 41.623 | 23.42 | 7909775 |
| fetch_incremental | candidate | 49.997 | 49.047–50.141 | 48.898 | 20.00 | 7910084 |
| pull_fast_forward | candidate | 50.109 | 49.508–50.803 | 48.838 | 19.96 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.52 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.44 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.79 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.79 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.79 | 10.741 | 7.910 | 1375 | 125 |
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
| copy_fsync | candidate | 5767.210 | 5480.431–6828.447 | 310.182 | 173.39 | 1087718066 |
| push_initial | candidate | 7281.015 | 7142.504–7339.249 | 3548.026 | 137.34 | 1079566310 |
| clone_initial | candidate | 8959.336 | 8683.980–8978.424 | 3727.464 | 111.62 | 1102407396 |
| push_noop | candidate | 0.674 | 0.614–0.676 | 0.298 | — | 0 |
| fetch_noop | candidate | 0.125 | 0.124–0.139 | 0.127 | — | 0 |
| push_incremental | candidate | 239.003 | 226.574–270.425 | 177.695 | 4.18 | 15806003 |
| fetch_incremental | candidate | 248.500 | 248.064–252.501 | 178.633 | 4.02 | 15806513 |
| pull_fast_forward | candidate | 255.339 | 242.652–352.117 | 176.536 | 3.92 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 136.02 | 2091.548 | 1087.622 | 263417 | 20541 |
| clone_initial | candidate | 131.71 | 2178.346 | 1133.868 | 284083 | 32259 |
| push_noop | candidate | 44.34 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.34 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.44 | 46.583 | 15.928 | 10077 | 313 |
| fetch_incremental | candidate | 50.50 | 62.163 | 15.928 | 13876 | 313 |
| pull_fast_forward | candidate | 50.58 | 62.166 | 16.978 | 13892 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
