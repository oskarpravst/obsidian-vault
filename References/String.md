---
type: "[[Concepts]]"
status: developed
aliases:
  - Niz
  - Nizi
---

# String

## Definition

A **string** (*niz*) represents text: a sequence of characters in double quotes. `String` is a class, so it is a [[Reference Type|reference type]].

```java
String s = "tralala";
```

## Explanation

- Characters (`char`) use single quotes `'A'`, strings use double quotes `"A"`.
- `+` joins strings, and also a string with a number: `"tralala" + 123` is `"tralala123"`.
- **Strings are immutable** (*nizi so nespremenljivi*): no method changes a string. `a += "hopsasa"` creates a **new** string and makes `a` point to it.
- So building a string with `+=` in a loop creates a new string in every step. **In loops use `StringBuilder`**, a string that can be changed (`append`, `setCharAt`).
- **Compare with `equals`, not `==`.** `==` checks whether two pointers point to the same object; `equals` compares the contents.
- Useful methods from class code: `length()`, `charAt(i)`, `indexOf(c)` (returns `-1` if not found), and `String.format(...)`, which works like `printf` but returns the string (used in `toString`).
- An enrolment number is stored as a `String`, not a number, because it can start with 0.

## Examples

**Joining** (Programming 1, lecture 1):

```java
String s = "tralala";
String t = "hopsasa";
s + t      // tralalahopsasa
s + 123    // tralala123
```

**`toString` of `Cas`** (lecture 7): `return String.format("%d:%02d", this.ura, this.minuta);`

**Checking the type of a shape** (lecture 9): `lik.vrsta().equals("pravokotnik")`, never `lik.vrsta() == "pravokotnik"`.

**Validating input** (exercises week 7): `"MZ".indexOf(spol) == -1` checks that the sex is `M` or `Z`.

## Connections

- [[2026-10-08 - Introduction to programming - 1]] — `char` vs `String`, joining with `+` (Programming 1)
- [[2026-11-02 - Exercises for Methods and Recursion - 4]] — `String.format`, `StringBuilder.setCharAt` in the Christmas tree (Programming 1)
- [[2026-11-19 - Object Methods, Static Attributes and Resizable Arrays - 7]] — `String` as an immutable type, `String.format` in `toString` (Programming 1)
- [[2026-11-26 - Overloading, Constructors and Inheritance - 8]] — immutability, `StringBuilder` in loops, `VektorString` (Programming 1)
- [[2026-12-03 - Abstract Classes, Type Casting and the Object Class - 9]] — identity vs equality, `equals` (Programming 1)
- [[Char]], [[Reference Type]], [[Immutable Object]], [[StringBuilder]], [[Object Class]]

## Sources

- Slides: [[Sources/programming_1/prosojnice/01_02_uvod_h.pdf|01–02 Uvod]] (Luka Fürst), strings p. 26; [[Sources/programming_1/prosojnice/06_razrediInObjekti_h.pdf|06 Razredi in objekti]], immutable objects pp. 33–34, `StringBuilder` p. 57; [[Sources/programming_1/prosojnice/07_dedovanje_h.pdf|07 Dedovanje]], `equals` vs `==` p. 52
