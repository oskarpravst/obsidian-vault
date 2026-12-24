---
type: "[[Concepts]]"
status: developed
aliases:
  - Dedovanje
  - Subclass
  - Superclass
  - Podrazred
  - Nadrazred
---

# Inheritance

## Definition

**Inheritance** (*dedovanje*) is a relation between classes: the subclass has everything its superclass has, plus something more.

```java
class A { ... }
class B extends A { ... }
```

`B` is a **subclass** (*podrazred*) of `A`, and `A` is a **superclass** (*nadrazred*) of `B`; `B` is a subtype of type `A`. The relation is transitive.

## Explanation

- `B` inherits all attributes (also the private ones, which it has but cannot access directly) and all methods except the private ones. **Constructors are not inherited.**
- `B` can add its own attributes and methods, and it can redefine methods of `A` ([[Method Overriding|overriding]]).
- Every [[Constructor|constructor]] of `B` starts with `super(...)` (call the superclass constructor) or `this(...)`; otherwise the compiler adds `super()`.
- **Pointer type and object type:** a pointer of type `A` may point to an object of type `B`, but not the other way round:
  ```java
  A p = b;   // okej
  B q = a;   // napaka pri prevajanju
  ```
  The compiler (`javac`) knows only the type of the pointer; the runtime (`java`) knows the type of the object.
- **The method that is called is chosen by the type of the object, not the pointer.** So a `Student[]` array can hold students and part-time students, and each gets its own `stroski()`.
- To use a method that only the subclass has, check the real type (`instanceof`) and convert the pointer with an explicit [[Type Casting|type cast]].
- A superclass whose methods cannot be computed in general is an [[Abstract Class|abstract class]] (`Lik` with `ploscina` and `obseg`).
- Every class inherits from [[Object Class|`Object`]].

## Examples

**Student and part-time student** (Programming 1, lecture 8): `IzredniStudent extends Student` adds the attribute `solnina` and overrides `stroski()`:

```java
Student s = bojan;                 // bojan is an IzredniStudent
System.out.println(s.stroski());   // stroski from IzredniStudent
```

**Shape hierarchy** (lectures 8, 9): `Pravokotnik` and `Krog` extend `Lik`, and `Kvadrat` extends `Pravokotnik` (a square is a special rectangle). A `Lik[]` array holds all of them.

## Connections

- [[2026-11-26 - Overloading, Constructors and Inheritance - 8]] — `extends`, `super(...)`, pointer type vs object type, method choice (Programming 1)
- [[2026-12-03 - Abstract Classes, Type Casting and the Object Class - 9]] — shape hierarchy, abstract classes, `instanceof`, type cast, `Object` (Programming 1)
- [[2026-12-07 - Exercises for Abstract Classes, Type Casting and the Object Class - 9]] — inheritance in lab exercises (Programming 1)
- [[2026-12-10 - Wrapper Types, Object Vector, Dictionary and Generics - 10]] — `Object` as the common supertype for a general vector (Programming 1)
- [[Class]], [[Constructor]], [[Method Overriding]], [[Abstract Class]], [[Type Casting]], [[Object Class]], [[Reference Type]]

## Sources

- Slides: [[Sources/programming_1/prosojnice/07_dedovanje_h.pdf|07 Dedovanje]] (Luka Fürst), terminology p. 4, what is inherited p. 5, `Student` and `IzredniStudent` pp. 6–8, pointer type and object type pp. 19–23
