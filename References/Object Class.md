---
type: "[[Concepts]]"
status: developed
aliases:
  - Razred Object
  - Object
  - java.lang.Object
---

# Object Class

## Definition

`Object` is the **superclass of all classes** in Java, also of our own classes and of arrays. Every class automatically has its methods and can override them. The most important ones:

```java
public String toString()
public boolean equals(Object obj)
public int hashCode()
```

## Explanation

- Because of [[Inheritance|inheritance]], a pointer of type `Object` can point to any object (anything except primitive types). Primitive values need [[Wrapper Class|wrapper types]] (`Integer`, `Double`, …).
- **`toString`** in `Object` returns the type, `@` and a hexadecimal number computed from the memory address (`[I@17f052a3` for an `int[]`). `println(obj)` calls `obj.toString()`. We usually override it to return the key data of the object.
- **`equals`** in `Object` compares pointers, the same as `==`. We override it to compare by content: check `this == obj`, then `instanceof`, then [[Type Casting|cast]] and compare the attributes. Arrays do not override it, so two arrays with the same contents are not `equals`.
- **`hashCode`** in `Object` is computed from the address. It should agree with `equals`: `a.equals(b)` $\Rightarrow$ `a.hashCode() == b.hashCode()` (and preferably the converse as often as possible). A good formula weights the attributes' hash codes with [[Prime Number|primes]].
- A general container with `Object[]` elements can hold anything, but taking an element out needs a cast and the error appears only at runtime; [[Generics|generics]] fix this.
- The [[Dictionary|dictionary]] (hash table) uses `hashCode` for the index and `equals` to find the key.

## Examples

**`equals` and `hashCode` of `Cas`** (Programming 1, lecture 9):

```java
@Override
public boolean equals(Object obj) {
	if (this == obj) {
		return true;
	}
	if (!(obj instanceof Cas)) {
		return false;
	}
	Cas drugi = (Cas) obj;
	return this.ura == drugi.ura &&
			this.minuta == drugi.minuta;
}

@Override
public int hashCode() {
    return 17 * Integer.hashCode(this.ura) +
            31 * Integer.hashCode(this.minuta);
}
```

**`Object[]` array** (lecture 9): `{new Cas(10, 20), "Dober dan!", new int[]{1, 2, 3}, new Pravokotnik(3.0, 4.0)}` prints `10:20`, `Dober dan!`, `[I@…` and `pravokotnik [sirina = 3.0, visina = 4.0]`: only the array does not override `toString`.

## Connections

- [[2026-12-03 - Abstract Classes, Type Casting and the Object Class - 9]] — `Object`, `toString`, `equals`, `hashCode`, `Object[]` (Programming 1)
- [[2026-12-07 - Exercises for Abstract Classes, Type Casting and the Object Class - 9]] — lab exercises on the class hierarchy (Programming 1)
- [[2026-12-10 - Wrapper Types, Object Vector, Dictionary and Generics - 10]] — `VektorObject`, the dictionary with `hashCode` and `equals`, generics (Programming 1)
- [[Inheritance]], [[Method Overriding]], [[Type Casting]], [[Wrapper Class]], [[Generics]], [[Hash Table]], [[Reference Type]], [[String]]

## Sources

- Slides: [[Sources/programming_1/prosojnice/07_dedovanje_h.pdf|07 Dedovanje]] (Luka Fürst), class `Object` p. 60, `toString` p. 61, `equals` p. 66, `hashCode` pp. 67–69
