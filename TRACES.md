# Algorithm traces

Scores sorted descending. Initial: [3, 6, 1, 5, 2, 4]

## Selection
- Pass 1: [6, 3, 1, 5, 2, 4]; cumulative comparisons: 5
- Pass 2: [6, 5, 1, 3, 2, 4]; cumulative comparisons: 9
- Pass 3: [6, 5, 4, 3, 2, 1]; cumulative comparisons: 12
- Pass 4: [6, 5, 4, 3, 2, 1]; cumulative comparisons: 14
- Pass 5: [6, 5, 4, 3, 2, 1]; cumulative comparisons: 15

## Insertion
- Pass 1: [6, 3, 1, 5, 2, 4]; cumulative comparisons: 1
- Pass 2: [6, 3, 1, 5, 2, 4]; cumulative comparisons: 2
- Pass 3: [6, 5, 3, 1, 2, 4]; cumulative comparisons: 5
- Pass 4: [6, 5, 3, 2, 1, 4]; cumulative comparisons: 7
- Pass 5: [6, 5, 4, 3, 2, 1]; cumulative comparisons: 11

## Binary search
Names: Ann, Bob, Cy, Dan, Eve, Fay, Gus, Hal (indices 0–7).

| Target | low | mid | high | Result | Count |
|---|---:|---:|---:|---|---:|
| Gus | 0 | 3 | 7 | Dan: move low | 1 |
| Gus | 4 | 5 | 7 | Fay: move low | 2 |
| Gus | 6 | 6 | 7 | Gus: found | 3 |
| Zed | 0 | 3 | 7 | Dan: move low | 1 |
| Zed | 4 | 5 | 7 | Fay: move low | 2 |
| Zed | 6 | 6 | 7 | Gus: move low | 3 |
| Zed | 7 | 7 | 7 | Hal: move low | 4 |
| Zed | 8 | — | 7 | return -1 | 4 |
