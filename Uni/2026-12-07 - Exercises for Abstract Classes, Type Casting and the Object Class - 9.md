---
type: "[[Lectures]]"
course: "[[Programming 1]]"
date: 2026-12-07
week: "9"
---

# 2026-12-07 - Exercises for Abstract Classes, Type Casting and the Object Class

## Main Idea

These are the lab exercises (*vaje*) for week 9, *Inheritance 1* (*Dedovanje 1*). The task models a file system as a class hierarchy built with [[Inheritance|inheritance]]:

```text
Datoteka (abstract)
├── BesedilnaDatoteka   text file
├── SlikovnaDatoteka    image file (BMP)
└── Imenik              directory: contains an array of Datoteka
```

The task practises four ideas from the lecture:
- **[[Abstract Class|Abstract class]] and [[Abstract Method|abstract methods]].** `Datoteka` cannot say how big a file is, so `velikost()` is abstract. Every subclass [[Method Overriding|overrides]] it in its own way.
- **Polymorphism.** `Imenik` holds a `Datoteka[]`. It calls `velikost()` on each element without knowing its exact type, and the object's own method runs. For a subdirectory, that call is the directory's own `velikost()`, so the size is computed recursively.
- **`instanceof` and [[Type Casting|type casting]].** Only an image has a width and height, so `steviloVecjihSlik` first checks `instanceof SlikovnaDatoteka`, then casts.
- **[[Recursion]] over a tree.** `poisci` searches the directory and all of its subdirectories and builds the relative path along the way.

The assistant's `toString` is written once in `Datoteka`. It calls the abstract `opis()`, which each subclass fills in.

The tests are test classes again. The assistant's solutions are the reference solutions below.

## Tasks

**Datoteke** (files): write the class `Datoteka` (a general file) and its subclasses:
- `BesedilnaDatoteka`: a file with ASCII text;
- `SlikovnaDatoteka`: an uncompressed 24-bit BMP raster image;
- `Imenik`: a directory, i.e. a file that contains other files.

Only the constructors and methods called by the tests are given. You will probably need others too, perhaps public ones.

Constructors:

- `public BesedilnaDatoteka(String ime, int stZnakov)`: a text file with the given name and `stZnakov` ASCII characters.
- `public SlikovnaDatoteka(String ime, int sirina, int visina)`: an image file with the given name, width and height.
- `public Imenik(String ime, Datoteka[] datoteke)`: a directory with the given name and files.

In `Datoteka`, and in the subclasses where needed, declare or (re)define:

- `public int velikost()` returns the size in bytes:
  - text file: the number of characters;
  - image: $3wh + 54$ ($w$, $h$ = width, height);
  - directory: the sum of the sizes of its files and subdirectories, plus 256.

  For example, `seminarska.tex` → 3500, `triglav.bmp` → 18 000 054, and `bojan` → $((500 + 6\,000\,054 + 30\,000) + 256) + 256 = 6\,031\,066$.
- `public String toString()` returns:
  - text file: `ime [b n]` ($n$ = number of characters);
  - image: `ime [s w x h]`;
  - directory: `ime [i n]` ($n$ = number of files and subdirectories in it).

  For example `dn.tex [b 700]`, `nacrt.bmp [s 2000 x 1000]`, `ana [i 2]`.

In `Imenik` also write:

- `public int steviloVecjihSlik(int prag)` returns the number of image files **directly** in `this` whose width and height are both at least `prag`. For example, `zasebno.steviloVecjihSlik(1000)` → 2.
- `public String poisci(String ime)` searches the subtree of `this` (the directory and all its subdirectories, sub-subdirectories, …) for a file named `ime`. It returns the relative path to it, or `null` if there is none. The subtree contains at most one file with that name.
  - The path starts with `.` (the current directory), and its parts are separated by `/`. For example, `ana.poisci("zabava.bmp")` → `./zasebno/stariCasi/zabava.bmp`.
  - *Hint:* write a recursive helper `private String poisci(String pot, String ime)`, where `pot` is the path from the directory of the first call to `this`. It first looks directly in `this`, then recursively in the subdirectories.

The directory tree used in tests 5, 6, 8 and 9 (figure 1 on the sheet):

```text
koren
|-- etc
|   |-- icon.bmp [s 16 x 16]
|   \-- settings [b 200]
\-- home
    |-- ana
    |   |-- faks
    |   |   |-- diagram.bmp [s 1200 x 900]
    |   |   |-- dn.tex [b 700]
    |   |   \-- seminarska.tex [b 3500]
    |   \-- zasebno
    |       |-- gozd.bmp [s 700 x 1200]
    |       |-- jaz.bmp [s 1500 x 1000]
    |       |-- morje.bmp [s 900 x 750]
    |       |-- roman.txt [b 10000]
    |       |-- stariCasi
    |       |   |-- pisemce.txt [b 300]
    |       |   |-- sosolci.bmp [s 2000 x 1500]
    |       |   \-- zabava.bmp [s 1300 x 1000]
    |       |-- triglav.bmp [s 3000 x 2000]
    |       \-- vsebina.txt [b 200]
    \-- bojan
        \-- sluzba
            |-- dopis.txt [b 500]
            |-- nacrt.bmp [s 2000 x 1000]
            \-- porocilo.txt [b 30000]
```

```text
$ java Test01        # toString of text files
dopis.txt [b 500]
porocilo.txt [b 30000]
seminarska.tex [b 3500]
$ java Test04        # velikost of images: diagram, triglav, icon
3240054
18000054
822
$ java Test05        # toString of directories
faks [i 3]
zasebno [i 7]
sluzba [i 3]
ana [i 2]
bojan [i 1]
home [i 2]
etc [i 2]
koren [i 2]
$ java Test06        # velikost of directories: faks, zasebno, sluzba, ana, bojan, home, …
3244510
39956336
6030810
43201102
6031066
49232424
…
$ java Test08        # zasebno.steviloVecjihSlik(5000, 3000, 2000, 1000, 500), ana.(500)
0
0
1
2
4
0
$ java Test09        # poisci (first lines, called on koren)
./etc/icon.bmp
./home/ana/zasebno/stariCasi/sosolci.bmp
./home/bojan/sluzba/porocilo.txt
./home/ana/zasebno/roman.txt
./etc
./home/bojan/sluzba
```

## Notes

There are no lab notes (`zapiski.txt` is empty) this week.

### Datoteka (abstract superclass)

- It holds what all files share: the name, which is `private` and read through `getIme()`. Its constructor `Datoteka(String ime)` is called from the subclasses with `super(ime)`. This must be the first line of each subclass constructor.
- `velikost()` and `opis()` are `abstract`: they have no body, only a declaration. Because of them the class must be `abstract`, so `new Datoteka(...)` is not allowed. Every (non-abstract) subclass must implement both methods.
- `toString()` is written **once**: `String.format("%s [%s]", ime, opis())`. At run time, `opis()` calls the method of the actual object, so for an image it gives `s 1200 x 900` and for a directory `i 3`. This avoids repeating the `ime [ … ]` format in every subclass.

### BesedilnaDatoteka and SlikovnaDatoteka

- `BesedilnaDatoteka.velikost()` returns the number of characters. `opis()` returns `b n`.
- `SlikovnaDatoteka.velikost()` returns `3 * sirina * visina + METADATA`, where `METADATA = 54` is a `private static final` constant: 3 bytes per pixel (24 bits) plus a 54-byte BMP header.
- `jeVelikaVsaj(size)` is an extra public method that `Imenik` needs. This is the "other elements you will probably need" from the sheet.

### Imenik

- **`velikost()`** starts at `METADATA = 256` and adds `file.velikost()` for every element with a for-each loop. The elements are of type `Datoteka`, but each call runs the method of the actual subclass. A subdirectory calls its own `velikost()` again, which is recursion without writing it explicitly. The base case is a directory with only ordinary files.
- **`steviloVecjihSlik`** counts only **directly contained** files, so there is no recursion. It works in three steps:
  1. `file instanceof SlikovnaDatoteka` checks the type;
  2. `(SlikovnaDatoteka) file` casts it, because through a `Datoteka` pointer `jeVelikaVsaj` cannot be called;
  3. it asks `jeVelikaVsaj(prag)`.

  `ana` contains only directories, so `ana.steviloVecjihSlik(500)` is 0 (last line of Test08).
- **`poisci(String ime)`**, the public method, only starts the recursion with `pot = "."`.
- **`poisci(String pot, String ime)`**, the private helper (the same method name with different parameters is [[Method Overloading|overloading]]), goes through the files in order. For each file it:
  1. builds `candidatePath = pot + "/" + name`;
  2. if the name matches, returns that path (a directory can be found too: `./etc`);
  3. if the file is an `Imenik`, casts it and searches it recursively with `candidatePath` as the new `pot`. If the recursion finds something (`!= null`), that result is returned immediately. Otherwise the search continues with the next file.

  If nothing is found in the whole directory, it returns `null`.
- **`izpisi()`** (extra) prints the tree in the format of figure 1. Its private recursive version receives the depth `odmik` and an array `delims` of characters that are printed in front of each line (`|` or space). It uses `" ".repeat(ODMIK)`. For the last element of a directory it writes `\--` instead of `|--`, and after that it prints a space instead of `|` in that column.

### SlikaPPM (extra, unfinished)

`SlikaPPM` is a started subclass of `SlikovnaDatoteka` for images in the PPM format (*portable pixmap*; the header comment shows the `P3` text format from Wikipedia). The methods are empty skeletons.

As it is, **it does not compile**. Its constructor has an empty body, so Java inserts the call `super()`, but `SlikovnaDatoteka` has no parameterless constructor (`constructor SlikovnaDatoteka … cannot be applied to given types`). The tests do not use it, so I compiled the tests without this file. The constructor needs, for example, `super(ime, sirina, visina);` as its first line.

## Code

### Datoteka (assistant's solution)

```java
/** 
 * Objekt tega razreda predstavlja datoteko s podanim imenom. 
 */

public abstract class Datoteka {
	
	private String ime;
	
	public Datoteka(String ime) {
		this.ime = ime;
	}
	
	public String getIme() {
		return this.ime;
	}
	
	/**
	 * Vrne velikost datoteke <this> v bajtih.
	 */
	
	public abstract int velikost();
	
	public abstract String opis();
	
	@Override
	public String toString() {
		return String.format("%s [%s]", this.ime, this.opis());
	}
}
```

### BesedilnaDatoteka (assistant's solution)

```java
/** 
 * Objekt tega razreda predstavlja besedilno ASCII datoteko s podanim imenom. 
 */

public class BesedilnaDatoteka extends Datoteka {
	
	public int stZnakov;
	
	public BesedilnaDatoteka(String ime, int stZnakov) {
		super(ime);
		this.stZnakov = stZnakov;
	}	
	
	/**
	 * Vrne velikost datoteke <this> v bajtih.
	 */
	
	@Override
	public int velikost() {
		return this.stZnakov;
	}
	
	@Override
	public String opis() {
		return String.format("b %d", this.stZnakov);
	}
	
}
```

### SlikovnaDatoteka (assistant's solution)

```java
/** 
 * Objekt tega razreda predstavlja slikovno datoteko s podanim imenom, sirino 
 * in visino.
 */

public class SlikovnaDatoteka extends Datoteka {

	// ppm image: P6 10 20 raster
	private static final int METADATA = 54;
	
	private int sirina;
	private int visina;
	
	public SlikovnaDatoteka(String ime, int sirina, int visina) {
		super(ime);
		this.sirina = sirina;
		this.visina = visina;
	}

	/**
	 * Vrne velikost datoteke: 3 * w * h + HEADER
	 */

	@Override
	public int velikost() {
		return 3 * this.sirina * this.visina + SlikovnaDatoteka.METADATA;
	}
	
	/** Opis: ime [s w x h] */

	@Override
	public String opis() {
		return String.format("s %d x %d", this.sirina, this.visina);
	}
	
	/**
	 * Velikost obeh dimenzij vsaj <size>
	 */
	
	public boolean jeVelikaVsaj(int size) {
		return this.sirina >= size && this.visina >= size;
	}
} 
```

### Imenik (assistant's solution)

```java
/**
 * Objekt tega razreda predstavlja imenik s podanim imenom in datotekami.
 */

import java.util.Arrays;


public class Imenik extends Datoteka {

	public static final int METADATA = 256;
	private Datoteka[] datoteke;

	public Imenik(String ime, Datoteka[] datoteke) {
		super(ime);
		this.datoteke = datoteke;
	}

	/**
	 * Sestejemo velikosti posameznih datotek (in podimenikov)
	 * v imeniku, nato pa se pristeje se 256.
	 */

	@Override
	public int velikost() {
		int sumSize = Imenik.METADATA;
		for (Datoteka file : this.datoteke)
			sumSize += file.velikost();
		return sumSize;
	}	
	
	/** Opis: ime [i n] */
	
	@Override
	public String opis() {
		return String.format("i %d", this.datoteke.length);
	}	
	
	/** 
	 * Vrne stevilo slikovnih datotek, neposredno vsebovanih v imeniku 
	 * this, kjer je sirina in visina enaka najmanj <prag>.
	 */

	public int steviloVecjihSlik(int prag) {
		int stSlik = 0;
		for (Datoteka file : this.datoteke) {
			if (file instanceof SlikovnaDatoteka) {
				// ((SlikovnaDatoteka) file).jeVelikaVsaj(prag)
				SlikovnaDatoteka image = (SlikovnaDatoteka) file;
				if (image.jeVelikaVsaj(prag))
					stSlik++;
			}
		}
		return stSlik;
	}

	/**
	 * Poisce datoteko z imenom <ime> in vrne relativno pot
	 * oz. null, ce datoteka ne obstaja. 
	 *
	 * Oblika poti: ./imenik/ime.jpg
	 */
	
	private String poisci(String pot, String ime) {
		for (Datoteka file : this.datoteke) {
			// 1 - poisci v trenutni mapi - this, .
			String fileName = file.getIme();
			String candidatePath = String.format("%s/%s", pot, fileName);
			if (ime.equals(fileName))
				return candidatePath;
			
			// 2 - ce je file imenik, poiscimo v podimeniku
			if (file instanceof Imenik) {
				Imenik imenik = (Imenik) file;
				String path = imenik.poisci(candidatePath, ime);
				if (path != null)
					return path;
			}
		}
		return null;
	}

	/**
	 * Pomozne metode za izpis hierarhije imenika.
	 */

	public String poisci(String ime) {
		return poisci(".", ime);
	}
	
	
	
	/** metode za izpis imenika */
	
	private static final int ODMIK = 4;
	
	private void izpisi(int odmik, char[] delims, Imenik imenik) {
		System.out.println(imenik.getIme());
		
		for (int i = 0; i < imenik.datoteke.length; i++) {
			Datoteka item = imenik.datoteke[i];
			
			// izpisi odmik(e)
			if (i == imenik.datoteke.length - 1)
				delims[odmik] = ' ';
			for (int j = 0; j < delims.length - 1; j++)
				System.out.printf("%c%s", delims[j], " ".repeat(ODMIK));
			System.out.printf("%c-- ", (i == imenik.datoteke.length - 1) ? '\\' : '|');
			
			// izpisi toString() za file ali pa rekurzivno naprej mapo
			if (item instanceof Imenik) {
				char[] delims1 = Arrays.copyOf(delims, delims.length + 1);
				delims1[delims.length] = '|';
				izpisi(odmik + 1, delims1, (Imenik) item);
			} else {
				System.out.printf("%s%n", item.toString());
			}
		}
	}
	
	public void izpisi() {
		izpisi(0, new char[] {'|'}, this);
	}
}
```

The assistant's `Datoteka`, `BesedilnaDatoteka`, `SlikovnaDatoteka` and `Imenik` pass all 10 tests (compiled without `SlikaPPM.java`, see above).

**My solution** takes a different approach. Instead of `opis()`, every subclass overrides `toString()` itself, e.g. in `SlikovnaDatoteka`:

```java
	 @Override 
	 public String toString() {
	 	return String.format("%s [s %d x %d]", vrniIme(), this.sirina, this.visina);
	 }
```

Its `Imenik` constructor stores a copy of the array (`datoteke.clone()`). A later change to the caller's array then does not change the directory.

At first it did not compile, for two reasons. I later fixed both:
- `Imenik` defined `toString()` twice (a leftover `return "";` version), which gave `method toString() is already defined`.
- `BesedilnaDatoteka.toString` used `this.velikost` without parentheses. That is a field that does not exist (`cannot find symbol`); it now uses `this.stZnakov`.

My copy of `SlikaPPM` also got `super(ime, sirina, visina);` in its constructor. Now everything compiles and passes 7/10 tests. Tests 8–10 still fail, because:
- in `steviloVecjihSlik` the cast is there, but `stevilo` is never increased, since the call to `vecjeEnakOd` is missing;
- `poisci` still returns `null`.

## Questions

- [ ] 

## Connections

- Course: [[Programming 1]]
- Lecture: [[2026-12-03 - Abstract Classes, Type Casting and the Object Class - 9]] (abstract classes and methods, `instanceof`, explicit type cast, `toString`)
- Previous lecture: [[2026-11-26 - Overloading, Constructors and Inheritance - 8]] (inheritance, `super`, overriding)
- Previous exercises: [[2026-11-30 - Exercises for Overloading, Constructors and Inheritance - 8]] (objects with state, several constructors)
- Exercises: [[Sources/programming_1/vaje/prog1/p1_vaje09/vaje09.pdf|vaje09]]
- Related: [[Inheritance]], [[Abstract Class]], [[Abstract Method]], [[Method Overriding]], [[Method Overloading]], [[Type Casting]], [[Recursion]], [[Object Class]]

## Sources

- Lab notes: [[Sources/programming_1/vaje/prog1/p1_vaje09/zapiski.txt|zapiski.txt]] (empty)
- Assistant's solutions: `programming_1/vaje/prog1/p1_vaje09/assistant/` (`Datoteka.java`, `BesedilnaDatoteka.java`, `SlikovnaDatoteka.java`, `Imenik.java`, `SlikaPPM.java`)
- My solutions: `programming_1/vaje/prog1/p1_vaje09/` (same files; `SlikaPPM.java` is the assistant's skeleton with the `super(...)` fix)
- Tests: `programming_1/vaje/prog1/p1_vaje09/datoteke/` (`Test01.java` … `Test10.java`, `test01.out` … `test10.out`)
