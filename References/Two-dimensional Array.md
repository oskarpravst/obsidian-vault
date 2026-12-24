---
type: "[[Concepts]]"
status: developed
aliases:
  - Dvodimenzionalna tabela
  - 2D array
  - Tabela tabel
---

# Two-dimensional Array

## Definition

Real **two-dimensional arrays** (*dvodimenzionalne tabele*) **do not exist in Java**. What exists are **arrays of pointers to arrays**: `T[][] t` is an [[Array|array]] whose elements are pointers to arrays of type `T[]`. "Two-dimensional array" is a common but inexact name.

```java
T[][] t = new T[m][n];
```

## Explanation

- `t[i]` is the pointer to row `i`, and `t[i][j]` is an element of that row ([[Reference Type|reference types]]).
- **Rows exist, columns do not.** A column is only a way of looking at the same index `j` in every row.
- **Rows can have different lengths.** We can first create only the array of row pointers, `new int[n][]`, and then each row separately. The rows cannot have different types.
- So we can talk about columns only when the array is a rectangle (all rows equally long).
- `t.length` is the number of rows, `t[i].length` the length of row `i`.
- The same idea goes further: `int[][][]` is an array of arrays of arrays (three "pages").

## Examples

**Printing** (Programming 1, lecture 6), with indices or with the [[Enhanced For Loop|for-each loop]]:

```java
for (int[] vrstica: t) {
    for (int element: vrstica) {
        System.out.print(element + " ");
    }
    System.out.println();
}
```

**Rows of different lengths** (lecture 6, `Stolpci`): `int[][] stopnice = new int[n][];`, then row `i` gets `new int[i + 1]`. For `n = 4` it prints `[1]`, `[1, 2]`, `[1, 2, 3]`, `[1, 2, 3, 4]`.

**Index of the maximum by columns** (lecture 6): the outer loop goes over columns `j`, the inner over rows `i`, which only works for a rectangle.

**Elections** (exercises week 6, Volitve): a three-dimensional `int[][][]`; each method walks over a different pair of dimensions.

## Connections

- [[2026-11-09 - Exercises for Arrays, Searching and Sorting - 5]] — TestSudoku reads an $N \times N$ `int[][]` (Programming 1)
- [[2026-11-12 - Reference Types, 2D Arrays and Classes - 6]] — arrays of pointers to arrays, rows of different lengths, maximum by columns (Programming 1)
- [[2026-11-16 - Exercises for Reference Types, 2D Arrays and Classes - 6]] — three-dimensional array in Volitve (Programming 1)
- [[2026-11-30 - Exercises for Overloading, Constructors and Inheritance - 8]] — Knjiznica keeps loans in a `boolean[][]` (Programming 1)
- [[Array]], [[Reference Type]], [[Enhanced For Loop]], [[Nested Loop]]

## Sources

- Slides: [[Sources/programming_1/prosojnice/05_tabele_h.pdf|05 Tabele]] (Luka Fürst), two-dimensional arrays pp. 50–54
