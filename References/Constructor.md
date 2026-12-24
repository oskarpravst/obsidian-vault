---
type: "[[Concepts]]"
status: developed
aliases:
  - Konstruktor
  - Default constructor
  - Privzeti konstruktor
---

# Constructor

## Definition

A **constructor** (*konstruktor*) is a special method that is called when an [[Object|object]] is created. Its name equals the class name, it has **no return type**, and it normally sets the attributes to default or given values.

```java
public Cas(int h, int min) {   // no return type!
    this.ura = h;
    this.minuta = min;
}
```

## Explanation

- The constructor **does not create** the object; `new` does. `new` sets the attributes to default values, then calls the constructor, which gets the arguments and the pointer to the new object as `this`.
- **Several constructors** are allowed if their parameter types differ ([[Method Overloading|overloading]]).
- One constructor can call another with `this(...)`, but **only as the first statement**.
- **Default constructor** (*privzeti konstruktor*): if a class defines no constructor, the compiler adds an empty one without parameters. It exists only when we define no constructor of our own, so for a class with only `PrimerB(int x)`, `new PrimerB()` does not compile.
- **With [[Inheritance|inheritance]]:** every constructor starts with `this(...)` or `super(...)`. If it starts with neither, the compiler adds `super()`, which fails if the superclass has no constructor without parameters.
- Constructors are **not inherited**.

## Examples

**Calling another constructor** (Programming 1, lecture 8):

```java
public VektorInt() {
    this(ZACETNA_KAPACITETA); // klic konstruktorja
}

public VektorInt(int kapaciteta) {
    this.elementi = new int[kapaciteta];
    this.stElementov = 0;
}
```

**Subclass constructor** (lecture 8): the superclass constructor sets the three private attributes of `Student`, so `IzredniStudent` only adds its own:

```java
public IzredniStudent(String ip, String vpisna, int stroskiBivanja, int solnina) {
    super(ip, vpisna, stroskiBivanja);
    this.solnina = solnina;
}
```

Setting `this.ip` directly instead does not compile, because `ip` is private in `Student`.

## Connections

- [[2026-11-12 - Reference Types, 2D Arrays and Classes - 6]] — first constructor, `new` and `this` (Programming 1)
- [[2026-11-19 - Object Methods, Static Attributes and Resizable Arrays - 7]] — the constructor only sets initial values (Programming 1)
- [[2026-11-23 - Exercises for Object Methods, Static Attributes and Resizable Arrays - 7]] — constructors in lab exercises (Programming 1)
- [[2026-11-26 - Overloading, Constructors and Inheritance - 8]] — several constructors, `this(...)`, default constructor, `super(...)` (Programming 1)
- [[2026-11-30 - Exercises for Overloading, Constructors and Inheritance - 8]] — overloaded constructors in lab exercises (Programming 1)
- [[Class]], [[Object]], [[Method Overloading]], [[Inheritance]], [[Reference Type]]

## Sources

- Slides: [[Sources/programming_1/prosojnice/06_razrediInObjekti_h.pdf|06 Razredi in objekti]] (Luka Fürst), constructor pp. 13–18, default constructor p. 66; [[Sources/programming_1/prosojnice/07_dedovanje_h.pdf|07 Dedovanje]], constructors are not inherited p. 5
