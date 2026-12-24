---
type: "[[Concepts]]"
status: developed
aliases:
  - Preobložitev metod
  - Overloading
  - Metode z istim imenom
---

# Method Overloading

## Definition

**Overloading** means that several [[Method|methods]] in a class share a name but have different **signatures**. The **signature** (*podpis*) of a method is its name plus the list of parameter types:

```java
public static void f(int a, double b)   // signature: f(int, double)
```

## Explanation

- The return type is **not** part of the signature, so two methods that differ only in the return type are not allowed.
- The compiler chooses which method to call from the **types of the arguments**.
- [[Constructor|Constructors]] can be overloaded too; one can call another with `this(...)` as its first statement.
- **Not the same as [[Method Overriding|overriding]]:** overloading = same name, different parameter types (usually in the same class); overriding = the same signature redefined in a subclass.
- Typical use: a public method with simple parameters that calls a private helper with the same name and extra parameters.

## Examples

**Two `izloci` methods** (Programming 1, exercises week 5): the same name with different parameters.

**Constructors of `VektorInt`** (lecture 8): `VektorInt()` calls `this(ZACETNA_KAPACITETA)`, which runs `VektorInt(int kapaciteta)`.

**Fibonacci generator** (exercises week 8): `Fibonacci()` calls `this(0, 1)`.

**Recursive search** (exercises week 9): the public `poisci` calls the private helper `poisci(String pot, String ime)`, which carries the path built so far.

## Connections

- [[2026-11-09 - Exercises for Arrays, Searching and Sorting - 5]] — two `izloci` methods (Programming 1)
- [[2026-11-26 - Overloading, Constructors and Inheritance - 8]] — signature, methods with the same name, several constructors (Programming 1)
- [[2026-11-30 - Exercises for Overloading, Constructors and Inheritance - 8]] — `Fibonacci()` calls `this(0, 1)` (Programming 1)
- [[2026-12-07 - Exercises for Abstract Classes, Type Casting and the Object Class - 9]] — private helper `poisci(String pot, String ime)` (Programming 1)
- [[Method]], [[Constructor]], [[Method Overriding]], [[Parameter]]

## Sources

- Slides: [[Sources/programming_1/prosojnice/06_razrediInObjekti_h.pdf|06 Razredi in objekti]] (Luka Fürst), methods with the same name p. 62, several constructors p. 64
