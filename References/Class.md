---
type: "[[Concepts]]"
status: developed
aliases:
  - Razred
  - Razredi
---

# Class

## Definition

A **class** (*razred*) describes how the individual [[Object|objects]] of a type are composed: the types and names of their attributes (*atributi*) and the [[Method|methods]] that work with them. A class is a new data type.

```java
public class Ulomek {
    private int stevec;      // attributes
    private int imenovalec;
}
```

## Explanation

- A class is usually defined in **its own file**, and the file name equals the class name (`Ulomek.java`).
- **Encapsulation:** attributes describe the state of an object. If anyone can change them, the object can get into an invalid state, so **all attributes should be `private`** and accessed only through methods. Accessing a private attribute from another class is a compile error.
- **Access modifiers** (*dostopna določila*): `public` (everywhere), `protected` (same package and subclasses), none (same package), `private` (only the same class).
- Objects are created with `new` and initialised by a [[Constructor|constructor]].
- **`static`** means bound to the class, not to an object. A static method gets the object as an ordinary parameter; a non-static one gets it through `this`. A static attribute is shared by all objects (e.g. `zapis12` in `Cas`).
- **A new type:** once we have the class `Cas`, its user thinks about time as a whole, not about hours and minutes. The internal representation could even change (e.g. only minutes from midnight).
- Classes form a hierarchy through [[Inheritance|inheritance]]; [[Object Class|`Object`]] is the superclass of every class.

## Examples

**Examples of classes** (Programming 1, lecture 6): fraction (`Ulomek`), complex number, point in 3D, date, postal address, course, student (the enrolment number is a `String`, because it can start with 0).

**Class `Cas`** (lecture 7): private `ura` and `minuta`, a constructor, getters `vrniUro()`, `plus` that returns a new `Cas`, `toString`, `jeEnakoKot` and the static attribute `zapis12`.

## Connections

- [[2026-10-22 - Loop Examples, break and switch - 3]] — first use of a class: an object of `Random` (Programming 1)
- [[2026-11-12 - Reference Types, 2D Arrays and Classes - 6]] — classes and objects, `Ulomek`, `Cas`, access modifiers (Programming 1)
- [[2026-11-19 - Object Methods, Static Attributes and Resizable Arrays - 7]] — object methods, `static`, getters, immutable types, `VektorInt` (Programming 1)
- [[2026-11-23 - Exercises for Object Methods, Static Attributes and Resizable Arrays - 7]] — lab exercises with classes (Programming 1)
- [[2026-11-26 - Overloading, Constructors and Inheritance - 8]] — several constructors, inheritance (Programming 1)
- [[2026-11-30 - Exercises for Overloading, Constructors and Inheritance - 8]] — lab exercises with classes (Programming 1)
- [[Object]], [[Constructor]], [[Method]], [[Static Method]], [[Inheritance]], [[Abstract Class]], [[Object Class]], [[Reference Type]], [[Immutable Object]]

## Sources

- Slides: [[Sources/programming_1/prosojnice/06_razrediInObjekti_h.pdf|06 Razredi in objekti]] (Luka Fürst), array vs object pp. 2–4, class pp. 5–8, constructor pp. 13–18
