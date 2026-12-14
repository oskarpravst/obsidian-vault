---
created: 2026-12-10
tags:
  - note
  - journal
type: "[[Lectures]]"
course: "[[Programming 1]]"
date: 2026-12-10
week: "10"
---

# 2026-12-10 - Wrapper Types, Object Vector, Dictionary and Generics

## Main Idea

We continued from last week's [[Object Class|`Object`]] class and [[Wrapper Class|wrapper types]] (*ovojni tipi*). Because every class is a subclass of `Object`, we can write data structures that hold elements of any reference type:

1. **Wrapper types once more.** The compiler inserts the conversions between `int` and `Integer` itself ([[Autoboxing|auto(un)boxing]]). The two are still not completely equivalent: a wrapper variable can be `null`.
2. **`VektorObject`**: the resizable vector from lecture 7, but with an `Object[]` array, so it can hold strings, times and numbers at the same time. The price: whoever takes an element out must know its type and use a [[Type Casting|type cast]].
3. **`Slovar`**: a [[Dictionary|dictionary]] (*slovar*) maps keys to values. It is implemented with a [[Hash Table|hash table]] (*zgoščena tabela*): `hashCode()` decides the index, and keys with the same index are chained in a [[Linked List|linked list]] (*povezani seznam*). Here we finally see why `equals` and `hashCode` matter.
4. **[[Generics|Generics]]** (*generiki*): the `Object` approach only finds a wrong cast at runtime (`ClassCastException`). With a generic class `Ovojnik<T>` the same mistake becomes a compile error.

## Notes

### Wrapper types (repetition)

The compiler adds the calls of the conversion methods itself:

```java
Integer a = 3;   // Integer a = Integer.valueOf(3);
Integer b = 4;
Integer c = a + b;    // Integer c = Integer.valueOf(a.intValue() + b.intValue())
int d = c;            // int d = c.intValue();
```

Primitive and wrapper types are still not the same thing: a variable of a wrapper type can also have the value `null`.

```java
int[] t = new int[3];         // {0, 0, 0}
System.out.println(t[0] + 1); // 1

Integer[] u = new Integer[3];  // {null, null, null}
System.out.println(u[0] + 1);  // NullPointerException (zaradi u[0].intValue())
```

```text
7
1
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.lang.Integer.intValue()" because "<local6>[0]" is null
	at PrimerInteger.main(PrimerInteger.java:15)
```

An array of `Integer` is an array of pointers, and pointers are `null` by default. `u[0] + 1` calls `u[0].intValue()` on `null`.

### Vector with elements of any reference type (`VektorObject`)

Same as the `VektorInt` vector from [[2026-11-19 - Object Methods, Static Attributes and Resizable Arrays - 7|lecture 7]], only the element array is `Object[]`:

```java
private Object[] elementi;
```

and all methods take or return `Object`:

```java
public Object vrni(int indeks) { ... }
public void nastavi(int indeks, Object vrednost) { ... }
public void dodaj(Object vrednost) { ... }
public void vstavi(int indeks, Object vrednost) { ... }
public void odstrani(int indeks) { ... }
public String toString() { ... }
```

So we can put anything in it (except primitive types, but those get wrapped automatically):

```java
VektorObject v = new VektorObject();
v.dodaj("tralala");
v.dodaj(new Cas(10, 20));
v.dodaj(42);  // v.dodaj(Integer.valueOf(42));

System.out.println(v);
```

```text
[tralala, 10:20, 42]
```

`toString` of the vector calls `sb.append(this.elementi[i])`, which calls `toString()` of each element. That works for every element, because `toString` is defined in `Object`.

**Taking elements out.** `vrni` returns a pointer of type `Object`, even though it points to a `String`:

```java
Object element = v.vrni(0);
System.out.println(element.substring(2, 4));
```

```text
TestVektorObject.java:16: error: cannot find symbol
        System.out.println(element.substring(2, 4));
                                  ^
  symbol:   method substring(int,int)
  location: variable element of type Object
1 error
```

The compiler only sees the pointer type (`Object`), and `Object` has no `substring`. We need an explicit type cast:

```java
String niz = (String) element;
System.out.println(niz.substring(2, 4));   // al
```

`toString` works on both pointers and gives the same result, because the method that runs depends on the object, not on the pointer type (overriding):

```java
System.out.println(element.toString());  // tralala
System.out.println(niz.toString());      // tralala
```

The user of the vector must know the types of the stored objects (*uporabnik vektorja mora poznati tipe objektov*):

```java
Cas cas = (Cas) v.vrni(1);
Integer i = (Integer) v.vrni(2);

String niz1 = (String) v.vrni(1);   // to se prevede!
```

The last line compiles (`String` is a subtype of `Object`), but at runtime element 1 is a `Cas`:

```text
Exception in thread "main" java.lang.ClassCastException: class Cas cannot be cast to class java.lang.String (Cas is in unnamed module of loader 'app'; java.lang.String is in module java.base of loader 'bootstrap')
	at TestVektorObject.main(TestVektorObject.java:24)
```

→ better solution: generics (see below).

Homework (*D. N.*) from the code: extend `vrni` so that it throws an exception if the index is invalid.

### Dictionary (*slovar*)

A data structure that maps **keys** to **values** (*preslikuje ključe v vrednosti*). It is a generalisation of an array:

- array: the keys are integers (the indices)
- dictionary: the keys can be any objects

Constructor and methods:

- `public Slovar()`: creates an empty dictionary.
- `public void shrani(Object kljuc, Object vrednost)`: if the key isn't in the dictionary yet, it stores a new key-value pair, otherwise it replaces the value of that key.
- `public Object vrni(Object kljuc)`: returns the value for the key, or `null` if the key isn't in the dictionary.

Example: the key is a country, the value is the number of its neighbours:

```java
Slovar drzava2sosedje = new Slovar();
drzava2sosedje.shrani("Slovenija", 4);
drzava2sosedje.shrani("Avstrija", 8);
drzava2sosedje.shrani("Francija", 8);
drzava2sosedje.shrani("Nemčija", 9);
drzava2sosedje.shrani("Malta", 0);

System.out.println(drzava2sosedje.vrni("Francija"));
System.out.println(drzava2sosedje.vrni("Slovenija"));
System.out.println(drzava2sosedje.vrni("Madžarska"));

drzava2sosedje.shrani("Avstrija", 9);
System.out.println(drzava2sosedje.vrni("Avstrija"));
```

```text
8
4
null
9
```

`Madžarska` is not in the dictionary, so we get `null`. The second `shrani("Avstrija", 9)` only changes the value.

### Naive implementation

An array of key-value pairs that is "stretched" when needed (like the vector). New pairs go at the end, and a key is found by walking through the array. This works, but searching is slow, since we may have to look at every pair.

### Implementation with a hash table (*zgoščena tabela*)

Better: compute the index of the cell from `kljuc.hashCode()`. The hash code has to be mapped onto the interval $[0, \text{tabela.length} - 1]$, so we use the remainder, but `hashCode()` can be negative:

```java
private int indeks(Object kljuc) {
    int dolzina = this.tabela.length;
    return (kljuc.hashCode() % dolzina + dolzina) % dolzina;
}
```

In Java, `%` of a negative number is negative (`-7 % 3` is `-1`), hence `+ dolzina` and `% dolzina` once more.

Example from the slides with table length 7:

- `"Slovenija".hashCode()` → −1541319689, `% 7` → 0
- `"Avstrija".hashCode()` → −1927211996, `% 7` → −3 → 4

**Problem:** several keys can map to the same cell (*več ključev se lahko preslika v isto celico*). In the example, Češka, Francija and Slovaška all go to index 2.

**Solution:** cell `i` points to a **linked list** of all keys (and their values) for which `indeks` returns `i`. The whole structure (the array + the linked lists) is called a hash table.

```text
 0 → [Slovenija | 4] → null
 1 → null
 2 → [Slovaška | 5] → [Francija | 8] → [Češka | 4] → null
 3 → [Italija | 6] → null
 4 → [Švica | 5] → [Avstrija | 8] → null
 5 → null
 6 → null
```

The lists are made of objects of type `Vozlisce`, an inner class (*notranji razred*) in `Slovar`:

```java
private static class Vozlisce {
    Object kljuc;
    Object vrednost;
    Vozlisce naslednje;   // null, če je zadnje v verigi
    ...
}
```

- the array element with index `i` points to the first node whose key maps to `i`
- `naslednje` points to the next node with the same index, or is `null` if there is none

Attributes and constructors:

```java
private static final int PRIVZETA_VELIKOST_TABELE = 97;
private Vozlisce[] tabela;   // kazalci na prva vozlišča verig

public Slovar() {
    this(PRIVZETA_VELIKOST_TABELE);
}

public Slovar(int velikostTabele) {
    this.tabela = new Vozlisce[velikostTabele];
}
```

The constructors only create the array of the default or given size.

**Finding a key** (`poisci`): compute the index, then walk along the list at that index and compare the key with the keys in the nodes. Keys are compared with `equals`, not `==` (same problem as with strings last week).

```java
while (vozlisce != null && !vozlisce.kljuc.equals(kljuc)) {
    vozlisce = vozlisce.naslednje;
}
```

**Storing a pair** (`shrani`): check whether a node with this key already exists. If it does, just update the value. If not, create a new node and put it at the **beginning** of the list (its `naslednje` is the old first node):

```java
vozlisce = new Vozlisce(kljuc, vrednost, this.tabela[indeks]);
this.tabela[indeks] = vozlisce;
```

Inserting at the beginning is the easiest, because we don't have to walk to the end of the list.

This is why `equals` and `hashCode` have to fit together. If we used `Cas` objects as keys, two equal times must give the same `hashCode()`, otherwise they would land in different lists and `poisci` wouldn't find the key. That's why `Cas` overrides both (`hashCode` returns `60 * ura + minuta`).

Example use from the slides: a phone book (*telefonski imenik*). The key is the name and the value is the phone number. For every name read, we check whether it's already in the dictionary. If not, we read the number and store it:

```java
String stevilka = (String) ime2stevilka.vrni(ime);
if (stevilka == null) {
    ...
    ime2stevilka.shrani(ime, stevilka);
} else {
    System.out.printf("Telefonska številka: %s%n", stevilka);
}
```

The cast `(String)` is needed again, because `vrni` returns `Object`.

### Generics (*generiki*)

Starting example: a simple wrapper class for a variable of any reference type:

```java
public class Ovojnik {
    private Object a;

    public Ovojnik(Object a) {
        this.a = a;
    }

    public Object vrni() {
        return this.a;
    }
}
```

```java
Ovojnik p = new Ovojnik("tralala");
String s = (String) p.vrni();

Ovojnik q = new Ovojnik(42);
Integer n = (Integer) q.vrni();

Ovojnik r = new Ovojnik(new Cas(10, 20));
Cas c = (Cas) r.vrni();

String niz = (String) r.vrni();
```

Weaknesses of `Ovojnik` (*slabosti*):

- we have to know the type of the object stored inside
- the compiler requires an explicit type cast
- a wrong cast throws an exception, but only at runtime:

```text
Exception in thread "main" java.lang.ClassCastException: class Cas cannot be cast to class java.lang.String (Cas is in unnamed module of loader 'app'; java.lang.String is in module java.base of loader 'bootstrap')
	at TestOvojnik.main(TestOvojnik.java:14)
```

We would rather get a compile error (*raje bi imeli napako pri prevajanju*).

**Generic class** (*generični razred*): a class parametrised with one or more reference types.

```java
public class Primer<T, U, V> {
    // lahko uporabljamo tipe T, U in V
}

Primer<String, Integer, Cas> p = new Primer<String, Integer, Cas>();
```

Terminology:

- `T`, `U`, `V`: **type parameters** (*tipni parametri*)
- `Primer`: generic class (and also a generic type)
- `String`, `Integer`, `Cas`: **type arguments** (*tipni argumenti*). `T` is replaced by `String`, `U` by `Integer`, `V` by `Cas`.

The generic `Ovojnik`:

```java
public class Ovojnik<T> {
    private T a;

    public Ovojnik(T a) {
        this.a = a;
    }

    public T vrni() {
        return this.a;
    }
}
```

```java
//Ovojnik<String> p = new Ovojnik<String>("tralala");
Ovojnik<String> p = new Ovojnik<>("tralala");
String s = p.vrni();          // pretvorba tipa ni potrebna!

Ovojnik<Integer> q = new Ovojnik<Integer>(42);
Integer n = q.vrni();

Ovojnik<Cas> r = new Ovojnik<Cas>(new Cas(10, 20));
Cas c = r.vrni();

String niz = r.vrni();
```

Syntactic shortcut (*sintaktična olajšava*): instead of `new R<Tip1, Tip2>(...)` we can write `new R<>(...)`, and the compiler fills in the types from the left side.

Now the wrong line is a **compile error**, not an exception:

```text
TestOvojnik.java:15: error: incompatible types: Cas cannot be converted to String
        String niz = r.vrni();
                           ^
1 error
```

The compiler protects us from type mismatches. Also `Ovojnik<String> p = new Ovojnik<>(42);` doesn't compile.

**Generics only exist at compile time.** The runtime (JVM) doesn't see them at all: the compiler replaces `T` with `Object` and inserts the casts itself, so `Ovojnik<T>` becomes exactly the `Ovojnik` with `Object` from above, and `String s = p.vrni();` becomes `String s = (String) p.vrni();`. The difference is only that the compiler checked the types first, so the inserted cast can't fail.

Type arguments must be reference types: `Ovojnik<Integer>`, not `Ovojnik<int>`. This is another place where wrapper types are needed.

## Code

### `PrimerInteger.java`

```java
public class PrimerInteger {

    public static void main(String[] args) {
        Integer a = 3;   // Integer a = Integer.valueOf(3);
        Integer b = 4;
        Integer c = a + b;    // Integer c = Integer.valueOf(a.intValue() + b.intValue())
        int d = c;            // int d = c.intValue();
        System.out.println(d);

        int[] t = new int[3];
        System.out.println(t[0] + 1);

        Integer[] u = new Integer[3];
        System.out.println(u[0] + 1);
    }
}
```

### `VektorObject.java`

```java
public class VektorObject {

    private static final int ZACETNA_KAPACITETA = 10;

    // tabela, ki hrani elemente vektorja
    private Object[] elementi;

    // dejansko število elementov v tabeli (<= tabela.length)
    private int stElementov;

    public VektorObject() {
        this.elementi = new Object[ZACETNA_KAPACITETA];
        this.stElementov = 0;   // ni potrebno, a ne škoduje
    }

    public int steviloElementov() {
        return this.stElementov;
    }

    public Object vrni(int indeks) {
        // D. N.: dopolnite metodo tako, da bo sprožila izjemo,
        // če bo indeks neveljaven
        return this.elementi[indeks];
    }

    public void nastavi(int indeks, Object vrednost) {
        this.elementi[indeks] = vrednost;
    }

    //
    // Doda element s podano vrednostjo na konec vektorja <this>.
    //
    public void dodaj(Object vrednost) {
        this.poPotrebiPovecaj();
        this.elementi[this.stElementov] = vrednost;
        this.stElementov++;
    }

    //
    // Če je tabela polna, jo "raztegne" (ustvari novo, večjo tabelo in
    // elemente stare tabele skopira vanjo).
    //
    private void poPotrebiPovecaj() {
        if (this.stElementov == this.elementi.length) {
            Object[] stariElementi = this.elementi;
            this.elementi = new Object[2 * stariElementi.length];
            for (int i = 0; i < stariElementi.length; i++) {
                this.elementi[i] = stariElementi[i];
            }
        }
    }

    public void vstavi(int indeks, Object vrednost) {
        this.poPotrebiPovecaj();
        for (int i = this.stElementov - 1; i >= indeks; i--) {
            this.elementi[i + 1] = this.elementi[i];
        }
        this.elementi[indeks] = vrednost;
        this.stElementov++;
    }

    public void odstrani(int indeks) {
        for (int i = indeks; i < this.stElementov - 1; i++) {
            this.elementi[i] = this.elementi[i + 1];
        }
        this.stElementov--;
    }

    public String toString() {
        StringBuilder sb = new StringBuilder();
        sb.append("[");
        for (int i = 0; i < this.stElementov; i++) {
            if (i > 0) {
                sb.append(", ");
            }
            sb.append(this.elementi[i]);
        }
        sb.append("]");
        return sb.toString();
    }
}
```

### `TestVektorObject.java`

```java
public class TestVektorObject {

    public static void main(String[] args) {
        VektorObject v = new VektorObject();
        v.dodaj("tralala");
        v.dodaj(new Cas(10, 20));
        v.dodaj(42);  // v.dodaj(Integer.valueOf(42));

        System.out.println(v);

        Object element = v.vrni(0);
        String niz = (String) element;

        System.out.println(niz.substring(2, 4));
        //System.out.println(element.substring(2, 4));

        System.out.println(element.toString());
        System.out.println(niz.toString());

        Cas cas = (Cas) v.vrni(1);
        Integer i = (Integer) v.vrni(2);

        String niz1 = (String) v.vrni(1);
    }
}
```

```text
[tralala, 10:20, 42]
al
tralala
tralala
Exception in thread "main" java.lang.ClassCastException: class Cas cannot be cast to class java.lang.String (Cas is in unnamed module of loader 'app'; java.lang.String is in module java.base of loader 'bootstrap')
	at TestVektorObject.main(TestVektorObject.java:24)
```

### `Cas.java`

The same `Cas` is used in all three folders:

```java
public class Cas {

    private int ura;
    private int minuta;

    public Cas(int ura, int minuta) {
        this.ura = ura;
        this.minuta = minuta;
    }

    @Override
    public String toString() {
        return String.format("%d:%02d", 
                this.ura, this.minuta);
    }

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
        return 60 * this.ura + this.minuta;
    }
}
```

### `Slovar.java`

```java
public class Slovar {

    private static class Vozlisce {
        Object kljuc;
        Object vrednost;

        // kazalec na naslednje vozlišče v verigi (null, če gre za zadnje
        // vozlišče v verigi)
        Vozlisce naslednje;

        Vozlisce(Object kljuc, Object vrednost, Vozlisce naslednje) {
            this.kljuc = kljuc;
            this.vrednost = vrednost;
            this.naslednje = naslednje;
        }
    }

    private static final int PRIVZETA_VELIKOST_TABELE = 97;

    // tabela kazalcev na prva vozlišča verig
    private Vozlisce[] tabela;

    public Slovar() {
        this(PRIVZETA_VELIKOST_TABELE);
    }

    public Slovar(int velikostTabele) {
        this.tabela = new Vozlisce[velikostTabele];
    }

    //
    // Vrne vrednost, ki pripada podanemu ključu, oziroma 
    // <null>, če podanega ključa ni v slovarju.
    //
    public Object vrni(Object kljuc) {
        Vozlisce vozlisce = this.poisci(kljuc);
        if (vozlisce == null) {
            return null;
        }
        return vozlisce.vrednost;
    }

    //
    // Če ključ že obstaja, spremeni njegovo vrednost, sicer
    // pa v slovar shrani nov par (ključ, vrednost).
    //
    public void shrani(Object kljuc, Object vrednost) {
        Vozlisce vozlisce = this.poisci(kljuc);

        if (vozlisce != null) {
            // posodobimo vrednost, ki pripada ključu
            vozlisce.vrednost = vrednost;

        } else {
            // ugotovimo, v katero verigo sodi ključ, nato pa ustvarimo novo vozlišče
            // in ga vpnemo v verigo
            int indeks = this.indeks(kljuc);
            vozlisce = new Vozlisce(kljuc, vrednost, this.tabela[indeks]);
            this.tabela[indeks] = vozlisce;
        }
    }

    //
    // Vrne kazalec na vozlišče, ki vsebuje podani ključ,
    // oziroma null, če takega vozlišča ni.
    //
    private Vozlisce poisci(Object kljuc) {
        // pridobi indeks, kamor se uvršča podani ključ
        int indeks = this.indeks(kljuc);
        Vozlisce vozlisce = this.tabela[indeks];

        // v verigi, ki se prične z vozliščem this.tabela[indeks], poišči
        // vozlišče s podanim ključem
        while (vozlisce != null && !vozlisce.kljuc.equals(kljuc)) {
            vozlisce = vozlisce.naslednje;
        }
        return vozlisce;
    }

    // Vrne indeks, ki pripada podanemu ključu.
    private int indeks(Object kljuc) {
        int dolzina = this.tabela.length;
        return (kljuc.hashCode() % dolzina + dolzina) % dolzina;
    }




}
```

### `TestSlovar.java`

```java
public class TestSlovar {

    public static void main(String[] args) {
        Slovar drzava2sosedje = new Slovar();
        drzava2sosedje.shrani("Slovenija", 4);
        drzava2sosedje.shrani("Avstrija", 8);
        drzava2sosedje.shrani("Francija", 8);
        drzava2sosedje.shrani("Nemčija", 9);
        drzava2sosedje.shrani("Malta", 0);

        System.out.println(drzava2sosedje.vrni("Francija"));
        System.out.println(drzava2sosedje.vrni("Slovenija"));
        System.out.println(drzava2sosedje.vrni("Madžarska"));

        drzava2sosedje.shrani("Avstrija", 9);
        System.out.println(drzava2sosedje.vrni("Avstrija"));
    }
}
```

```text
8
4
null
9
```

With the default table size 97, these keys all land in different cells (Slovenija 29, Avstrija 9, Francija 24, Nemčija 62, Malta 34), so every list here has only one node.

### Wrapper class `Ovojnik` (`navadniOvojnik/`)

```java
public class Ovojnik {

    private Object a;

    public Ovojnik(Object a) {
        this.a = a;
    }

    public Object vrni() {
        return this.a;
    }
}
```

```java
public class TestOvojnik {

    public static void main(String[] args) {
        Ovojnik p = new Ovojnik("tralala");
        String s = (String) p.vrni();

        Ovojnik q = new Ovojnik(42);
        Integer n = (Integer) q.vrni();

        Ovojnik r = new Ovojnik(new Cas(10, 20));
        Cas c = (Cas) r.vrni();

        String niz = (String) r.vrni();
    }
}
```

Compiles, throws `ClassCastException` at line 14 when run.

### Generic `Ovojnik<T>` (`genericniOvojnik/`)

```java
public class Ovojnik<T> {

    private T a;

    public Ovojnik(T a) {
        this.a = a;
    }

    public T vrni() {
        return this.a;
    }
}
```

```java
public class TestOvojnik {

    public static void main(String[] args) {
        //Ovojnik<String> p = new Ovojnik<String>("tralala");
        Ovojnik<String> p = new Ovojnik<>("tralala");
        String s = p.vrni();

        Ovojnik<Integer> q = new Ovojnik<Integer>(42);
        Integer n = q.vrni();

        Ovojnik<Cas> r = new Ovojnik<Cas>(new Cas(10, 20));
        Cas c = r.vrni();

        String niz = r.vrni();
    }
}
```

Doesn't compile (`incompatible types: Cas cannot be converted to String` at line 15). Without the last line it compiles and runs.

## Questions

- [ ] What happens to the speed of the dictionary if the table is too small and the lists get long? Does the table ever get bigger, like the vector?
- [ ] How do I write the homework for `vrni` in `VektorObject`, i.e. how do I throw an exception myself?
- [ ] How do you make a generic version of `VektorObject`, when `new T[10]` is not allowed?

## Connections

- Course: [[Programming 1]]
- Previous lecture: [[2026-12-03 - Abstract Classes, Type Casting and the Object Class - 9]] (class `Object`, `equals`, `hashCode`, wrapper types, `instanceof` and casts)
- [[2026-11-19 - Object Methods, Static Attributes and Resizable Arrays - 7]]: the resizable vector (`VektorInt`), here with `Object[]`
- Related: [[Object Class]], [[Wrapper Class]], [[Autoboxing]], [[Type Casting]], [[Dictionary]], [[Hash Table]], [[Linked List]], [[Generics]], [[Inheritance]], [[Method Overriding]]

## Sources

- Slides: [[Sources/programming_1/prosojnice/07_dedovanje_h.pdf|07_dedovanje_h]] (slides 75–97: automatic conversion, `null` in wrapper types, vector with elements of any reference type, dictionary, naive implementation, hash table, `Vozlisce`, `poisci`, `vrni`, `shrani`, phone book)
- Slides: [[Sources/programming_1/prosojnice/08_generiki_h.pdf|08_generiki_h]] (slides 2–10: `Ovojnik` with `Object`, its weaknesses, generic class, terminology, generic `Ovojnik`, `<>`, generics at compile time and at runtime)
- Class code: `programming_1/class/10/profesorjevProgram/` (`PrimerInteger.java`, `VektorObject.java`, `TestVektorObject.java`, `Cas.java`, `Slovar.java`, `TestSlovar.java`, `navadniOvojnik/`, `genericniOvojnik/`)
- L. Fürst, *Java od začetka*: [[Sources/programming_1/knjiga_koncna.pdf#page=258|Java od začetka]] 7.5 *Ovojni tipi* (p. 246), 7.6 *Vektor z elementi poljubnih referenčnih tipov* (p. 251), 7.7 *Slovar* (pp. 254–264), 8.1–8.2 *Generiki* (pp. 269–273)
