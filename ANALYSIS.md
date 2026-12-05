# Analysis

Measured using the provided harness and its fixed seed. Descending scores are already sorted.

| Input | n | Selection measured / predicted | Insertion measured / predicted | Merge measured / predicted |
|---|---:|---:|---:|---:|
| random | 10 | 45 / 45 | 34 / 9–45 | 22 / 33.2 |
| random | 100 | 4950 / 4950 | 2508 / 99–4950 | 539 / 664.4 |
| random | 1000 | 499500 / 499500 | 251218 / 999–499500 | 8736 / 9965.8 |
| ascending | 10 | 45 / 45 | 45 / 45 | 19 / 33.2 |
| ascending | 100 | 4950 / 4950 | 4950 / 4950 | 356 / 664.4 |
| ascending | 1000 | 499500 / 499500 | 499500 / 499500 | 5044 / 9965.8 |
| descending | 10 | 45 / 45 | 9 / 9 | 15 / 33.2 |
| descending | 100 | 4950 / 4950 | 99 / 99 | 316 / 664.4 |
| descending | 1000 | 499500 / 499500 | 999 / 999 | 4932 / 9965.8 |

Selection always scans the remaining entries. Insertion ranges from n−1 to n(n−1)/2 comparisons; random input falls between those bounds. Merge can stop comparing once one run is exhausted, so n log₂ n is a growth estimate rather than an exact count.

## Tenfold growth
Selection grows roughly 100 times. Insertion grows roughly 100 times for reverse or random input and 10 times for sorted input. Merge grows by about 10 times the ratio log₂(10n)/log₂(n); the measured random counts grow about 24.5 and 16.2 times.

## Choice
For 100 entries I would use insertion sort because it is simple, in place, and efficient when scores are nearly ordered. For one million entries I would use merge sort because its O(n log n) growth is much better than quadratic sorting, although it requires extra memory.
