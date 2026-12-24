---
type: "[[Concepts]]"
status: developed
aliases:
  - For-each loop
  - Zanka for-each
  - for-each
---

# Enhanced For Loop

## Definition

The **for-each loop** is a special form of the [[For Loop|for loop]] that walks through all elements of an [[Array|array]] in order, without an index:

```java
for (int element: t) {
	System.out.println(element);
}
```

## Explanation

- Use it when we are **not interested in the indices** (*tukaj nas ne zanimajo indeksi*), e.g. printing, summing, finding the minimum.
- The loop variable is a **copy** of the element. Changing it does not change the array; for that we need an index (`t[i]++`).
- For an array of [[Reference Type|reference types]] the copy is a pointer, so the object it points to *can* be changed through it, but the array element still points to the same object.
- For a [[Two-dimensional Array|two-dimensional array]] the outer loop goes over the rows (each is an `int[]`), the inner one over the elements of a row.

## Examples

**This does not work** (Programming 1, lecture 5):

```java
public static void povecajZa1(int[] t) {
        for (int element: t) { // ta element je kopija torej ne vplivamo na original
            element++;
        }
    }
```

**Printing a 2D array** (lecture 6):

```java
for (int[] vrstica: t) {
    for (int element: vrstica) {
        System.out.print(element + " ");
    }
    System.out.println();
}
```

**Volitve** (exercises week 6): `steviloGlasov` in my solution walks over the polling stations with a for-each loop.

## Connections

- [[2026-11-05 - Arrays, Searching and Sorting - 5]] — two ways of walking through an array, the loop variable is a copy (Programming 1)
- [[2026-11-12 - Reference Types, 2D Arrays and Classes - 6]] — printing a 2D array with nested for-each loops (Programming 1)
- [[2026-11-16 - Exercises for Reference Types, 2D Arrays and Classes - 6]] — `steviloGlasov` with a for-each loop (Programming 1)
- [[For Loop]], [[Array]], [[Two-dimensional Array]], [[Nested Loop]]

## Sources

- Slides: [[Sources/programming_1/prosojnice/05_tabele_h.pdf|05 Tabele]] (Luka Fürst), the for-each loop pp. 10–12, over a 2D array p. 57
