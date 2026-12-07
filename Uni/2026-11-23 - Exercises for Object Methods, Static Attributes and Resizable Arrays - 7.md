---
type: "[[Lectures]]"
course: "[[Programming 1]]"
date: 2026-11-23
week: "7"
---

# 2026-11-23 - Exercises for Object Methods, Static Attributes and Resizable Arrays

## Main Idea

These are the lab exercises (*vaje*) for week 7, *Classes and Objects 1* (*Razredi in objekti 1*).

The main task is the [[Class|class]] `Oseba` (person). Each [[Object|object]] stores a person's name, surname, sex and year of birth, plus [[Pointer|pointers]] to two other `Oseba` objects, the father and the mother. Together these objects form a family tree.

The methods practise three things:
- **Object methods** that work on `this`: `vrniIme`, `toString`, `starost`.
- **Comparing two objects**: `jeStarejsaOd`, and the [[Static Method|static]] `starejsa`.
- **Following pointers through the tree**: father, siblings, aunt, paternal ancestors. These require care with `null` (an unknown parent) and with `==` (is this the same object).

As with Volitve last week, the tests are test classes.

The assistant also showed:
- a [[Constructor|constructor]] that calls another constructor with `this(...)`;
- a *factory method* `createOseba` that creates an object only when the data are valid;
- a recursive `jePrednikOd`;
- an unfinished skeleton for real estate ads (`Nepremicnina`, `Lokacija`, `Agencija`, `Nepremicninar`).

The assistant's solutions are the reference solutions below.

## Tasks

**Oseba**: write a class whose objects represent persons. For every person we store the name, surname, sex, year of birth, father and mother; the parents are also persons. The class has:

- `public Oseba(String ime, String priimek, char spol, int letoRojstva, Oseba oce, Oseba mati)` creates a person with the given name, surname and sex (`M`: male, `Z`: female), year of birth, father and mother. `oce` and `mati` may be `null`, which means that we have no data about the father or the mother.
- `public String vrniIme()` returns the name of the person `this`. (test 1)
- `public String toString()` returns `ime priimek (spol), letoRojstva`, e.g. `Jože Gorišek (M), 1953`. (test 2)
- `public int starost(int leto)` returns the age of `this` in the given year. (test 3)
- `public boolean jeStarejsaOd(Oseba os)` returns `true` exactly when `this` is older than `os`. (test 4)
- `public static Oseba starejsa(Oseba a, Oseba b)` returns the older of the two persons, or `null` if they are the same age. (test 5)
- `public String imeOceta()` returns the father's name, or `null` if the father is unknown. (test 6)
- `public boolean jeBratAliSestraOd(Oseba os)` returns `true` exactly when `this` is a brother or sister of `os`. (test 7)
- `public boolean jeSestraOd(Oseba os)` returns `true` exactly when `this` is a sister of `os`. (test 8)
- `public boolean jeTetaOd(Oseba os)` returns `true` exactly when `this` is an aunt of `os`. (test 9)
- `public boolean jeOcetovskiPrednikOd(Oseba os)` returns `true` exactly when `this` is a paternal ancestor (*očetovski prednik*) of `os`. Person A is a paternal ancestor of B if a non-trivial unbroken chain of fathers leads from B to A. "Non-trivial" only means that a person is not their own paternal ancestor. (test 10)

**Testing:** as with Volitve, with test classes and their outputs. Tests 6–10 build this family tree (number/name; the sheet draws the father and mother links as a picture):

```text
41/Rok  42/Eva  43/Gal  44/Maj  45/Nika
31/Dejan  32/Mojca  33/Miha  34/Neža  35/Aleš  36/Jana
21/Marjan  22/Dana  23/Milan  24/Metka  25/Zvone  26/Tanja  27/Branka
11/Jožef  12/Marija  13/France  14/Ivana  15/Anton
```

In `Test07`, for example, `os32 = new Oseba("Mojca", "Pogachnik", 'Z', 1977, os23, os24)`. Mojca and Miha (33) share both parents.

```text
$ java Test01        # os1.vrniIme(), os2.vrniIme()
Janez
Ana
$ java Test02        # toString
Janez Novak (M), 1953
Ana Novak (Z), 1955
$ java Test03        # os1.starost(2019), os2.starost(2000)
66
45
$ java Test04        # os1 older than os2, os2 than os1, os1 than os1
true
false
false
$ java Test05        # starejsa(a, b): "prva" = a, "druga" = b, "nobena" = null
prva
druga
nobena
nobena
druga
$ java Test10        # 11→41, 23→42, 13→45, 14→45, 15→14, 15→15
true
false
true
false
false
false
```

## Notes

### From my lab notes (`zapiski.txt`)

- A library (*knjižnica*) is a class with only static methods?
- Static attributes (*statični atributi*), non-static attributes (*nestatični atributi*), class (*razred*), object (*objekt*), class variable (*spremenljivka razreda*).
- **Non-static** variables are tied to an object. They do not exist until at least one object exists.
- **Static** variables live in the class. They come into existence as soon as the class is compiled.
- `main` is static, so it is available immediately.
- Static methods have no `this`; they get their data through parameters.
- `new` calls the constructor: the method with the same name as the class, which returns the address (of the new object).
- `@Override` means the method is overridden, because it also exists in the class `Object`, the ancestor of all classes. It is not required. We write it so that the code shows what we overrode from the superclass (*nadrazred*).
- Factory methods (*factory metode*) are methods that create things only if the data are valid.

### Oseba

- **Attributes are `private`.** A test can reach them only through methods. Inside the class, however, the code can read another object's private attribute directly, e.g. `os.letoRojstva` or `this.oce.ime`.
- **Two constructors.** The shorter one, without parents, calls the longer one with `this(ime, priimek, spol, lr, null, null)`, so the assignments are written only once (see [[2026-11-26 - Overloading, Constructors and Inheritance - 8#Several constructors|several constructors]]).
- **Factory method `createOseba`.** It is static, checks the data (the name has at least 2 characters, the sex is `M` or `Z`), and returns `null` instead of an invalid object. The comment `// private` above the constructors hints at the usual pattern: make the constructors private, so that the only way to create an object is the checked factory method. `nastaviIme` does the same check before changing the name.
- **`toString`** uses `String.format("%s %s (%c), %d", …)`; `%c` is for the `char` sex. `@Override` marks that it overrides `Object.toString`.
- **`jeStarejsaOd`** returns the comparison directly (`return this.letoRojstva < os.letoRojstva;`) instead of `if (…) return true; return false;`. With a strict `<`, a person is not older than themselves (third line of Test04).
- **`starejsa`** is static: there is no `this`, and both persons come in as parameters. It reuses `jeStarejsaOd` in both directions; if neither is older, it returns `null`.
- **`imeOceta`** must check `this.oce == null` first. Otherwise `this.oce.ime` throws a `NullPointerException`.
- **`jeBratAliSestraOd`** requires all of the following:
  - it is not the same object (`this != os`);
  - both parents are known (`!= null`);
  - both parents are **the same objects** (`==` compares pointers, which is exactly "the same person").

  Without the `null` check, two persons with unknown parents would count as siblings (`null == null`). Test07's `os32.jeBratAliSestraOd(os32)` is `false` because of `this != os`.
- **`jeSestraOd`** = `jeBratAliSestraOd` and `spol == 'Z'`.
- **`jeTetaOd`**: `this` is an aunt of `os` if `this` is a sister of `os`'s father or of `os`'s mother. Each side first checks that the parent is not `null`.
- **`jeOcetovskiPrednikOd`** walks up the chain of fathers with a `while` loop. It starts at `os.oce`, not at `os`, which is what makes the chain non-trivial. It stops when it reaches the end (`null`) or finds `this`.
- **`jePrednikOd`** (extra) is the general version of the previous method, using [[Recursion|recursion]]. `null` means not an ancestor, and `this` itself counts. Otherwise it searches the father's and the mother's side: `jePrednikOd(os.oce) || jePrednikOd(os.mati)`. `staVSorodu` and `druzinskaImena` are left empty.

### Nepremičnine (extra, skeleton)

This is a start of a larger example with real estate ads.

The objects contain other objects:
- `Nepremicnina` (property) holds a `Lokacija` (address, town, postcode), an `Agencija` (name, phone, e-mail), its size, price, type, and an array of highlighted features (*izpostavljene lastnosti*).
- Its `toString` builds a multi-line description with a [[StringBuilder]] and formats the price with `DecimalFormat("#,###.00")`.

`Nepremicninar` is a library of static methods. They filter ads by type, town and maximum price, compute the total value in a town and the average price per m², find ads in the same postal district, and list the agencies.

All of these methods are still empty: they return `null`, `-1` or `""`. My files are identical to the assistant's.

## Code

### Oseba (assistant's solution)

```java
/**
 * Razred [Oseba]
 */

public class Oseba {
	
	private String ime;
	private String priimek;
	private char spol;
	private int letoRojstva;
	
	private Oseba oce;
	private Oseba mati;
	
	/**
	 * Ustvari osebo s podanim imenom, priimekom, spolom, letom rojstva,
	 * ocetom in materjo.
	 */
	
	// private
	public Oseba(String ime, String priimek, char spol, int lr, Oseba oce, Oseba mati) { 
		this.ime = ime;
		this.priimek = priimek;
		this.spol = spol;
		this.letoRojstva = lr;
		this.oce = oce;
		this.mati = mati;
	}
	
	// private
	public Oseba(String ime, String priimek, char spol, int lr) {
		this(ime, priimek, spol, lr, null, null);
	}

	public static Oseba createOseba(String ime, String priimek, char spol, int lr, Oseba oce, Oseba mati) {
		if (ime == null || ime.length() < 2 || "MZ".indexOf(spol) == -1)
			return null;
		return new Oseba(ime, priimek, spol, lr, oce, mati);
	}

	/**
	 * Vrne ime osebe 'this'. getIme() [1]
	 */

	public String vrniIme() {
		return this.ime;
	}
	
	public void nastaviIme(String novoIme) {
		if (novoIme == null || novoIme.length() < 2)
			return;
		this.ime = novoIme;
	}
	
	/**
	 * Vrne predstavitev osebe 'this' v obliki niza. [2]
	 */
	
	@Override
	public String toString() {
		return String.format("%s %s (%c), %d", 
				this.ime, this.priimek, this.spol, this.letoRojstva);
	}

	/**
	 * Vrne starost osebe v podanem letu. [3]
	 */
	 
	 public int starost(int leto) {
		 return leto - this.letoRojstva;
	 }
	 
	/**
	 * Vrne <true> v primeru, ce je dana oseba 'this' starejsa od
	 * osebe 'os'. [4-5]
	 */
	
	public boolean jeStarejsaOd(Oseba os) {
		return this.letoRojstva < os.letoRojstva;
	}
	
	public static Oseba starejsa(Oseba a, Oseba b) {
		if (a.jeStarejsaOd(b))
			return a;
		if (b.jeStarejsaOd(a))
			return b;
		return null;
	}
	
	/**
	 * Vrne ime oceta osebe 'this' oz. 'null', ce oce ni znan. [6]
	 */
	 
	public String imeOceta() {
		if (this.oce == null)
			return null;
		return this.oce.ime;
	}
	
	/**
	 * Vrne <true> v primeru, ce je oseba 'this' brat ali sestra
	 * osebe 'os'. [7]
	 */
	
	public boolean jeBratAliSestraOd(Oseba os) {
		return this != os &&
				this.oce != null && this.mati != null && 
				this.oce == os.oce && this.mati == os.mati;
	}
	
	/**
	 * Vrne <true> v primeru, ce je oseba 'this' sestra osebe 'os'. [8]
	 */
	
	public boolean jeSestraOd(Oseba os) {
		return this.jeBratAliSestraOd(os) && this.spol == 'Z';
	}
	
	/**
	 * Vrne <true> v primeru, ce je oseba 'this' teta osebe 'os'. [9]
	 */
	
	public boolean jeTetaOd(Oseba os) {
		return os.oce != null && this.jeSestraOd(os.oce) || 
				os.mati != null && this.jeSestraOd(os.mati);
	}
	
	/**
	 * Vrne <true> v primeru, ce je oseba 'this' ocetovsi prednik
	 * osebe 'os'. [10]
	 */

	public boolean jeOcetovskiPrednikOd(Oseba os) {
		Oseba p = os.oce;
		while (p != null && p != this)
			p = p.oce;
		return p == this;
	}
	
	/**
	 * Vrne <true> v primeru, ce je oseba 'this' prednik osebe 'os'.
	 */
	 
	// dodatne metode...
	
	public boolean jePrednikOd(Oseba os) {
		if (os == null)
			return false;
		if (os == this)
			return true;
		return jePrednikOd(os.oce) || jePrednikOd(os.mati);
	}
	
	public boolean staVSorodu(Oseba os) {
		return false;
	}
	
	public String druzinskaImena() {
		return null;
	}
}
```

The assistant's solution passes all 10 tests.

My solution (`Oseba.java`) has the first six methods. `jeStarejsaOd` uses an `if` where the assistant returns the comparison directly; the rest is the same as the assistant's.

```java
	public boolean jeStarejsaOd(Oseba os) {
		if (this.lr < os.lr) {
			return true;
		}
		return false;
	}
```

`imeOceta` first contained only `return ;` (`incompatible types: missing return value`), so the class did not compile. I later fixed it in the same way as the assistant: `null` if the father is unknown, otherwise `this.oce.ime`. Now it passes tests 1–6. Tests 7–10 fail, because the remaining methods still return `false`.

### Extra: Nepremicnina (assistant's skeleton, excerpt)

```java
	public Nepremicnina(Lokacija lokacija, int velikost, int cena, String vrsta, Agencija agencija, String[] lastnosti) {
		this.lokacija = lokacija;
		this.velikost = velikost;
		this.cena = cena;
		this.vrsta = vrsta;
		this.agencija = agencija;
		this.lastnosti = lastnosti;
	}

    public double cenaNaKvadratniMeter() {
        return this.cena / this.velikost;
    }
```

`velikost` is a `double` attribute, so `cena / velikost` is a real division even though `cena` is an `int`. The full files are in `p1_vaje07/assistant/`.

## Questions

- [ ] 

## Connections

- Course: [[Programming 1]]
- Lecture: [[2026-11-19 - Object Methods, Static Attributes and Resizable Arrays - 7]] (object methods, `toString`, static vs. non-static, comparing objects)
- Previous exercises: [[2026-11-16 - Exercises for Reference Types, 2D Arrays and Classes - 6]] (test classes, library of static methods)
- Exercises: [[Sources/programming_1/vaje/prog1/p1_vaje07/vaje07.pdf|vaje07]]
- Related: [[Class]], [[Object]], [[Constructor]], [[Static Method]], [[Pointer]], [[Reference Type]], [[Recursion]], [[Method Overriding]]

## Sources

- Lab notes: [[Sources/programming_1/vaje/prog1/p1_vaje07/zapiski.txt|zapiski.txt]]
- Assistant's solutions: `programming_1/vaje/prog1/p1_vaje07/assistant/` (`Oseba.java`, `Nepremicnina.java`, `Lokacija.java`, `Agencija.java`, `Nepremicninar.java`)
- My solutions: `programming_1/vaje/prog1/p1_vaje07/` (same files)
- Tests: `programming_1/vaje/prog1/p1_vaje07/oseba/` (`Test01.java` … `Test10.java`, `test01.out` … `test10.out`)
