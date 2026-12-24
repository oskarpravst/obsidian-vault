---
type: "[[Concepts]]"
status: developed
aliases:
  - Izrecna pretvorba tipa
  - Pretvorba tipa
  - Typecasting
  - Cast
---

# Type Casting

## Definition

An **explicit type cast** (*izrecna pretvorba tipa*) changes the type of a value:

```java
(tip) izraz
```

## Explanation

**Primitive types:**

- If both operands are integers, the operation is done with integers; if at least one is a real number, it is done with real numbers. The same holds for `int` and `long`.
- Casting a real number to an integer type **cuts off the decimals** (it does not round): `(int) 2.7` is `2`.
- **Where** the cast stands matters: `(double) (a / b)` first divides integers and only then converts the result.
- A `char` is a number (its code), so `(int) 'A'` is `65` and `(char) 65` is `'A'`.
- Java refuses an implicit narrowing conversion: `int c = 3000000000L;` is a compile error (*possible lossy conversion from long to int*).

**Reference types** (with [[Inheritance|inheritance]]):

- `(T) a` compiles exactly when the pointer `a` has the type `T`, a subtype of `T`, or a supertype of `T`. Otherwise it is a compile error (`(String) lik`).
- If at runtime `a` does not point to an object of type `T` or a subtype, a `ClassCastException` is thrown.
- The result is a **new pointer of type `T` to the same object**; the object itself does not change.
- Before casting, check the real type with `instanceof`: `a instanceof R` is `true` when `a` points to an object of class `R` or one of its subclasses.
- A general container with `Object[]` elements needs a cast when an element is taken out; [[Generics|generics]] move that check to compile time.

## Examples

**Integer vs real division** (slides, lecture 1):

```java
int a = 5;
int b = 3;
int c = a / b;                    // 1
double d = (double) (a / b);      // 1.0
double e = ((double) a) / b;      // 1.6666...
int h = (int) e;                  // 1
```

**Average of three numbers** (Programming 1, lecture 1): `(x + y + z) / 3` gives `6` for 5, 6, 8; `(double) (x + y + z) / 3` or `/ 3.0` gives `6.333...`.

**Letters** (lecture 3): an `int` counter cast with `(char) znak` prints the letters `A` … `Z`; without the cast only the numbers are printed.

**Rectangle with the largest width** (lecture 9):

```java
if (lik instanceof Pravokotnik) {
    Pravokotnik p = (Pravokotnik) lik;
    ...
}
```

`Kvadrat k = (Kvadrat) l;` compiles (a subtype of `Lik`), but throws `ClassCastException` when `l` points to a `Pravokotnik` (an exam example).

## Connections

- [[2026-10-08 - Introduction to programming - 1]] — `(int) 2.7`, average with `(double)`, `char` and `int`, lossy conversion error (Programming 1)
- [[2026-10-22 - Loop Examples, break and switch - 3]] — `(char) znak`, `(int) Math.round(...)` (Programming 1)
- [[2026-12-03 - Abstract Classes, Type Casting and the Object Class - 9]] — `instanceof`, cast rules, `ClassCastException` (Programming 1)
- [[2026-12-07 - Exercises for Abstract Classes, Type Casting and the Object Class - 9]] — `instanceof SlikovnaDatoteka` and a cast (Programming 1)
- [[2026-12-10 - Wrapper Types, Object Vector, Dictionary and Generics - 10]] — casting elements of `VektorObject`, generics instead (Programming 1)
- [[Integer Overflow]], [[Inheritance]], [[Reference Type]], [[Object Class]], [[Generics]], [[Wrapper Class]]

## Sources

- Slides: [[Sources/programming_1/prosojnice/01_02_uvod_h.pdf|01–02 Uvod]] (Luka Fürst), explicit type cast pp. 23–24; [[Sources/programming_1/prosojnice/07_dedovanje_h.pdf|07 Dedovanje]], checking the object type p. 52, explicit type cast pp. 57–58
