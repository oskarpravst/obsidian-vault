---
type: "[[Concepts]]"
status: developed
aliases:
  - Redefinicija metode
  - Redefiniranje metode
  - Overriding
  - "@Override"
---

# Method Overriding

## Definition

**Overriding** (*redefinicija metode*) means that a subclass redefines a method it inherited from its superclass ([[Inheritance|inheritance]]).

```java
@Override
public int stroski() {
    return super.stroski() + this.solnina;
}
```

## Explanation

- The redefined method must have the **same name** and the **same order of parameter types** as in the superclass.
- The access modifier must be the **same or looser** (`protected` → `protected` or `public`, never `private`).
- The return type must be the same type or a subtype of it.
- `@Override` before the header is not required, but the compiler then checks that the superclass really has a matching method, which catches mistakes.
- `super.metoda(...)` inside the redefined method calls the superclass version (anywhere in the method, several times or not at all).
- **Which version runs is decided by the type of the object, not the pointer.** That is what makes one loop over a `Student[]` array work for both kinds of students.
- **Not the same as [[Method Overloading|overloading]]:** overloading means several methods with the same name and **different** parameter types in one class; overriding means the **same** signature in a subclass.

## Examples

**Costs of a part-time student** (Programming 1, lecture 8): the general student's costs plus tuition.

```java
t[0] = new Student("Cvetka Cevc", "1", 900);
t[1] = new IzredniStudent("Drago Debeljak", "2", 300, 500);
for (int i = 0; i < t.length; i++) {
    System.out.printf("%s -> %d%n", t[i].vrniIP(), t[i].stroski());
}
```

For `Drago Debeljak` the loop calls `stroski` from `IzredniStudent` (300 + 500 = 800).

**Methods of `Object`** (lecture 9): `toString`, `equals` and `hashCode` are overridden so that objects are printed and compared by content.

## Connections

- [[2026-11-23 - Exercises for Object Methods, Static Attributes and Resizable Arrays - 7]] — `@Override` on `toString` from `Object` (Programming 1)
- [[2026-11-26 - Overloading, Constructors and Inheritance - 8]] — `@Override`, `super.stroski()`, method choice by object type (Programming 1)
- [[2026-12-03 - Abstract Classes, Type Casting and the Object Class - 9]] — implementing abstract methods, overriding `toString`, `equals`, `hashCode` (Programming 1)
- [[2026-12-07 - Exercises for Abstract Classes, Type Casting and the Object Class - 9]] — overriding in lab exercises (Programming 1)
- [[2026-12-10 - Wrapper Types, Object Vector, Dictionary and Generics - 10]] — the dictionary relies on overridden `equals` and `hashCode` (Programming 1)
- [[Inheritance]], [[Method Overloading]], [[Abstract Method]], [[Object Class]], [[Method]]

## Sources

- Slides: [[Sources/programming_1/prosojnice/07_dedovanje_h.pdf|07 Dedovanje]] (Luka Fürst), redefining a method pp. 14–16, method choice p. 21
