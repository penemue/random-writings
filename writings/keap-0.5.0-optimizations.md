# Keap 0.5.0: Even Fewer Comparisons

[Keap](https://github.com/penemue/keap) is my priority queue for Kotlin and Java. Its main goal is to compare
elements as rarely as possible. Version [0.5.0](https://github.com/penemue/keap/releases/tag/v0.5.0) compares even less
often and does less work.

## How keap stores elements

Keap keeps its elements in an array, in the order they arrived. The array is split into pairs, and the smaller
element of each pair comes first. On top of the pairs, keap keeps a *tournament tree*. Every node of the tree holds
the smallest element of its part of the queue. The root holds the smallest element of the whole queue.

```
                1                 <- the root: the smallest element of the queue
           /         \
          1           2           <- the smallest elements of the left and the right half
        /   \       /   \
     [3 5] [1 8] [2 7] [4 6]      <- pairs of elements, the smaller one first
```

Each node is a match between the winners of its two children. A match costs one comparison.

## 1. Stop as soon as nothing changes

A new element walks up the tree and plays the winners on its way. Once it loses a match, the winner of that node
stays the same, and so does everything above it.

Say the last pair is empty, and we offer 5:

```
                2                                2
           /         \                      /         \
          3           2         offer 5    3           2      <- 5 loses to 2: stop here
        /   \       /   \       ------>  /   \       /   \
     [3 5] [8 9] [2 7] [· ·]          [3 5] [8 9] [2 7] [5 ·]
```

The 5 loses to the 2, and the walk stops after one comparison. Before 0.5.0, keap also played the root again,
2 against 3, though the result was already known.

## 2. Win without playing

Look at where a node's winner came from. If it came from the same side as the new element, and the new element has
just beaten it, the new element also beats everybody on the other side: the old winner had already beaten them.

Now offer 1:

```
                2                                1            <- the 2 came from the right, like the 1: free win
           /         \                      /         \
          3           2         offer 1    3           1      <- 1 against 2: the 1 wins
        /   \       /   \       ------>  /   \       /   \
     [3 5] [8 9] [2 7] [4 ·]          [3 5] [8 9] [2 7] [1 4] <- 1 against 4: swap
```

- In its pair, the 1 beats the 4. One comparison.
- At the right node, the 1 beats the 2. One more comparison.
- At the root, the 2 came from the right, the same side as the 1, and it had already beaten the 3. So the 1 takes
  the root without a match.

Two comparisons instead of three. Offering smaller and smaller elements costs one comparison per element.

Removal works the same way. When an element leaves, only the nodes it was the winner of replay their matches.

## 3. Grow without rebuilding

When the array is full, keap moves to a larger one. Before 0.5.0, it then rebuilt the whole tree, which cost about
one comparison per element.

Now, if the queue has no holes left by removed elements, keap reuses the old tree as the left part of the new one:

```
      before                         after
        1                              1
      /   \                       /         \
     1     2                     1          empty      <- the new right half is empty
    / \   / \                  /   \
  [3 5][1 8][2 7][4 6]        1     2
                             / \   / \
                           [3 5][1 8][2 7][4 6]  [· ·][· ·][· ·][· ·]
```

Growing costs no comparisons. A queue filled element by element needs as many comparisons as one created large
enough from the start.

## 4. Loops instead of recursion

Keap updates the winners on the way from a pair to the root in a loop instead of recursive calls, which is cheaper.
As before, if the comparator throws, the queue stays unchanged.

## Results

On random input, keap needs fewer comparisons than `java.util.PriorityQueue`:

| Operation | Comparisons           |
|-----------|-----------------------|
| heapify   | about 1.9 times fewer |
| offer     | about 1.5 times fewer |
| poll      | about 1.9 times fewer |

Benchmark results, keap against `java.util.PriorityQueue`:

| Operation                    | 0.4.1             | 0.5.0             |
|------------------------------|-------------------|-------------------|
| heapify                      | 1.93 times faster | 2.19 times faster |
| peek                         | 1.29 times faster | 1.48 times faster |
| poll                         | 1.09 times faster | 1.15 times faster |
| offer of decreasing elements | 1.37 times faster | 1.68 times faster |
| offer of increasing elements | 1.77 times slower | 1.36 times slower |

Full benchmark results are in the [readme](https://github.com/penemue/keap#benchmarks), and the details of how keap
works are in [How Keap Works](https://github.com/penemue/keap/blob/master/docs/how-it-works.md).
