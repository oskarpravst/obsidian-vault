---
created: 2026-12-03
tags:
  - note
  - journal
type: "[[Lectures]]"
course: "[[Programming 1]]"
date: 2026-12-03
week: "9"
---

# 2026-12-03 - Abstract Classes, Type Casting and the Object Class

## Main Idea

We finished the shape hierarchy (*hierarhija likov*) from last week. Because of [[Inheritance|inheritance]], a `Lik[]` array can hold pointers to rectangles, squares and circles, just as a `Student[]` array held both kinds of students. For this to compile, `Lik` must declare `ploscina` and `obseg`, even though they cannot be computed for a general shape. So they are [[Abstract Method|abstract methods]] and `Lik` is an [[Abstract Class|abstract class]] (*abstrakten razred*).

To find the rectangle with the largest width, we have to check what an element really is (`equals` on `vrsta()`, or the `instanceof` operator) and then convert the pointer with an explicit [[Type Casting|type cast]] (*izrecna pretvorba tipa*).

Finally, [[Object Class|`Object`]] is the superclass of every class in Java. Its methods `toString`, `equals` and `hashCode` can be overridden. Primitive types are not part of this hierarchy, so Java has [[Wrapper Class|wrapper types]] (*ovojni tipi*) and automatic conversion between the two ([[Autoboxing|auto(un)boxing]]).

## Notes

### Shape hierarchy

An array of type `Lik[]` contains pointers of type `Lik`, so in a way we get an array of data of different types (like the `Student[]` array, which held pointers to `Student` objects). All pointers must be of a common supertype (`Lik`).

```text
Lik
├── Pravokotnik
│   └── Kvadrat
└── Krog
```

### Abstract method and abstract class

- **Abstract method**: a method declared without a body (`;` instead of `{...}`). `ploscina` and `obseg` have to exist in `Lik`, because the compiler only sees the pointer type (`Lik`) in `lik.ploscina()`. But the area of a general shape cannot be computed, and the methods would never be called anyway, since every shape is a rectangle, a square or a circle.
- **Abstract class**: we cannot create its objects (`new Lik(...)` is a compile error). A class that contains an abstract method must itself be declared `abstract`.
- `Lik` also defines `toString`, because the output has the same form for all shapes: `vrsta [podatki]`. The parts come from the abstract methods `vrsta` and `podatki`, which every subclass implements.
- A non-abstract subclass (`Pravokotnik`, `Krog`) must implement all abstract methods. That was the compile error in the first version of `Krog`.
- In `Kvadrat` we don't need to redefine `ploscina` and `obseg`, because they are inherited from `Pravokotnik`. We only define the constructor (`super(stranica, stranica)`) and override `vrsta` and `podatki`.
- `Kvadrat` cannot access the private attribute `sirina` from `Pravokotnik` directly, so `Pravokotnik` gets a getter `vrniSirino()`.

The lecturer said that inheritance is what gives students trouble at the exam (*dedovanje na izpitu nas muči*).

### Rectangle with the largest width: first attempt

This doesn't work:

```java
private static Pravokotnik pravokotnikZNajvecjoSirino(Lik[] liki) {
        Pravokotnik najPravokotnik = null;

        for (Lik lik: liki) {
            if (lik.vrsta() == "pravokotnik") {
                double.sirina = lik.vrniSirino();
                if (sirina > najPravokotnik.vrniSirino()) {
                    najPravokotnik = lik;
                }
            }
        }
    }
```

What is wrong with it, following the slides (07, slides 52 and 56):

- Strings are compared with `==`, which compares pointers, not contents.
- `lik.vrniSirino()` does not compile. The compiler only sees the pointer type `Lik`, and `Lik` has no `vrniSirino`.
- `najPravokotnik = lik` does not compile. A pointer of type `Lik` cannot be assigned to a variable of type `Pravokotnik`; only the other way round works.
- `double.sirina` should be a variable declaration (`double sirina`).
- In the first iteration, `najPravokotnik` is still `null`, so `najPravokotnik.vrniSirino()` would throw a `NullPointerException`.
- The method returns nothing (`missing return statement`).

The fixed version is in [[#Code]].

### Identity vs. equality of strings

```java
String a = ...;
String b = ...;

...

if (a == b) {
	...
}
```

Identity and equality are not the same thing!!! `==` checks whether two pointers point to the same object, while `equals` compares the contents. Strings are compared with the method `equals`:

```java
lik.vrsta().equals("pravokotnik")
```

### `instanceof`

```java
kazalec instanceof Razred
```

What matters is not the pointer type, but where the pointer points. `a instanceof R` is `true` exactly when `a` points to an object of class `R` or one of its subclasses.

So `lik instanceof Pravokotnik` also includes squares, while `lik.vrsta().equals("pravokotnik")` does not, because `Kvadrat` overrides `vrsta()` and returns `"kvadrat"`.

### Explicit type cast

We need it when we have a pointer of a supertype (`Lik`) that we know points to an object of a subtype (`Pravokotnik`).

Rule: the compiler allows a cast if the target type is the same as the source type, or its supertype or subtype. Otherwise it is a compile error:

```java
public class TestLik {
    public static void main(String[] args) {
        Lik l = new Pravokotnik(1.0, 2.0);
        Pravokotnik p = (Pravokotnik) l;
        String s = (String) l;
    }
}
```

```text
TestLik.java:5: error: incompatible types: Lik cannot be converted to String
        String s = (String) l;
                            ^
1 error
```

This is useless, but it compiles (an upcast to a supertype):

```java
Pravokotnik q = new Pravokotnik(3.0, 4.0);
Lik t = (Lik) q;
```

At the exam:

```java
Kvadrat k = (Kvadrat) l;
```

`Kvadrat` is a subtype of `Lik`, so this compiles. At runtime, though, `l` points to a `Pravokotnik` and not to a `Kvadrat`, so a `ClassCastException` is thrown:

```text
Exception in thread "main" java.lang.ClassCastException: class Pravokotnik cannot be cast to class Kvadrat (Pravokotnik and Kvadrat are in unnamed module of loader 'app')
	at TestLik.main(TestLik.java:10)
```

### Class `Object`

`Object` is the superclass of all classes in Java. Arrays are objects too:

```java
int[] t = ...;
Object o = t;
```

`Object` has many methods. We are interested in:

- `public String toString()`
- `public boolean equals(Object obj)`
- `public int hashCode()`

A method that takes a parameter of type `Object` accepts anything except primitive types. We did this in `Cas`, with `equals(Object obj)`.

### Method `toString`

It returns a string that contains 3 things: the type of the object, `@`, and a number that is computed from the memory address.

```text
jshell> int[] t = {1, 2, 3};
t ==> int[3] { 1, 2, 3 }

jshell> System.out.println(t.toString());
[I@17f052a3
```

### Method `equals`

In `Object`, `equals` compares two objects by checking whether the two pointers have the same value, i.e. point to the same object. So for a class that does not override it, both give the same result:

```java
a == b
a.equals(b)
```

But we can override `equals`:

```java
@Override
public boolean equals(Object obj) {
	if (this == obj) {
		return true;
	}
	if (!(obj instanceof Cas)) {
		return false;
	}
	Cas drugi = (Cas) obj; // zdej lahko dostopam do atributov tipa cas
	return this.ura == drugi.ura &&
			this.minuta == drugi.minuta;
}
```

After the cast, the method compares the objects by their attributes (completed after the slides, 07, slide 66).

For arrays this does not apply: arrays don't override `equals`, so two arrays with the same contents are not equal:

```text
jshell> int[] a = {1, 2, 3};
a ==> int[3] { 1, 2, 3 }

jshell> int[] b = {1, 2, 3};
b ==> int[3] { 1, 2, 3 }

jshell> a == b;
$3 ==> false

jshell> a.equals(b);
$4 ==> false
```

### Method `hashCode`

```java
Object a = new Object();
a.toString()

a.hashCode()
```

The hash code is computed from the memory address, so it is tied to it. A version for `Cas`:

```java
public int hashCode() {
	return 60 * this.ura + this.minuta;
}
```

More general: compute the hash code from the attributes and weights (prime numbers). [[Prime Number|Primes]] make it less likely that two different objects give the same result.

The formula from the slides (07, slides 68–69) is h = p₁·h(a₁) + p₂·h(a₂) + … + pₙ·h(aₙ), where p₁, …, pₙ are primes and h(aᵢ) is the hash code of attribute aᵢ (for an `int`: `Integer.hashCode(aᵢ)`, for a `double`: `Double.hashCode(aᵢ)`, …). For `Cas`:

```java
@Override
public int hashCode() {
    return 17 * Integer.hashCode(this.ura) +
            31 * Integer.hashCode(this.minuta);
}
```

### Array of type `Object[]`

```java
public class TestObject {
    public static void main(String[] args) {
        Object[] objekti = {
            new Cas(10, 20),
            "Dober dan!",
            new int[]{1, 2, 3},
            new Pravokotnik(3.0, 4.0)
        };

        for (Object obj: objekti) {
            System.out.println(obj);
        }
    }
}
```

Output (run with the simplified `Cas` from the slides, which has `toString`; the number after `[I@` differs between runs):

```text
10:20
Dober dan!
[I@5c647e05
pravokotnik [sirina = 3.0, visina = 4.0]
```

`println(obj)` calls `obj.toString()`. `Cas` and `Pravokotnik` override `toString`, but the array doesn't.

### Primitive and wrapper types

Where are the primitive types? They are not part of this story (the class hierarchy).

Instead, there are wrapper types (*ovojni tipi*), which are normal classes (`Integer`, `Double`, `Boolean`, `Character`, …):

```java
int a = 42;
Integer b = Integer.valueOf(42);
```

Automatic conversion (auto(un)boxing, *samodejno pretvarjanje*): here the compiler helps us.

```java
int a = 20;
Integer c = a; // tukaj da prevajalnik avtomatsko Integer.valueOf(...);
```

```java
int d = c; // tukaj da .intValue();
```

## Code

### Shapes (`class/9/liki/`)

`Lik.java`:

```java
public abstract class Lik {
    
    public abstract double ploscina();

    public abstract double obseg();

    public String toString() {
        return String.format("%s [%s]", this.vrsta(), this.podatki());
    }

    public abstract String vrsta();

    public abstract String podatki();

    

}
```

`Pravokotnik.java`:

```java
public class Pravokotnik extends Lik{
    
    private double sirina;
    private double visina;

    public Pravokotnik(double sirina, double visina) {
        this.sirina = sirina;
        this.visina = visina;
    }

    public double vrniSirino() {
        return this.sirina;
    }

    public double ploscina() {
        return this.sirina * this.visina;
    }

    public double obseg() {
        return 2 * this.sirina + 2 * this.visina;
    }

    @Override
    public String vrsta() {
        return "pravokotnik";
    }

    @Override
    public String podatki() {
        return String.format("sirina = %.1f, visina = %.1f", this.sirina, this.visina);
    }
}
```

`Kvadrat.java`:

```java
public class Kvadrat extends Pravokotnik {
    public Kvadrat(double stranica) {
        super(stranica, stranica);
    }

    @Override
    public String vrsta() {
        return "kvadrat";
    }

    @Override
    public String podatki() {
        return String.format("stranica = %.1f", this.vrniSirino());
    }
}
```

`Krog.java`:

```java
public class Krog extends Lik {
    
    private double polmer;

    public Krog(double polmer) {
        this.polmer = polmer;
    }

    @Override
    public double ploscina() {
        return Math.PI * this.polmer * this.polmer;
    }

    @Override
    public double obseg() {
        return Math.PI * this.polmer * 2;
    }

    @Override
    public String vrsta() {
        return "krog";
    }

    @Override
    public String podatki() {
        return String.format("polmer = %.1f", this.polmer);
    }


}
```

`Glavni.java`:

```java
public class Glavni {
    public static void main(String[] args) {
        Lik[] liki = {
            new Pravokotnik(4.0, 6.0),
            new Krog(7.0),
            new Kvadrat(6.0),
            new Pravokotnik(9.0, 5.0),
            new Kvadrat(10.0),
            new Krog(3.0),
        };

        izpisPodatkov(liki);

        System.out.println();

        System.out.println("Najvecja ploscina: ");
        Lik najLik = likZNajvecjoPloscino(liki);
        System.out.println(najLik.toString());
    }

    private static void izpisPodatkov(Lik[] liki) {
            for (Lik lik: liki) {
                System.out.printf("%s | p = %.1f, o = %.1f%n", lik.toString(),
                lik.ploscina(), lik.obseg());
            }
        }

    private static Lik likZNajvecjoPloscino(Lik[] liki) {
        Lik najLik = null;
        double najPloscina = 0.0;
        for (Lik lik: liki) {
            double ploscina = lik.ploscina();
            if (ploscina > najPloscina) {
                najPloscina = ploscina;
                najLik = lik;
            }
        }
        return najLik;
    }

    private static Pravokotnik pravokotnikZNajvecjoSirino(Lik[] liki) {
        Pravokotnik najPravokotnik = null;

        for (Lik lik: liki) {
            if (lik instanceof Pravokotnik) {
                Pravokotnik pravokotnik = (Pravokotnik) lik; // Typecast
                double sirina = pravokotnik.vrniSirino();
                if (najPravokotnik == null || sirina > najPravokotnik.vrniSirino()) {
                    // najPravokotnik = lik;
                    najPravokotnik = pravokotnik;
                }
            }
        }
        return najPravokotnik;
    }
}
```

```text
pravokotnik [sirina = 4.0, visina = 6.0] | p = 24.0, o = 20.0
krog [polmer = 7.0] | p = 153.9, o = 44.0
kvadrat [stranica = 6.0] | p = 36.0, o = 24.0
pravokotnik [sirina = 9.0, visina = 5.0] | p = 45.0, o = 28.0
kvadrat [stranica = 10.0] | p = 100.0, o = 40.0
krog [polmer = 3.0] | p = 28.3, o = 18.8

Najvecja ploscina: 
krog [polmer = 7.0]
```

`pravokotnikZNajvecjoSirino` is not called in `main` yet. With `instanceof` it would return the square with side 10, because squares count as rectangles.

## Questions

- [ ] 

## Connections

- Course: [[Programming 1]]
- Exercises: [[2026-12-07 - Exercises for Abstract Classes, Type Casting and the Object Class - 9]]
- Previous lecture: [[2026-11-26 - Overloading, Constructors and Inheritance - 8]] (inheritance, overriding, pointer type vs. object type, start of the shape hierarchy)
- Related: [[Inheritance]], [[Method Overriding]], [[Pointer]], [[Reference Type]], [[String]]

## Sources

- Slides: [[Sources/programming_1/prosojnice/07_dedovanje_h.pdf|07_dedovanje_h]] (slides 26–76: shape hierarchy, abstract methods and classes, `instanceof`, explicit type cast, class `Object`, `toString`, `equals`, `hashCode`, `Object[]`, wrapper types and auto(un)boxing)
- Class code: `programming_1/class/9/liki/` (`Lik.java`, `Pravokotnik.java`, `Kvadrat.java`, `Krog.java`, `Glavni.java`, `TestLik.java`, `objektTest/TestObject.java`)
