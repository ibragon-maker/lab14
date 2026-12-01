# Analysis

Run `./build/analysis_main` and copy the counts here. "Ascending" input is the reverse of the order the sorts want (they sort with `score_descending`); "descending" input is already in order.

## 1. Measured comparisons (27 numbers)

| Input | n | Selection | Insertion | Merge |
| :--- | :---: | :---: | :---: | :---: |
| random | 10 | 45 | 34 | 22 |
| random | 100 | 4950 | 2508 | 539 |
| random | 1000 | 499500 | 251218 | 8736 |
| ascending | 10 | 45 | 45 | 19 |
| ascending | 100 | 4950 | 4950 | 356 |
| ascending | 1000 | 499500 | 499500 | 5044 |
| descending | 10 | 45 | 9 | 15 |
| descending | 100 | 4950 | 99 | 316 |
| descending | 1000 | 499500 | 999 | 4932 |

## 2. Predicted comparisons

Selection: n(n-1)/2. Insertion: best case and worst case. Merge: n log2 n.

| Input | n | Selection | Insertion | Merge |
| :--- | :---: | :---: | :---: | :---: |
| random | 10 | 45 | best: 9 / worst: 45 | 33 |
| random | 100 | 4950 | best: 99 / worst: 4950 | 664 |
| random | 1000 | 499500 | best: 999 / worst: 499500 | 9966 |
| ascending | 10 | 45 | best: 9 / worst: 45 | 33 |
| ascending | 100 | 4950 | best: 99 / worst: 4950 | 664 |
| ascending | 1000 | 499500 | best: 999 / worst: 499500 | 9966 |
| descending | 10 | 45 | best: 9 / worst: 45 | 33 |
| descending | 100 | 4950 | best: 99 / worst: 4950 | 664 |
| descending | 1000 | 499500 | best: 999 / worst: 499500 | 9966 |

Where the prediction and the measurement differ, say why:
Insertion sort's measured comparisons fall between the best case (n - 1 when already descending) and worst case (n(n - 1)/2 when ascending/reversed), landing around n(n - 1)/4 on random data depending on how many shifts each element needs. Merge sort's measured comparisons are lower than the rough n log2 n estimate because merge_runs stops counting pairwise comparisons as soon as either half of a subarray runs out of elements and copies the remaining items directly.

## 3. When n grows tenfold

Selection sort: Comparisons increase by roughly 100x (45 -> 4950 -> 499500) because the nested scan always does n(n - 1)/2 comparisons regardless of input order.

Insertion sort: On already-sorted (descending) data, comparisons grow by about 10x (9 -> 99 -> 999) since each element only checks once before stopping. On ascending (worst-case) data, comparisons grow by roughly 100x (45 -> 4950 -> 499500), and on random data they grow by roughly 74x to 100x (34 -> 2508 -> 251218).

Merge sort: Comparisons grow by roughly 16x to 24x rather than a flat 10x (for example, 22 -> 539 -> 8736 on random input) because the log2 n factor increases as n grows tenfold.

## 4. Which algorithm?

A leaderboard of 100 entries, and one of one million entries. Say why.
For a leaderboard of 100 entries, insertion sort is a strong choice when scores are already close to sorted (taking only 99 comparisons on descending input at n = 100 versus 4950 for selection sort and 316 for merge sort), while remaining simple and in-place. For a leaderboard of one million entries, merge sort is the right choice because O(n log n) scales far better than quadratic algorithms—at n = 1000 merge sort stayed under 8736 comparisons whereas selection sort and ascending insertion sort already hit 499500 and would scale quadratically to massive comparison counts at one million entries.
