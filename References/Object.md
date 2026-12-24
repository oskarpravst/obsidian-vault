---
type: "[[Concepts]]"
status: developed
aliases:
  - Objekt
  - Objekti
  - Instance
---

# Object

## Definition

An **object** (*objekt*) is a group of variables of **arbitrary** types that belong to the same whole. Its variables are called **attributes** (*atributi*) and are accessed by name (`objekt.ime`). The type of an object is given by its [[Class|class]].

## Explanation

**Array vs object** (lecture 6, slides):

| | array | object |
|---|---|---|
| variables | of the same type, usually the same meaning | of arbitrary types, usually different meanings |
| called | elements | attributes |
| accessed | by index, `tabela[i]` | by name, `objekt.ime` |
| type given by | element type and number of dimensions | the class |
| created with | `new` | `new` |
| variable holds | a pointer to the array | a pointer to the object |

- Objects are [[Reference Type|reference types]]: a variable holds a **pointer** to the object, not the object.
- **Creating an object** `Cas t = new Cas(10, 35);`:
  1. `new` creates the object in memory and sets the attributes to default values (`0`, `null`, …),
  2. the [[Constructor|constructor]] is called; the arguments are copied into its parameters and the pointer to the new object into `this`,
  3. `new` returns the pointer, which is copied into `t`.
- **Identity vs equality:** `a == b` is `true` only when both point to the same object. Equal contents are checked with a method such as `jeEnakoKot` or `equals`.
- **Immutable objects** (*nespremenljivi objekti*): instead of changing attributes with setters, methods return a new object (`String` works this way).

## Examples

**Fraction** (Programming 1, lecture 6):

```java
Ulomek a = new Ulomek();
a.stevec = 3;
a.imenovalec = 5;
System.out.printf("a: %d/%d%n", a.stevec, a.imenovalec);   // a: 3/5
```

Here the attributes are not yet `private`, so `main` can set them directly; later they are set through a constructor.

**Calling a method on an object** (lecture 7): `kosilo.pristej(2, 30);`, where `this` inside `pristej` points to `kosilo`.

## Connections

- [[2026-10-22 - Loop Examples, break and switch - 3]] — first use of a class: an object of `Random` (Programming 1)
- [[2026-11-12 - Reference Types, 2D Arrays and Classes - 6]] — object vs array, attributes, `new`, `this` (Programming 1)
- [[2026-11-19 - Object Methods, Static Attributes and Resizable Arrays - 7]] — object methods, comparing objects, immutable objects (Programming 1)
- [[2026-11-23 - Exercises for Object Methods, Static Attributes and Resizable Arrays - 7]] — objects that point to other objects (Programming 1)
- [[2026-11-30 - Exercises for Overloading, Constructors and Inheritance - 8]] — a Fibonacci generator object that keeps its state in attributes (Programming 1)
- [[Class]], [[Constructor]], [[Reference Type]], [[Immutable Object]], [[Object Class]], [[Array]]

## Sources

- Slides: [[Sources/programming_1/prosojnice/06_razrediInObjekti_h.pdf|06 Razredi in objekti]] (Luka Fürst), array vs object pp. 2–4, creating and initialising an object pp. 15–18
