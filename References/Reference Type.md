---
type: "[[Concepts]]"
status: developed
aliases:
  - Referenčni tip
  - Pointer
  - Kazalec
  - Reference
  - Referenca
---

# Reference Type

## Definition

Java has two kinds of data types:

1. **[[Primitive Type|primitive types]]** (*primitivni tipi*: `byte`, `short`, `int`, `long`, `float`, `double`, `boolean`, `char`): the variable holds the value itself,
2. **reference types** (*referenčni tipi*: `T[]`, `String`, `Scanner`, every [[Class|class]]): the variable holds a **pointer** (*kazalec*) to the array or [[Object|object]].

A pointer is the memory address of the array or object: *pomnilniški naslov = kazalec = referenca*.

## Explanation

- **Copying always copies the value of the variable.** For a reference type that value is the address, so after `int[] b = a;` both variables point to the **same** array.
- The lecturer's picture: a pointer is like a slip of paper that points to a person. Copying the slip gives two slips, but still one person; if the person changes, both slips "see" the change.
- **Passing to a [[Method|method]]** works the same way: the parameter is a copy of the pointer. Changing an element through it changes the caller's array, but making the parameter point to a new array does not change the caller's variable.
- `new` creates the array or object and **returns a pointer** to it, which is then copied into the variable.
- `null` is the null address, a pointer that points nowhere. It is the default value of reference-type elements in a new array.
- `==` on pointers compares **addresses** (the same object?), not contents. Contents are compared with a method such as `equals`.
- With [[Inheritance|inheritance]] a pointer has its own type, which can be a supertype of the object's type: `Student s = bojan;` where `bojan` is an `IzredniStudent`.
- Memory that no pointer points to any more is deleted by the [[Garbage Collector|garbage collector]] (*smetar*).

## Examples

**Two variables, one array** (Programming 1, lecture 6):

```text
jshell> int[] a = {1, 2, 3};
jshell> int[] b = a;
jshell> b[0] = 42;
jshell> a
a ==> int[3] { 42, 2, 3 }
```

**Passing to a method** (lecture 6):

```java
public static int[] f(int aa, int[] tt, int[] uu) {
	aa = 66;               // only the copy changes, a in main stays 42
	tt[1] = 10;            // changes the array that t also points to
	uu = new int[]{7, 8};  // uu points to a new array, u is unchanged
	return uu;
}
```

**Two-dimensional arrays** (lecture 6): Java has no real 2D arrays, only arrays of pointers to arrays. Rows exist, columns do not, and the rows can have different lengths.

**Setters are risky** (lecture 7): if two variables point to the same `Cas`, a setter changes the time for both. That is why the class returns a new object instead ([[Immutable Object|immutable objects]]).

## Connections

- [[2026-11-12 - Reference Types, 2D Arrays and Classes - 6]] — primitive vs reference types, copying, passing arrays to methods, 2D arrays (Programming 1)
- [[2026-11-19 - Object Methods, Static Attributes and Resizable Arrays - 7]] — `new` returns a pointer, `==` compares addresses, garbage collector (Programming 1)
- [[2026-11-23 - Exercises for Object Methods, Static Attributes and Resizable Arrays - 7]] — objects that point to other objects (family tree) (Programming 1)
- [[2026-11-26 - Overloading, Constructors and Inheritance - 8]] — pointer type and object type (Programming 1)
- [[2026-12-03 - Abstract Classes, Type Casting and the Object Class - 9]] — identity vs equality, explicit type cast of a pointer (Programming 1)
- [[Primitive Type]], [[Object]], [[Class]], [[Array]], [[Two-dimensional Array]], [[Method]], [[Inheritance]], [[Type Casting]], [[Garbage Collector]]

## Sources

- Slides: [[Sources/programming_1/prosojnice/05_tabele_h.pdf|05 Tabele]] (Luka Fürst), primitive and reference types, copying variables pp. 45–47, 2D arrays as arrays of pointers; [[Sources/programming_1/prosojnice/06_razrediInObjekti_h.pdf|06 Razredi in objekti]], array vs object p. 3
