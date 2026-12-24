---
type: "[[Concepts]]"
status: developed
aliases:
  - Memoizacija
  - Memo
---

# Memoization

## Definition

**Memoization** (*memoizacija*, not "memorization") means remembering the results that a [[Recursion|recursive]] method has already computed, so that each one is computed only once.

## Explanation

- **The problem:** plain recursion can compute the same subproblem many times. For Fibonacci the whole subtree of calls repeats, so the running time grows exponentially.
- **The recipe** (slides):
  1. prepare an array `memo` of size $n + 1$; at the start it contains only zeros,
  2. before computing $f(k)$, check whether `memo[k] > 0`,
  3. if so, use that value; otherwise compute it and store it in `memo[k]`.
- The method stays recursive; only repeated calls become fast.
- `0` means "not computed yet", so this only works when the real results are never `0` (otherwise a separate marker is needed).
- The memo array is passed as a parameter, so every call works with the same array ([[Reference Type|reference type]]).
- With two parameters the memo is a [[Two-dimensional Array|two-dimensional array]].

## Examples

**Fibonacci with memoization** (Programming 1, lecture 5):

```java
public static int fib(int n, int[] memo) {
    if (n <= 1) {
        return n;
    }
    if (memo[n] > 0) {
        return memo[n];
    }
    int vrednost = fib(n- 2, memo) + fib(n - 1, memo);
    memo[n] = vrednost;
    return vrednost;
}
```

```text
$ echo 40 | java FibonacciMemo
102334155
```

**Paths of an ant** (exercises week 6, Mravlja): `stPoti(v, s) = stPoti(v - 1, s) + stPoti(v, s - 1)`. `stPotiMemo` stores the results in `long[][] memo` and also checks `memo[s][v]`, because a $v \times s$ wall has as many paths as an $s \times v$ wall.

## Connections

- [[2026-11-05 - Arrays, Searching and Sorting - 5]] — Fibonacci with memoization (Programming 1)
- [[2026-11-12 - Reference Types, 2D Arrays and Classes - 6]] — memoization, not "memorization" (Programming 1)
- [[2026-11-16 - Exercises for Reference Types, 2D Arrays and Classes - 6]] — `stPotiMemo` with a 2D memo table (Programming 1)
- [[Recursion]], [[Fibonacci Sequence]], [[Array]], [[Dynamic Programming]]

## Sources

- Slides: [[Sources/programming_1/prosojnice/05_tabele_h.pdf|05 Tabele]] (Luka Fürst), Fibonacci with memoization pp. 38–42
