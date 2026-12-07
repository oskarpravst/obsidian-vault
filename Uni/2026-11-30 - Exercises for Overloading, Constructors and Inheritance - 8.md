---
type: "[[Lectures]]"
course: "[[Programming 1]]"
date: 2026-11-30
week: "8"
---

# 2026-11-30 - Exercises for Overloading, Constructors and Inheritance

## Main Idea

These are the lab exercises (*vaje*) for week 8, *Classes and Objects 2* (*Razredi in objekti 2*). Both tasks are about **an object that remembers its state** between method calls.

- **Fibonacci** is a generator of a generalized [[Fibonacci Sequence|Fibonacci sequence]]. The object keeps the last two terms in its attributes, and every call to `naslednji()` moves them one step forward.
- **Knjiznica** (library) keeps several arrays as attributes: free copies per title, all loans per title, and a 2D table that records who has which title. The methods change and read these arrays.

The assistant's Fibonacci also shows [[Method Overloading|overloading]] of the [[Constructor|constructor]]: `Fibonacci()` calls `this(0, 1)`.

As in the last two weeks, the tests are test classes. The assistant's solutions are the reference solutions below.

## Tasks

**Generalized Fibonacci sequence** (*posplošeno Fibonaccijevo zaporedje*): it starts with the integers $a$ and $b$, and every next term is the sum of the previous two.
- With $a = 0$, $b = 1$ we get the ordinary Fibonacci sequence: 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, …
- With $a = 5$, $b = 2$ we get 5, 2, 7, 9, 16, 25, 41, 66, 107, …

Write a class `Fibonacci` that can be used like this:

```java
Fibonacci fib = new Fibonacci(5, 2);   // the first two terms are 5 and 2
System.out.println(fib.naslednji());   // 7 (third term)
System.out.println(fib.naslednji());   // 9 (fourth term)
System.out.println(fib.naslednji());   // 16 (fifth term)
```

You may assume that every result of `naslednji`, and both constructor parameters, are integers in $[-10^9, 10^9]$.

```text
$ java Test01        # new Fibonacci(5, 2), 10 × naslednji()
7
9
16
25
41
66
107
173
280
453
$ java Test02        # new Fibonacci(0, 1), 20 calls
1
2
3
5
8
…
6765
10946
$ java Test05        # new Fibonacci(0, -3), 25 calls
-3
-6
-9
-15
…
-364179
```

**Knjižnica** (library): the library has a number of members, a number of book titles, and a number of copies of each title. Members and titles are indexed from 0. Write a class `Knjiznica` with:

- `public Knjiznica(int stClanov, int stNaslovov, int stIzvodovNaNaslov)` initializes a library with `stClanov` members, `stNaslovov` titles and `stIzvodovNaNaslov` copies of each title.
- `public boolean posodi(int clan, int naslov)` lends a copy of `naslov` to `clan` if at least one copy is available **and** the member has no copy of this title on loan. Otherwise nothing happens. It returns `true` on a successful loan and `false` otherwise.
- `public void clanVrne(int clan)` makes the member return all the copies they have on loan.
- `public int posojeni(int naslov)` returns the current number of lent copies of the title.
- `public int priClanu(int clan)` returns the total number of copies the member currently has on loan.
- `public int najNaslov()` returns the index of the title that was lent most often (over all time). If there are several, it returns the one with the smallest index.

Test 10 from the sheet (5 members, 3 titles, 2 copies of each):

```java
Knjiznica knjiznica = new Knjiznica(5, 3, 2);
knjiznica.posodi(0, 1); // true
knjiznica.posodi(1, 2); // true
knjiznica.posodi(2, 0); // true
knjiznica.posodi(2, 1); // true
knjiznica.posodi(2, 2); // true
knjiznica.posodi(4, 0); // true
knjiznica.priClanu(0);  // 1
knjiznica.priClanu(1);  // 1
knjiznica.priClanu(2);  // 3
knjiznica.priClanu(3);  // 0
knjiznica.priClanu(4);  // 1
// -----
knjiznica.clanVrne(2);
knjiznica.posodi(3, 1); // true
knjiznica.posodi(4, 1); // false  (both copies of title 1 are out)
knjiznica.posodi(4, 0); // false  (member 4 already has title 0)
knjiznica.posodi(1, 0); // true
knjiznica.posojeni(0);  // 2
knjiznica.posojeni(1);  // 2
knjiznica.posojeni(2);  // 1
// -----
knjiznica.clanVrne(3);
knjiznica.posodi(2, 1); // true
knjiznica.najNaslov();  // 1  (title 1 was lent 4 times)
```

## Notes

There are no lab notes (`zapiski.txt` is empty) this week.

### Fibonacci

- The state is just the last two terms, `a` and `b`. `naslednji()`:
  1. computes `c = a + b`;
  2. shifts the window by one (`a = b; b = c;`);
  3. returns `c`.

  The order of the assignments matters. If `b` were set first, the old value of `b` would be lost before it is copied into `a`.
- Because of this, the first call returns the **third** term. The two starting terms are never printed (Test01 starts with 7).
- `int` is enough, because the sheet guarantees results in $[-10^9, 10^9]$. The sum of two such numbers is at most $2 \cdot 10^9$, still below `Integer.MAX_VALUE` ≈ $2.147 \cdot 10^9$ (see [[Integer Overflow]]).
- Negative starting values work without any special case (Test05).
- The assistant added a second, parameterless constructor, `Fibonacci()`, which calls `this(0, 1)` and gives the ordinary Fibonacci sequence. This is constructor overloading from the lecture.

### Knjiznica

The assistant's attributes:

| attribute | type | meaning |
|---|---|---|
| `zaloga` | `int[stNaslovov]` | copies of each title still on the shelf (starts at `stIzvodovNaNaslov`) |
| `vsehIzposoj` | `int[stNaslovov]` | how many times each title was lent in total (never decreases) |
| `izposoje` | `boolean[stClanov][stNaslovov]` | `izposoje[clan][naslov]`: does this member have this title right now |

- **`posodi`** first checks the two reasons for refusal: the member already has the title, or no copy is left. If either holds, it returns `false`. Otherwise it updates all three arrays and returns `true`.
- **`clanVrne`** goes over the member's row of `izposoje`. For every `true` it returns the copy to `zaloga` and clears the cell. `vsehIzposoj` is **not** decreased, because it counts loans over all time.
- **`posojeni`** needs no loop: the number of lent copies is `stIzvodovKnjige - zaloga[naslov]`. The comment `v.1` in the code mentions the alternative, counting the `true` cells in that column.
- **`priClanu`** counts the `true` cells in the member's row with the conditional operator: `izposoje[clan][iNaslov] ? 1 : 0`.
- **`najNaslov`** is the usual index-of-maximum loop over `vsehIzposoj`. It starts from index 0, and the strict `>` keeps the smallest index when several titles are equal.
- The constructor fills `zaloga` with a loop. The comment shows the shorter `Arrays.fill(this.zaloga, this.stIzvodovKnjige)`. The `boolean` table needs no filling, because a new `boolean` array is already all `false`.

## Code

### Fibonacci (assistant's solution)

```java
/**
 * Razred za generiranje posplosenega Fibonaccijevega zaporedja.
 */

public class Fibonacci {

	private int a;
	private int b;

	public Fibonacci() {
		this(0, 1);
	}

	public Fibonacci(int a, int b) {
		this.a = a;
		this.b = b;
	}

	public int naslednji() {
		int c = this.a + this.b;
		this.a = this.b;
		this.b = c;
		return c;
	}
}
```

The assistant's solution passes all 10 tests.

My `Fibonacci.java` is the same idea, without the parameterless constructor. At first it did not compile: there was a stray `s` after `this.a = a;` in the constructor (`not a statement`). With that character removed, it passes all 10 tests.

### Knjiznica (assistant's solution)

```java
/**
 * Razred [Knjiznica]
 */

public class Knjiznica {
	
	private int stClanov;
	private int stNaslovov;
	private int stIzvodovKnjige;
	private int[] vsehIzposoj;
	private int[] zaloga;
	private boolean[][] izposoje;
	
	// konstruktor
	
	public Knjiznica(int stClanov, int stNaslovov, int stIzvodovNaNaslov) {
		this.stClanov = stClanov;
		this.stNaslovov = stNaslovov;
		this.stIzvodovKnjige = stIzvodovNaNaslov;
		
		this.vsehIzposoj = new int[this.stNaslovov];
		this.zaloga = new int[this.stNaslovov];
		for (int i = 0; i < this.zaloga.length; i++)
			this.zaloga[i] = this.stIzvodovKnjige;
		// Arrays.fill(this.zaloga, this.stIzvodovKnjige);
		this.izposoje = new boolean[this.stClanov][this.stNaslovov];
	}
	
	/**
	 * Knjiznica posodi clanu knjigo naslov
	 *
	 * @param 	clan	clan, ki si izposoja knjigo
	 * @param 	naslov	knjiga, ki si jo izposoja clan
	 * @return 	status uspesnosti izposoje
	 */

	public boolean posodi(int clan, int naslov) {
		if (this.izposoje[clan][naslov] || this.zaloga[naslov] <= 0)
			return false;
		this.vsehIzposoj[naslov]++;
		this.zaloga[naslov]--;
		this.izposoje[clan][naslov] = true;
		return true;
	}
	
	/**
	 * Clan knjiznici vrne vse svoje knjige.
	 *
	 * @param clan		clan, ki si izposoja knjigo
	 */

	public void clanVrne(int clan) {
		for (int iNaslov = 0; iNaslov < this.izposoje[clan].length; iNaslov++) {
			if (this.izposoje[clan][iNaslov]) {
				this.zaloga[iNaslov]++;
				this.izposoje[clan][iNaslov] = false;
			}
		}
	}
	
	/**
	 * Vrne trenutno stevilo posojenih izvodov neke knjige (emisija).
	 * 
	 * @param 	naslov 	naslov knjige, ki nas zanima
	 * @return 	stevilo posojenih izvodov
	 */

	public int posojeni(int naslov) {
		// v.1 - for po 1.dim count()
		// v.2
		return this.stIzvodovKnjige - this.zaloga[naslov];
	}
	
	/**
	 * Vrne skupno stevilo izvodov, ki jih ima clan izposojene.
	 *
	 * @param 	clan 	clan knjiznice
	 * @return 	stevilo izvodov
	 */

	public int priClanu(int clan) {
		int stKnjig = 0;
		for (int iNaslov = 0; iNaslov < this.izposoje[clan].length; iNaslov++) {
			stKnjig += this.izposoje[clan][iNaslov] ? 1 : 0;
		}
		return stKnjig;
	}
	
	/**
	 * Vrne indeks naslova, ki je bil najveckrat izposojen.
	 *
	 * @return 	indeks naslova
	 */

	public int najNaslov() {
		int iNajNaslov = 0;
		for (int iNaslov = 1; iNaslov < this.vsehIzposoj.length; iNaslov++) {
			if (vsehIzposoj[iNaslov] > vsehIzposoj[iNajNaslov])
				iNajNaslov = iNaslov;
		}
		return iNajNaslov;
	}
}
```

The assistant's solution passes all 11 tests.

My `Knjiznica.java` uses an `int[][] clanImaIzvodov` instead of the `boolean` table: 1 = the member has the title, 0 = they do not. `priClanu` can then simply add up the row. It also passes all 11 tests.

```java
	public boolean posodi(int clan, int naslov) {
		if (this.izvodi[naslov] > 0 && this.clanImaIzvodov[clan][naslov] < 1) {
			this.clanImaIzvodov[clan][naslov]++;	
			this.izvodi[naslov]--;
			izposojen[naslov]++;
			return true;
		}

		return false;
	}
```

## Questions

- [ ] 

## Connections

- Course: [[Programming 1]]
- Lecture: [[2026-11-26 - Overloading, Constructors and Inheritance - 8]] (several constructors, `this(...)`, overloading)
- Previous exercises: [[2026-11-23 - Exercises for Object Methods, Static Attributes and Resizable Arrays - 7]] (class `Oseba`, object methods)
- Exercises: [[Sources/programming_1/vaje/prog1/p1_vaje08/vaje08.pdf|vaje08]]
- Related: [[Class]], [[Object]], [[Constructor]], [[Method Overloading]], [[Fibonacci Sequence]], [[Two-dimensional Array]], [[Integer Overflow]]

## Sources

- Lab notes: [[Sources/programming_1/vaje/prog1/p1_vaje08/zapiski.txt|zapiski.txt]] (empty)
- Assistant's solutions: `programming_1/vaje/prog1/p1_vaje08/assistant/` (`Fibonacci.java`, `Knjiznica.java`)
- My solutions: `programming_1/vaje/prog1/p1_vaje08/` (`Fibonacci.java`, `Knjiznica.java`)
- Tests: `programming_1/vaje/prog1/p1_vaje08/fibonacci/` (`Test01.java` … `Test10.java`) and `programming_1/vaje/prog1/p1_vaje08/knjiznica/` (`Test01.java` … `Test11.java`)
