---
type: "[[Concepts]]"
status: developed
aliases:
  - Statična metoda
  - static
  - Static attribute
  - Statični atribut
---

# Static Method

## Definition

`static` means **bound to the [[Class|class]], not to an [[Object|object]]**. A static method has no `this`; if it needs an object, it gets it as an ordinary parameter.

```java
public static void pristejStatic(Cas cas, int h, int min) { ... }   // static
public void pristej(int h, int min) { ... }                          // non-static, uses this
```

## Explanation

- **Calls:** a static method is called on the class, `Cas.pristejStatic(malica, 1, 50);` (from another class it must be `Razred.metoda(...)`). A non-static method is called on an object, `kosilo.pristej(2, 30);`, and `this` points to `kosilo`.
- Until lecture 6 all our methods were static (`public static ...`), including `main`.
- When a method works with two objects (e.g. comparing two times), a static method would be more natural, but the practice is to use non-static methods.
- **Static attributes** (*statični atributi*) belong to the whole class and are shared by all objects (for a human: the species). They are accessed without `this`: `zapis12` or `Cas.zapis12`.
- Constants are usually `private static final` (e.g. `ZACETNA_KAPACITETA` in `VektorInt`).

## Examples

**Adding time** (Programming 1, lecture 7): both versions compute the minutes since midnight and reduce them modulo 1440 with `(noviCas % 1440 + 1440) % 1440`, because in Java `-10 % 3` is `-1`.

**Static attribute `zapis12`** (lecture 7): decides whether `toString` of every `Cas` writes the time in the American AM/PM form.

**Comparing persons** (exercises week 7): the non-static `jeStarejsaOd` and the static `starejsa`.

## Connections

- [[2026-11-16 - Exercises for Reference Types, 2D Arrays and Classes - 6]] — `public static` methods over the `int[][][]` of Volitve (Programming 1)
- [[2026-11-19 - Object Methods, Static Attributes and Resizable Arrays - 7]] — static vs non-static methods, static attributes (Programming 1)
- [[2026-11-23 - Exercises for Object Methods, Static Attributes and Resizable Arrays - 7]] — static `starejsa` (Programming 1)
- [[Method]], [[Class]], [[Object]], [[Variable Scope]]

## Sources

- Slides: [[Sources/programming_1/prosojnice/06_razrediInObjekti_h.pdf|06 Razredi in objekti]] (Luka Fürst), static method `pristejStatic` p. 25
