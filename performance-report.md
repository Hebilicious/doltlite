# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-19 16:53 UTC
>
> Commit: [`37f20e96afeff37eb3afa463f9639df9eaf65a29`](https://github.com/dolthub/doltlite/commit/37f20e96afeff37eb3afa463f9639df9eaf65a29)
>
> Runner: ubuntu24 20261129.29.1
>
> [GitHub Actions run](https://github.com/Hebilicious/doltlite/actions/runs/50502741415)

The SQL workloads compare optimized DoltLite against stock SQLite on the same GitHub-hosted runner, alternating execution order on each repetition. Version-control sections measure DoltLite latency. Reported timings are medians. Paired-ratio noise is the median absolute deviation of the paired DoltLite/SQLite ratios, expressed as a percentage.

## SQL workload summary

The primary view aggregates all key shapes and compares DoltLite with SQLite by storage mode and operation class. Mean multiple is the average over workloads of each workload's paired DoltLite/SQLite ratio, so every workload counts equally whatever its run time.

### In-memory

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 1.09× | 2.0% | **PASS** |
| Writes | 1.63× | 1.5% | **PASS** |

### File-backed

| Operation | Mean multiple | Paired-ratio noise | Result |
|---|---:|---:|---|
| Reads | 0.81× | 1.2% | **PASS** |
| Writes | 0.99× | 4.4% | **PASS** |
| Autocommit writes | 1.92× | 2.9% | **PASS** |

The absolute ceiling is 2.3× per ordinary workload and 1.8× for a section average. Durable autocommit writes use 3.6× and 2.6× ceilings respectively. A breach counts only when the median of the paired ratios exceeds the same ceiling.

<details>
<summary>Key-shape and individual-workload breakdown</summary>

The integer, text, blob, and composite primary-key runs verify that performance holds across key shapes.

| Storage | Operation | Key shape | Workloads | Samples/workload | Mean multiple | Paired-ratio noise | Result |
|---|---|---|---:|---:|---:|---:|---|
| In-memory | Reads | int | 15 | 55 | 1.14× | 1.1% | **PASS** |
| In-memory | Reads | textpk | 15 | 55 | 0.99× | 2.1% | **PASS** |
| In-memory | Reads | blobpk | 15 | 55 | 1.12× | 2.3% | **PASS** |
| In-memory | Reads | compositepk | 15 | 55 | 1.12× | 2.0% | **PASS** |
| In-memory | Writes | int | 8 | 55 | 1.65× | 0.7% | **PASS** |
| In-memory | Writes | textpk | 8 | 55 | 1.60× | 1.5% | **PASS** |
| In-memory | Writes | blobpk | 8 | 55 | 1.69× | 2.1% | **PASS** |
| In-memory | Writes | compositepk | 8 | 55 | 1.58× | 1.6% | **PASS** |
| File-backed | Reads | int | 15 | 55 | 0.92× | 0.8% | **PASS** |
| File-backed | Reads | textpk | 15 | 55 | 0.76× | 1.1% | **PASS** |
| File-backed | Reads | blobpk | 15 | 55 | 0.76× | 1.7% | **PASS** |
| File-backed | Reads | compositepk | 15 | 55 | 0.81× | 1.4% | **PASS** |
| File-backed | Writes | int | 8 | 55 | 0.97× | 3.2% | **PASS** |
| File-backed | Writes | textpk | 8 | 55 | 0.95× | 6.6% | **PASS** |
| File-backed | Writes | blobpk | 8 | 55 | 1.05× | 3.4% | **PASS** |
| File-backed | Writes | compositepk | 8 | 55 | 1.00× | 4.5% | **PASS** |
| File-backed | Autocommit reads | int | 15 | 55 | 1.08× | 0.8% | **PASS** |
| File-backed | Autocommit reads | textpk | 15 | 55 | 0.95× | 1.1% | **PASS** |
| File-backed | Autocommit reads | blobpk | 15 | 55 | 1.02× | 2.0% | **PASS** |
| File-backed | Autocommit reads | compositepk | 15 | 55 | 1.03× | 1.8% | **PASS** |
| File-backed | Autocommit writes | int | 8 | 55 | 1.88× | 2.8% | **PASS** |
| File-backed | Autocommit writes | textpk | 8 | 55 | 2.32× | 29.9% | **PASS** |
| File-backed | Autocommit writes | blobpk | 8 | 55 | 1.63× | 2.6% | **PASS** |
| File-backed | Autocommit writes | compositepk | 8 | 55 | 1.84× | 2.7% | **PASS** |

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 22.13ms | 24.47ms | 1.1× | 1.0% | PASS |
| mem_reads | `oltp_range_select` | 10.04ms | 11.50ms | 1.1× | 0.8% | PASS |
| mem_reads | `oltp_sum_range` | 8.95ms | 10.43ms | 1.2× | 1.1% | PASS |
| mem_reads | `oltp_order_range` | 2.59ms | 2.80ms | 1.1× | 1.1% | PASS |
| mem_reads | `oltp_distinct_range` | 3.52ms | 3.85ms | 1.1× | 1.3% | PASS |
| mem_reads | `oltp_index_scan` | 3.62ms | 4.68ms | 1.3× | 1.0% | PASS |
| mem_reads | `select_random_points` | 12.98ms | 11.38ms | 0.9× | 1.1% | PASS |
| mem_reads | `select_random_ranges` | 4.07ms | 4.29ms | 1.1× | 1.4% | PASS |
| mem_reads | `covering_index_scan` | 6.55ms | 9.33ms | 1.4× | 0.7% | PASS |
| mem_reads | `groupby_scan` | 30.61ms | 31.49ms | 1.0× | 0.4% | PASS |
| mem_reads | `index_join` | 5.25ms | 7.97ms | 1.5× | 1.1% | PASS |
| mem_reads | `index_join_scan` | 2.88ms | 5.09ms | 1.8× | 1.7% | PASS |
| mem_reads | `types_table_scan` | 1.01s | 737.18ms | 0.7× | 2.0% | PASS |
| mem_reads | `table_scan` | 1.20s | 804.38ms | 0.7× | 0.9% | PASS |
| mem_reads | `oltp_read_only` | 99.21ms | 109.93ms | 1.1× | 1.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 146.35ms | 220.09ms | 1.5× | 0.5% | PASS |
| mem_writes | `oltp_insert` | 13.13ms | 22.40ms | 1.7× | 0.5% | PASS |
| mem_writes | `oltp_update_index` | 46.48ms | 86.83ms | 1.9× | 1.1% | PASS |
| mem_writes | `oltp_update_non_index` | 30.92ms | 50.41ms | 1.6× | 1.3% | PASS |
| mem_writes | `oltp_delete_insert` | 40.96ms | 66.77ms | 1.6× | 0.8% | PASS |
| mem_writes | `oltp_write_only` | 19.41ms | 39.65ms | 2.0× | 0.7% | PASS |
| mem_writes | `types_delete_insert` | 21.60ms | 28.00ms | 1.3× | 0.7% | PASS |
| mem_writes | `oltp_read_write` | 62.64ms | 92.66ms | 1.5× | 1.0% | PASS |
| file_reads | `oltp_point_select` | 51.81ms | 31.26ms | 0.6× | 0.5% | PASS |
| file_reads | `oltp_range_select` | 13.34ms | 12.56ms | 0.9× | 0.6% | PASS |
| file_reads | `oltp_sum_range` | 12.48ms | 11.43ms | 0.9× | 1.5% | PASS |
| file_reads | `oltp_order_range` | 3.00ms | 3.00ms | 1.0× | 1.0% | PASS |
| file_reads | `oltp_distinct_range` | 3.92ms | 4.04ms | 1.0× | 0.9% | PASS |
| file_reads | `oltp_index_scan` | 6.87ms | 5.54ms | 0.8× | 0.9% | PASS |
| file_reads | `select_random_points` | 16.45ms | 12.37ms | 0.8× | 1.1% | PASS |
| file_reads | `select_random_ranges` | 7.24ms | 5.06ms | 0.7× | 0.6% | PASS |
| file_reads | `covering_index_scan` | 9.90ms | 10.24ms | 1.0× | 0.5% | PASS |
| file_reads | `groupby_scan` | 30.97ms | 31.76ms | 1.0× | 0.5% | PASS |
| file_reads | `index_join` | 7.23ms | 8.40ms | 1.2× | 1.2% | PASS |
| file_reads | `index_join_scan` | 3.31ms | 5.27ms | 1.6× | 1.7% | PASS |
| file_reads | `types_table_scan` | 1.02s | 706.96ms | 0.7× | 0.7% | PASS |
| file_reads | `table_scan` | 1.21s | 798.72ms | 0.7× | 0.8% | PASS |
| file_reads | `oltp_read_only` | 141.69ms | 119.61ms | 0.8× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 195.90ms | 277.48ms | 1.4× | 2.6% | PASS |
| file_writes | `oltp_insert` | 35.94ms | 35.72ms | 1.0× | 4.9% | PASS |
| file_writes | `oltp_update_index` | 147.25ms | 145.87ms | 1.0× | 1.6% | PASS |
| file_writes | `oltp_update_non_index` | 118.87ms | 93.89ms | 0.8× | 3.2% | PASS |
| file_writes | `oltp_delete_insert` | 127.14ms | 115.80ms | 0.9× | 1.8% | PASS |
| file_writes | `oltp_write_only` | 96.48ms | 84.44ms | 0.9× | 3.3% | PASS |
| file_writes | `types_delete_insert` | 79.71ms | 61.91ms | 0.8× | 4.5% | PASS |
| file_writes | `oltp_read_write` | 139.30ms | 136.64ms | 1.0× | 4.0% | PASS |
| ac_reads | `oltp_point_select` | 31.23ms | 30.94ms | 1.0× | 0.6% | PASS |
| ac_reads | `oltp_range_select` | 11.24ms | 12.53ms | 1.1× | 0.6% | PASS |
| ac_reads | `oltp_sum_range` | 10.55ms | 11.43ms | 1.1× | 0.7% | PASS |
| ac_reads | `oltp_order_range` | 2.77ms | 2.97ms | 1.1× | 1.1% | PASS |
| ac_reads | `oltp_distinct_range` | 3.69ms | 4.03ms | 1.1× | 1.0% | PASS |
| ac_reads | `oltp_index_scan` | 4.96ms | 5.57ms | 1.1× | 0.9% | PASS |
| ac_reads | `select_random_points` | 14.75ms | 12.50ms | 0.8× | 0.8% | PASS |
| ac_reads | `select_random_ranges` | 5.32ms | 5.06ms | 1.0× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 7.83ms | 10.29ms | 1.3× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 30.83ms | 31.81ms | 1.0× | 0.4% | PASS |
| ac_reads | `index_join` | 6.25ms | 8.66ms | 1.4× | 1.2% | PASS |
| ac_reads | `index_join_scan` | 3.20ms | 5.36ms | 1.7× | 1.9% | PASS |
| ac_reads | `types_table_scan` | 1.06s | 788.89ms | 0.7× | 1.4% | PASS |
| ac_reads | `table_scan` | 1.25s | 819.43ms | 0.7× | 0.5% | PASS |
| ac_reads | `oltp_read_only` | 116.53ms | 122.69ms | 1.1× | 0.8% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 29.29ms | 38.99ms | 1.3× | 2.7% | PASS |
| ac_writes | `oltp_insert_ac` | 30.59ms | 55.74ms | 1.8× | 2.9% | PASS |
| ac_writes | `oltp_update_index_ac` | 32.61ms | 77.27ms | 2.4× | 3.4% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 29.05ms | 50.00ms | 1.7× | 3.9% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 30.54ms | 63.44ms | 2.1× | 2.5% | PASS |
| ac_writes | `oltp_write_only_ac` | 31.15ms | 62.03ms | 2.0× | 2.9% | PASS |
| ac_writes | `types_delete_insert_ac` | 28.44ms | 50.10ms | 1.8× | 2.3% | PASS |
| ac_writes | `oltp_read_write_ac` | 33.88ms | 65.95ms | 1.9× | 2.4% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 33.40ms | 30.27ms | 0.9× | 2.0% | PASS |
| mem_reads | `oltp_range_select` | 16.34ms | 12.99ms | 0.8× | 1.8% | PASS |
| mem_reads | `oltp_sum_range` | 14.12ms | 12.47ms | 0.9× | 2.5% | PASS |
| mem_reads | `oltp_order_range` | 2.99ms | 2.85ms | 1.0× | 1.5% | PASS |
| mem_reads | `oltp_distinct_range` | 3.78ms | 3.67ms | 1.0× | 1.2% | PASS |
| mem_reads | `oltp_index_scan` | 3.36ms | 5.05ms | 1.5× | 2.1% | PASS |
| mem_reads | `select_random_points` | 20.24ms | 16.58ms | 0.8× | 5.2% | PASS |
| mem_reads | `select_random_ranges` | 5.89ms | 5.08ms | 0.9× | 2.1% | PASS |
| mem_reads | `covering_index_scan` | 6.11ms | 8.39ms | 1.4× | 1.5% | PASS |
| mem_reads | `groupby_scan` | 30.03ms | 29.35ms | 1.0× | 1.3% | PASS |
| mem_reads | `index_join` | 9.77ms | 8.07ms | 0.8× | 2.5% | PASS |
| mem_reads | `index_join_scan` | 3.37ms | 5.47ms | 1.6× | 3.0% | PASS |
| mem_reads | `types_table_scan` | 1.02s | 785.56ms | 0.8× | 3.3% | PASS |
| mem_reads | `table_scan` | 1.24s | 884.72ms | 0.7× | 1.2% | PASS |
| mem_reads | `oltp_read_only` | 126.44ms | 113.49ms | 0.9× | 2.1% | PASS |
| mem_writes | `oltp_bulk_insert` | 194.85ms | 261.30ms | 1.3× | 0.6% | PASS |
| mem_writes | `oltp_insert` | 14.65ms | 30.60ms | 2.1× | 1.1% | PASS |
| mem_writes | `oltp_update_index` | 59.66ms | 110.19ms | 1.8× | 3.1% | PASS |
| mem_writes | `oltp_update_non_index` | 45.32ms | 66.90ms | 1.5× | 2.2% | PASS |
| mem_writes | `oltp_delete_insert` | 48.54ms | 80.63ms | 1.7× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 23.74ms | 45.48ms | 1.9× | 1.3% | PASS |
| mem_writes | `types_delete_insert` | 32.60ms | 37.69ms | 1.2× | 1.3% | PASS |
| mem_writes | `oltp_read_write` | 77.95ms | 103.32ms | 1.3× | 1.7% | PASS |
| file_reads | `oltp_point_select` | 99.39ms | 45.92ms | 0.5× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 21.74ms | 14.12ms | 0.6× | 1.2% | PASS |
| file_reads | `oltp_sum_range` | 19.96ms | 13.62ms | 0.7× | 1.2% | PASS |
| file_reads | `oltp_order_range` | 3.68ms | 3.02ms | 0.8× | 1.0% | PASS |
| file_reads | `oltp_distinct_range` | 4.51ms | 3.82ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 10.43ms | 6.88ms | 0.7× | 1.1% | PASS |
| file_reads | `select_random_points` | 25.58ms | 18.28ms | 0.7× | 1.3% | PASS |
| file_reads | `select_random_ranges` | 12.82ms | 6.79ms | 0.5× | 0.9% | PASS |
| file_reads | `covering_index_scan` | 13.33ms | 10.07ms | 0.8× | 0.8% | PASS |
| file_reads | `groupby_scan` | 29.95ms | 29.47ms | 1.0× | 0.9% | PASS |
| file_reads | `index_join` | 13.14ms | 9.14ms | 0.7× | 1.2% | PASS |
| file_reads | `index_join_scan` | 4.07ms | 5.57ms | 1.4× | 1.2% | PASS |
| file_reads | `types_table_scan` | 873.87ms | 728.48ms | 0.8× | 0.4% | PASS |
| file_reads | `table_scan` | 994.34ms | 803.19ms | 0.8× | 0.5% | PASS |
| file_reads | `oltp_read_only` | 212.22ms | 131.29ms | 0.6× | 0.6% | PASS |
| file_writes | `oltp_bulk_insert` | 289.87ms | 333.85ms | 1.2× | 4.4% | PASS |
| file_writes | `oltp_insert` | 34.48ms | 52.56ms | 1.5× | 6.5% | PASS |
| file_writes | `oltp_update_index` | 183.31ms | 194.24ms | 1.1× | 6.8% | PASS |
| file_writes | `oltp_update_non_index` | 172.98ms | 135.50ms | 0.8× | 16.4% | PASS |
| file_writes | `oltp_delete_insert` | 192.09ms | 150.30ms | 0.8× | 7.7% | PASS |
| file_writes | `oltp_write_only` | 127.38ms | 105.30ms | 0.8× | 4.9% | PASS |
| file_writes | `types_delete_insert` | 151.59ms | 83.74ms | 0.6× | 10.5% | PASS |
| file_writes | `oltp_read_write` | 190.21ms | 161.44ms | 0.8× | 4.2% | PASS |
| ac_reads | `oltp_point_select` | 53.69ms | 46.28ms | 0.9× | 1.6% | PASS |
| ac_reads | `oltp_range_select` | 17.78ms | 14.23ms | 0.8× | 2.1% | PASS |
| ac_reads | `oltp_sum_range` | 16.04ms | 13.87ms | 0.9× | 2.0% | PASS |
| ac_reads | `oltp_order_range` | 3.35ms | 3.02ms | 0.9× | 1.2% | PASS |
| ac_reads | `oltp_distinct_range` | 4.15ms | 3.84ms | 0.9× | 0.9% | PASS |
| ac_reads | `oltp_index_scan` | 5.96ms | 6.91ms | 1.2× | 1.1% | PASS |
| ac_reads | `select_random_points` | 21.41ms | 18.50ms | 0.9× | 1.5% | PASS |
| ac_reads | `select_random_ranges` | 8.16ms | 6.81ms | 0.8× | 0.9% | PASS |
| ac_reads | `covering_index_scan` | 8.76ms | 10.14ms | 1.2× | 0.7% | PASS |
| ac_reads | `groupby_scan` | 29.59ms | 29.43ms | 1.0× | 0.8% | PASS |
| ac_reads | `index_join` | 11.02ms | 9.12ms | 0.8× | 1.1% | PASS |
| ac_reads | `index_join_scan` | 3.69ms | 5.65ms | 1.5× | 2.1% | PASS |
| ac_reads | `types_table_scan` | 875.27ms | 727.95ms | 0.8× | 0.5% | PASS |
| ac_reads | `table_scan` | 994.41ms | 802.40ms | 0.8× | 0.7% | PASS |
| ac_reads | `oltp_read_only` | 143.98ms | 131.03ms | 0.9× | 1.0% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.16ms | 34.17ms | 1.6× | 39.6% | PASS |
| ac_writes | `oltp_insert_ac` | 24.40ms | 46.86ms | 1.9× | 20.5% | PASS |
| ac_writes | `oltp_update_index_ac` | 22.91ms | 83.59ms | 3.6× (paired 3.5×) | 19.1% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.41ms | 46.01ms | 2.1× | 27.2% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 27.96ms | 69.11ms | 2.5× | 55.0% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.00ms | 58.41ms | 2.4× | 29.1% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.00ms | 50.01ms | 2.2× | 30.8% | PASS |
| ac_writes | `oltp_read_write_ac` | 34.46ms | 70.88ms | 2.1× | 43.7% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.81ms | 21.15ms | 1.1× | 2.1% | PASS |
| mem_reads | `oltp_range_select` | 8.62ms | 8.88ms | 1.0× | 3.3% | PASS |
| mem_reads | `oltp_sum_range` | 8.24ms | 8.71ms | 1.1× | 2.6% | PASS |
| mem_reads | `oltp_order_range` | 1.87ms | 2.01ms | 1.1× | 2.6% | PASS |
| mem_reads | `oltp_distinct_range` | 2.44ms | 2.52ms | 1.0× | 2.3% | PASS |
| mem_reads | `oltp_index_scan` | 2.33ms | 3.67ms | 1.6× | 2.6% | PASS |
| mem_reads | `select_random_points` | 12.43ms | 12.41ms | 1.0× | 3.0% | PASS |
| mem_reads | `select_random_ranges` | 3.68ms | 3.65ms | 1.0× | 3.6% | PASS |
| mem_reads | `covering_index_scan` | 3.92ms | 5.45ms | 1.4× | 1.7% | PASS |
| mem_reads | `groupby_scan` | 19.25ms | 19.38ms | 1.0× | 2.0% | PASS |
| mem_reads | `index_join` | 6.70ms | 5.89ms | 0.9× | 2.5% | PASS |
| mem_reads | `index_join_scan` | 2.03ms | 4.44ms | 2.2× | 1.2% | PASS |
| mem_reads | `types_table_scan` | 657.88ms | 469.85ms | 0.7× | 1.8% | PASS |
| mem_reads | `table_scan` | 747.37ms | 536.41ms | 0.7× | 1.3% | PASS |
| mem_reads | `oltp_read_only` | 71.48ms | 73.29ms | 1.0× | 2.0% | PASS |
| mem_writes | `oltp_bulk_insert` | 138.89ms | 193.36ms | 1.4× | 1.7% | PASS |
| mem_writes | `oltp_insert` | 10.81ms | 21.87ms | 2.0× | 2.2% | PASS |
| mem_writes | `oltp_update_index` | 38.41ms | 76.61ms | 2.0× | 1.7% | PASS |
| mem_writes | `oltp_update_non_index` | 28.86ms | 46.55ms | 1.6× | 2.2% | PASS |
| mem_writes | `oltp_delete_insert` | 31.23ms | 57.29ms | 1.8× | 2.0% | PASS |
| mem_writes | `oltp_write_only` | 16.91ms | 33.89ms | 2.0× | 2.2% | PASS |
| mem_writes | `types_delete_insert` | 23.02ms | 27.26ms | 1.2× | 2.4% | PASS |
| mem_writes | `oltp_read_write` | 51.43ms | 74.26ms | 1.4× | 1.5% | PASS |
| file_reads | `oltp_point_select` | 73.31ms | 34.95ms | 0.5× | 1.6% | PASS |
| file_reads | `oltp_range_select` | 14.72ms | 10.31ms | 0.7× | 1.7% | PASS |
| file_reads | `oltp_sum_range` | 14.63ms | 10.17ms | 0.7× | 2.0% | PASS |
| file_reads | `oltp_order_range` | 2.62ms | 2.23ms | 0.9× | 2.4% | PASS |
| file_reads | `oltp_distinct_range` | 3.14ms | 2.71ms | 0.9× | 1.4% | PASS |
| file_reads | `oltp_index_scan` | 7.96ms | 5.31ms | 0.7× | 1.7% | PASS |
| file_reads | `select_random_points` | 19.39ms | 13.87ms | 0.7× | 1.2% | PASS |
| file_reads | `select_random_ranges` | 9.67ms | 5.19ms | 0.5× | 1.7% | PASS |
| file_reads | `covering_index_scan` | 9.78ms | 7.28ms | 0.7× | 2.2% | PASS |
| file_reads | `groupby_scan` | 20.50ms | 19.66ms | 1.0× | 2.2% | PASS |
| file_reads | `index_join` | 10.33ms | 7.37ms | 0.7× | 2.6% | PASS |
| file_reads | `index_join_scan` | 3.16ms | 4.57ms | 1.4× | 2.1% | PASS |
| file_reads | `types_table_scan` | 663.12ms | 473.44ms | 0.7× | 2.0% | PASS |
| file_reads | `table_scan` | 748.88ms | 541.87ms | 0.7× | 1.2% | PASS |
| file_reads | `oltp_read_only` | 147.22ms | 93.09ms | 0.6× | 1.2% | PASS |
| file_writes | `oltp_bulk_insert` | 205.48ms | 255.56ms | 1.2× | 3.3% | PASS |
| file_writes | `oltp_insert` | 19.00ms | 42.72ms | 2.2× | 7.2% | PASS |
| file_writes | `oltp_update_index` | 140.02ms | 156.03ms | 1.1× | 2.7% | PASS |
| file_writes | `oltp_update_non_index` | 119.72ms | 104.45ms | 0.9× | 3.4% | PASS |
| file_writes | `oltp_delete_insert` | 146.02ms | 122.57ms | 0.8× | 3.5% | PASS |
| file_writes | `oltp_write_only` | 108.98ms | 82.81ms | 0.8× | 4.7% | PASS |
| file_writes | `types_delete_insert` | 108.61ms | 62.69ms | 0.6× | 8.6% | PASS |
| file_writes | `oltp_read_write` | 143.40ms | 119.32ms | 0.8× | 2.5% | PASS |
| ac_reads | `oltp_point_select` | 37.55ms | 34.94ms | 0.9× | 2.0% | PASS |
| ac_reads | `oltp_range_select` | 10.89ms | 10.38ms | 1.0× | 1.6% | PASS |
| ac_reads | `oltp_sum_range` | 10.47ms | 10.17ms | 1.0× | 2.6% | PASS |
| ac_reads | `oltp_order_range` | 2.17ms | 2.23ms | 1.0× | 2.4% | PASS |
| ac_reads | `oltp_distinct_range` | 2.67ms | 2.71ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_index_scan` | 4.21ms | 5.33ms | 1.3× | 2.3% | PASS |
| ac_reads | `select_random_points` | 14.85ms | 13.83ms | 0.9× | 2.3% | PASS |
| ac_reads | `select_random_ranges` | 5.81ms | 5.22ms | 0.9× | 2.0% | PASS |
| ac_reads | `covering_index_scan` | 5.80ms | 7.35ms | 1.3× | 2.1% | PASS |
| ac_reads | `groupby_scan` | 19.78ms | 19.22ms | 1.0× | 1.8% | PASS |
| ac_reads | `index_join` | 8.19ms | 7.38ms | 0.9× | 2.2% | PASS |
| ac_reads | `index_join_scan` | 2.72ms | 4.60ms | 1.7× | 2.4% | PASS |
| ac_reads | `types_table_scan` | 661.40ms | 476.12ms | 0.7× | 1.5% | PASS |
| ac_reads | `table_scan` | 751.54ms | 545.71ms | 0.7× | 1.4% | PASS |
| ac_reads | `oltp_read_only` | 98.27ms | 93.95ms | 1.0× | 1.5% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 25.71ms | 30.22ms | 1.2× | 2.7% | PASS |
| ac_writes | `oltp_insert_ac` | 27.61ms | 41.66ms | 1.5× | 2.8% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.62ms | 59.29ms | 2.1× | 3.5% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.75ms | 34.27ms | 1.4× | 1.5% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 27.24ms | 45.66ms | 1.7× | 2.6% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.51ms | 45.70ms | 1.7× | 2.0% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.82ms | 34.71ms | 1.8× | 2.5% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.52ms | 46.61ms | 1.6× | 3.9% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio noise | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.44ms | 22.62ms | 1.1× | 1.9% | PASS |
| mem_reads | `oltp_range_select` | 11.43ms | 11.92ms | 1.0× | 2.4% | PASS |
| mem_reads | `oltp_sum_range` | 10.40ms | 11.68ms | 1.1× | 2.9% | PASS |
| mem_reads | `oltp_order_range` | 2.24ms | 2.35ms | 1.1× | 2.0% | PASS |
| mem_reads | `oltp_distinct_range` | 2.82ms | 2.95ms | 1.0× | 1.8% | PASS |
| mem_reads | `oltp_index_scan` | 2.87ms | 3.73ms | 1.3× | 2.6% | PASS |
| mem_reads | `select_random_points` | 18.27ms | 18.36ms | 1.0× | 2.0% | PASS |
| mem_reads | `select_random_ranges` | 4.64ms | 4.97ms | 1.1× | 1.5% | PASS |
| mem_reads | `covering_index_scan` | 4.45ms | 6.97ms | 1.6× | 2.0% | PASS |
| mem_reads | `groupby_scan` | 23.09ms | 23.81ms | 1.0× | 1.0% | PASS |
| mem_reads | `index_join` | 5.39ms | 7.61ms | 1.4× | 4.9% | PASS |
| mem_reads | `index_join_scan` | 3.13ms | 4.90ms | 1.6× | 2.0% | PASS |
| mem_reads | `types_table_scan` | 753.65ms | 516.63ms | 0.7× | 0.9% | PASS |
| mem_reads | `table_scan` | 902.91ms | 588.90ms | 0.7× | 2.7% | PASS |
| mem_reads | `oltp_read_only` | 99.47ms | 101.35ms | 1.0× | 2.8% | PASS |
| mem_writes | `oltp_bulk_insert` | 160.45ms | 207.16ms | 1.3× | 0.8% | PASS |
| mem_writes | `oltp_insert` | 12.42ms | 22.52ms | 1.8× | 0.8% | PASS |
| mem_writes | `oltp_update_index` | 48.69ms | 85.89ms | 1.8× | 1.5% | PASS |
| mem_writes | `oltp_update_non_index` | 37.54ms | 54.83ms | 1.5× | 1.3% | PASS |
| mem_writes | `oltp_delete_insert` | 34.99ms | 61.17ms | 1.7× | 1.8% | PASS |
| mem_writes | `oltp_write_only` | 19.56ms | 36.51ms | 1.9× | 1.7% | PASS |
| mem_writes | `types_delete_insert` | 23.04ms | 29.95ms | 1.3× | 1.6% | PASS |
| mem_writes | `oltp_read_write` | 64.36ms | 89.30ms | 1.4× | 2.0% | PASS |
| file_reads | `oltp_point_select` | 80.87ms | 40.71ms | 0.5× | 1.2% | PASS |
| file_reads | `oltp_range_select` | 18.92ms | 14.55ms | 0.8× | 1.9% | PASS |
| file_reads | `oltp_sum_range` | 17.90ms | 14.26ms | 0.8× | 1.1% | PASS |
| file_reads | `oltp_order_range` | 3.18ms | 2.81ms | 0.9× | 1.3% | PASS |
| file_reads | `oltp_distinct_range` | 3.73ms | 3.38ms | 0.9× | 1.1% | PASS |
| file_reads | `oltp_index_scan` | 9.69ms | 6.35ms | 0.7× | 1.6% | PASS |
| file_reads | `select_random_points` | 25.23ms | 20.84ms | 0.8× | 2.5% | PASS |
| file_reads | `select_random_ranges` | 10.93ms | 6.91ms | 0.6× | 1.4% | PASS |
| file_reads | `covering_index_scan` | 10.83ms | 8.29ms | 0.8× | 2.9% | PASS |
| file_reads | `groupby_scan` | 23.27ms | 23.71ms | 1.0× | 1.2% | PASS |
| file_reads | `index_join` | 8.81ms | 8.52ms | 1.0× | 2.7% | PASS |
| file_reads | `index_join_scan` | 3.66ms | 4.94ms | 1.4× | 3.4% | PASS |
| file_reads | `types_table_scan` | 739.14ms | 512.79ms | 0.7× | 1.2% | PASS |
| file_reads | `table_scan` | 854.65ms | 590.59ms | 0.7× | 1.0% | PASS |
| file_reads | `oltp_read_only` | 173.97ms | 118.05ms | 0.7× | 1.6% | PASS |
| file_writes | `oltp_bulk_insert` | 210.84ms | 254.38ms | 1.2× | 2.9% | PASS |
| file_writes | `oltp_insert` | 19.53ms | 33.03ms | 1.7× | 13.2% | PASS |
| file_writes | `oltp_update_index` | 147.48ms | 132.54ms | 0.9× | 2.0% | PASS |
| file_writes | `oltp_update_non_index` | 120.97ms | 95.60ms | 0.8× | 5.3% | PASS |
| file_writes | `oltp_delete_insert` | 115.42ms | 99.12ms | 0.9× | 2.4% | PASS |
| file_writes | `oltp_write_only` | 90.28ms | 78.60ms | 0.9× | 5.7% | PASS |
| file_writes | `types_delete_insert` | 80.23ms | 62.40ms | 0.8× | 4.4% | PASS |
| file_writes | `oltp_read_write` | 130.78ms | 131.09ms | 1.0× | 4.6% | PASS |
| ac_reads | `oltp_point_select` | 41.57ms | 40.21ms | 1.0× | 1.3% | PASS |
| ac_reads | `oltp_range_select` | 14.41ms | 14.27ms | 1.0× | 1.9% | PASS |
| ac_reads | `oltp_sum_range` | 13.41ms | 13.95ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_order_range` | 2.73ms | 2.75ms | 1.0× | 2.0% | PASS |
| ac_reads | `oltp_distinct_range` | 3.26ms | 3.31ms | 1.0× | 1.5% | PASS |
| ac_reads | `oltp_index_scan` | 5.30ms | 5.93ms | 1.1× | 2.7% | PASS |
| ac_reads | `select_random_points` | 20.59ms | 20.66ms | 1.0× | 1.8% | PASS |
| ac_reads | `select_random_ranges` | 7.01ms | 6.91ms | 1.0× | 1.2% | PASS |
| ac_reads | `covering_index_scan` | 6.56ms | 7.94ms | 1.2× | 2.2% | PASS |
| ac_reads | `groupby_scan` | 22.52ms | 23.20ms | 1.0× | 0.9% | PASS |
| ac_reads | `index_join` | 6.85ms | 8.64ms | 1.3× | 2.4% | PASS |
| ac_reads | `index_join_scan` | 3.36ms | 5.15ms | 1.5× | 2.1% | PASS |
| ac_reads | `types_table_scan` | 764.16ms | 528.36ms | 0.7× | 1.0% | PASS |
| ac_reads | `table_scan` | 842.55ms | 582.39ms | 0.7× | 0.8% | PASS |
| ac_reads | `oltp_read_only` | 115.61ms | 116.12ms | 1.0× | 1.4% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.70ms | 32.04ms | 1.5× | 3.6% | PASS |
| ac_writes | `oltp_insert_ac` | 23.59ms | 41.55ms | 1.8× | 2.4% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.27ms | 54.58ms | 2.2× | 2.8% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.94ms | 36.17ms | 1.8× | 2.7% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.37ms | 44.05ms | 2.0× | 3.4% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.08ms | 42.30ms | 1.9× | 2.2% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.39ms | 35.92ms | 1.7× | 6.2% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.23ms | 46.51ms | 1.9× | 2.4% | PASS |

</details>

</details>

## Version-control latency

Wall time: 4m 26s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 32.30ms | 38.00ms | 85.0% | 1.4% | PASS |
| `status_dirty_many_tables` | 35.93ms | 42.00ms | 85.5% | 1.0% | PASS |
| `diff_regular_working_one_table` | 31.23ms | 33.00ms | 94.6% | 1.6% | PASS |
| `diff_regular_working_many_tables` | 40.90ms | 50.00ms | 81.8% | 1.1% | PASS |
| `diff_stat_working_many_tables` | 40.10ms | 48.00ms | 83.5% | 0.8% | PASS |
| `diff_schema_working_many_tables` | 40.41ms | 48.00ms | 84.2% | 0.9% | PASS |
| `branch_list_many_branches` | 23.18ms | 25.00ms | 92.7% | 1.1% | PASS |
| `branch_create_delete` | 25.37ms | 27.00ms | 94.0% | 1.3% | PASS |
| `at_literal_deep_history` | 24.94ms | 28.00ms | 89.1% | 1.5% | PASS |
| `diff_literal_deep_history` | 25.06ms | 28.00ms | 89.5% | 1.7% | PASS |
| `history_literal_deep_history` | 26.30ms | 30.00ms | 87.7% | 1.1% | PASS |
| `checkout_branch_clean` | 32.22ms | 43.00ms | 74.9% | 1.2% | PASS |
| `merge_data_no_conflicts` | 28.91ms | 33.00ms | 87.6% | 1.5% | PASS |
| `merge_data_secondary_index` | 869.10ms | 944.00ms | 92.1% | 0.7% | PASS |
| `merge_schema_no_conflicts` | 21.91ms | 24.00ms | 91.3% | 1.4% | PASS |
| `merge_data_conflicts` | 30.86ms | 33.00ms | 93.5% | 0.9% | PASS |
| `merge_data_conflicts_with_resolve` | 31.61ms | 34.00ms | 93.0% | 1.1% | PASS |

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
| copy_fsync | candidate | 57.034 | 55.365–61.683 | 38.720 | 1753.34 | 107968301 |
| push_initial | candidate | 498.918 | 496.963–506.476 | 485.432 | 200.43 | 107956807 |
| clone_initial | candidate | 530.747 | 521.516–535.411 | 505.212 | 188.41 | 108475105 |
| push_noop | candidate | 0.674 | 0.649–0.776 | 0.359 | — | 0 |
| fetch_noop | candidate | 0.165 | 0.147–0.190 | 0.166 | — | 0 |
| push_incremental | candidate | 64.776 | 64.521–67.204 | 62.093 | 15.44 | 7909775 |
| fetch_incremental | candidate | 77.130 | 76.340–78.439 | 74.693 | 12.97 | 7910084 |
| pull_fast_forward | candidate | 78.091 | 76.099–78.616 | 75.056 | 12.81 | 7910844 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 90.38 | 175.487 | 108.763 | 18329 | 2066 |
| clone_initial | candidate | 91.38 | 215.906 | 110.833 | 27898 | 2353 |
| push_noop | candidate | 41.68 | 0.073 | 0.000 | 27 | 2 |
| fetch_noop | candidate | 41.68 | 0.068 | 0.000 | 22 | 0 |
| push_incremental | candidate | 41.68 | 10.738 | 7.910 | 1374 | 125 |
| fetch_incremental | candidate | 41.68 | 26.494 | 7.910 | 7016 | 124 |
| pull_fast_forward | candidate | 41.68 | 26.497 | 8.959 | 7032 | 142 |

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
| copy_fsync | candidate | 4152.654 | 3681.429–4158.600 | 559.759 | 240.81 | 1087718066 |
| push_initial | candidate | 5773.074 | 5682.513–6688.506 | 3052.184 | 173.22 | 1079566310 |
| clone_initial | candidate | 4546.668 | 4437.964–4666.810 | 3158.758 | 219.94 | 1102407396 |
| push_noop | candidate | 0.393 | 0.385–0.676 | 0.208 | — | 0 |
| fetch_noop | candidate | 0.084 | 0.075–0.096 | 0.085 | — | 0 |
| push_incremental | candidate | 177.629 | 175.508–181.518 | 175.936 | 5.63 | 15806003 |
| fetch_incremental | candidate | 183.709 | 182.557–184.666 | 181.190 | 5.44 | 15806513 |
| pull_fast_forward | candidate | 184.106 | 183.149–187.572 | 181.102 | 5.43 | 15807273 |

<details>
<summary>Memory and file I/O</summary>

Successful VFS bytes and VFS requests cover local and remote files during the operation; they include OS-cache hits and are not physical disk traffic. Peak RSS covers the fresh SQL process, including database open. The Python copy control is not instrumented.

| Operation | Binary | Peak RSS MiB | Read MB | Written MB | Read requests | Write requests |
|---|---|---:|---:|---:|---:|---:|
| push_initial | candidate | 134.82 | 2092.050 | 1087.622 | 263540 | 20541 |
| clone_initial | candidate | 131.95 | 2178.848 | 1133.868 | 284206 | 32259 |
| push_noop | candidate | 44.18 | 0.078 | 0.000 | 28 | 2 |
| fetch_noop | candidate | 44.18 | 0.069 | 0.000 | 22 | 0 |
| push_incremental | candidate | 56.30 | 47.098 | 15.928 | 10203 | 313 |
| fetch_incremental | candidate | 50.55 | 62.678 | 15.928 | 14002 | 313 |
| pull_fast_forward | candidate | 50.58 | 62.681 | 16.978 | 14018 | 331 |

</details>


</details>

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh`, `test/vc_perf_ceiling.sh`, and `test/remote_perf.py`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
