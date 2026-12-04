---
type: "[[Lectures]]"
course: "[[Discrete structures]]"
date: 2026-11-30
week: "9"
---

# 2026-11-30 - Divisibility, Euclidean Algorithm, Diophantine Equations and Prime Numbers

## Main Idea

The lecture starts **number theory** (*teorija števil*) with the **divisibility of integers** (*deljivost celih števil*). The division theorem (*izrek o deljenju*) gives a unique quotient and remainder, and $m \mid n$ means that $n = x \cdot m$ has an integer solution (also for $0$). Then the [[Greatest Common Divisor|greatest common divisor]] $\gcd$ and the [[Least Common Multiple|least common multiple]] $\operatorname{lcm}$, which are computed with the [[Euclidean Algorithm|extended Euclidean algorithm]] (*razširjen Evklidov algoritem*, REA): it writes integer linear combinations (*celoštevilske linearne kombinacije*) row by row, the second-to-last row gives the $\gcd$ and the last row the $\operatorname{lcm}$. With it come [[Coprime Integers|coprime numbers]] (*tuja števila*), the rule "$a \mid bc$ and $a \perp b \Rightarrow a \mid c$" and $\gcd(a, b) \cdot \operatorname{lcm}(a, b) = a \cdot b$. An [[Inclusion–Exclusion Principle|inclusion–exclusion]] problem counts multiples with $A_m \cap A_n = A_{\operatorname{lcm}(m, n)}$. **Linear Diophantine equations** (*linearne diofantske enačbe*) $ax + by = c$ are solved with REA, are solvable exactly when $\gcd(a, b) \mid c$, and have the general solution $x_0 + t\frac{b}{d}$, $y_0 - t\frac{a}{d}$ (example: cakes and cream slices). The last part is about [[Prime Number|prime numbers]] (*praštevila*): basic claims, Euclid's theorem that there are infinitely many primes ([[Proof by Contradiction|proof by contradiction]]), and the existence and uniqueness of the prime factorisation (*enolični razcep*) by [[Mathematical Induction|induction]].

## Notes

### Divisibility of integers (*deljivost celih števil*)

> [!theorem] Division theorem (*izrek o deljenju*)
> Let $m, n \in \mathbb{Z}$ and $m > 0$. There exist unique (*enolični*) integers $k$ and $r$ such that
> $$n = k \cdot m + r, \qquad 0 \le r < m.$$

(The notebook writes $0 \le r \le m$; with $r = m$ the pair would not be unique, e.g. $8 = 2 \cdot 4 + 0 = 1 \cdot 4 + 4$ — textbook, Izrek 7.1, p. 128.)

- $k$ is the **quotient** (*kvocient*) of $n$ and $m$: $k = \left\lfloor \dfrac{n}{m} \right\rfloor$ (rounded down — *zaokrožimo navzdol*).
- $r$ is the **remainder** (*ostanek*) when dividing $n$ by $m$.

| $n$ | $=$ | $k \cdot m$ | $+\ r$ | |
|---|---|---|---|---|
| $17$ | $=$ | $4 \cdot 4$ | $+\ 1$ | |
| $15$ | $=$ | $3 \cdot 4$ | $+\ 3$ | |
| $-15$ | $=$ | $-3 \cdot 4$ | $+\ (-3)$ | ✗ (negative remainder) |
| $-15$ | $=$ | $-4 \cdot 4$ | $+\ 1$ | ✓ |

**Divisibility:** $m$ divides $n$ (*$m$ deli $n$*), $m \mid n$, if the equation

$$n = x \cdot m$$

has an integer solution (*celoštevilsko rešitev*).

- For which $m$ is $0 = m \cdot x$ solvable? For every integer (*za čisto vse, za vsako celo število*), with $x = 0$.
- For which $n$ is $n = 0 \cdot x$ solvable? Only for $n = 0$ (*samo za $n = 0$*). So $0$ divides $0$ (*$0$ deli $0$*), and no other number.

### Greatest common divisor and least common multiple

If $m$ and $n$ are not (both) equal to $0$, we can define:

- **gcd** … greatest common divisor (*največji skupni delitelj*):
  $$\gcd(m, n) = \max\{d \in \mathbb{Z};\ d \mid m \text{ and } d \mid n\}$$
  Example: $\gcd(10, 25) = 5$.
- **lcm** … least common multiple (*najmanjši skupni večkratnik*):
  $$\operatorname{lcm}(m, n) = \min\{v \in \mathbb{Z};\ m \mid v \text{ and } n \mid v \text{ and } v > 0\}$$
  Example: $\operatorname{lcm}(10, 25) = 50$. (The notebook first lists common multiples $-2500, -300, -250, 0, \dots$ and crosses them out: they are not positive.)

Special cases:

$$\operatorname{lcm}(10, 0) = 0, \qquad \gcd(10, 0) = 10, \qquad \gcd(0, 0) = 0, \qquad \operatorname{lcm}(0, 0) = 0$$

$\gcd$ and $\operatorname{lcm}$ are **commutative and associative** operations (*komutativni in asociativni operaciji*):

$$\gcd(a, b) = \gcd(b, a), \qquad \operatorname{lcm}(a, \operatorname{lcm}(b, c)) = \operatorname{lcm}(\operatorname{lcm}(a, b), c) =: \operatorname{lcm}(a, b, c)$$

### Extended Euclidean algorithm (*razširjen Evklidov algoritem*, REA)

**Example:** find $\gcd(899, 812)$ (*poišči*).

We write **integer linear combinations** (*celoštevilske linearne kombinacije*)

$$a \cdot 899 + b \cdot 812, \qquad a, b \in \mathbb{Z},$$

with a result as small as possible (*kar se da majhen rezultat*), but $> 0$. Each new row is an earlier row minus a multiple of the row above it; the multiple is the quotient from the division on the right.

| row | coefficients (*koeficienti*) | remainder (*ostanek*) | division |
|---|---|---|---|
| I | $1 \cdot 899 + 0 \cdot 812$ | $= 899$ | |
| II | $0 \cdot 899 + 1 \cdot 812$ | $= 812$ (smaller — *manjše*) | $899 = 1 \cdot 812 + 87$ |
| III $=$ I $- 1 \cdot$ II | $1 \cdot 899 + (-1) \cdot 812$ | $= 87$ (smaller) | $812 = 9 \cdot 87 + 29$ |
| IV $=$ II $- 9 \cdot$ III | $(-9) \cdot 899 + 10 \cdot 812$ | $= 29$ | $87 = 3 \cdot 29 + 0$ |
| V $=$ III $- 3 \cdot$ IV | $28 \cdot 899 + (-31) \cdot 812$ | $= 0$ | |

- Row IV is the **second-to-last row of REA** (*predzadnja vrstica REA*): $29$ is the greatest common divisor (*največji skupni delitelj*).
- Row V is the **last row of REA** (*zadnja vrstica REA*), with remainder $0$.

Why is $29$ the gcd?

- **Claim** (*trdimo*): $29$ divides all right-hand sides (the remainders — *ostanke*) of the equations.
- $29$ is an integer linear combination of $812$ and $899$.
- If $d$ divides $899$ and $812$, it must also divide every integer linear combination of them, so it also divides $29$.

**REA theorem** (*izrek REA*): $\gcd(m, n) = $ … (missing in the notebook — *manjka*; textbook, Izrek 7.2, p. 134: $\gcd(m, n)$ is the last non-zero remainder of REA, the one in the second-to-last row, and that row writes it as an integer linear combination $s \cdot m + t \cdot n = \gcd(m, n)$.)

If both inputs are positive, the signs of the coefficients alternate negative → positive → negative (*bo alterniralo*), because all quotients are positive (*vsi kvocienti so pozitivni*).

### Coprime numbers (*tuja števila*)

$a$ and $b$ are **coprime** (*tuji*) if $\gcd(a, b) = 1$. We write $a \perp b$.

**Example:** $89 \perp 81$.

| row | coefficients | remainder | division |
|---|---|---|---|
| I | $1 \cdot 89 + 0 \cdot 81$ | $= 89$ | |
| II | $0 \cdot 89 + 1 \cdot 81$ | $= 81$ | $89 = 1 \cdot 81 + 8$ |
| III | $1 \cdot 89 + (-1) \cdot 81$ | $= 8$ | $81 = 10 \cdot 8 + 1$ |
| IV | $(-10) \cdot 89 + 11 \cdot 81$ | $= \boxed{1}$ | $8 = 8 \cdot 1 + 0$ |
| V | $81 \cdot 89 + (-89) \cdot 81$ | $= 0$ | |

**Example:** $5 \perp 7$:

$$(-4) \cdot 5 + 3 \cdot 7 = 1$$

All these numbers ($-4$, $5$, $3$, $7$) are coprime to each other (*vsa ta števila so si tuja*).

> [!theorem] Claim
> If $a \mid (b \cdot c)$ and $a \perp b$, then $a \mid c$.

**Proof.**

- $a \mid b \cdot c$ … $\exists k: a \cdot k = b \cdot c$
- $a \perp b$ … $\exists r, s: r \cdot a + s \cdot b = 1$

$$
\begin{aligned}
c = c \cdot 1 &= c \cdot (r \cdot a + s \cdot b) \\
&= a \cdot c \cdot r + s \cdot b \cdot c \\
&= a \cdot c \cdot r + a \cdot k \cdot s \\
&= a\,(c \cdot r + k \cdot s)
\end{aligned}
$$

so $a \mid c$. $\blacksquare$

> [!theorem] Theorem (*izrek*)
> Let $a, b \in \mathbb{N}$. Then
> $$\gcd(a, b) \cdot \operatorname{lcm}(a, b) = a \cdot b.$$

**Proof.** Let $d = \gcd(a, b)$ and

$$a = a_1 \cdot d, \qquad b = b_1 \cdot d, \qquad a_1 \perp b_1$$

(The notebook writes $b = b \cdot d$.) The candidate is

$$v = \frac{a \cdot b}{\gcd(a, b)} = \frac{a \cdot b}{d}, \qquad v = a_1 \cdot b = a \cdot b_1,$$

so $v$ is a (common) multiple of $a$ and $b$ (*skupni večkratnik*). Let $V$ be any common multiple of $a$ and $b$ (*poljuben skupni večkratnik*):

$$V = p \cdot a = q \cdot b \;\Rightarrow\; p \cdot a_1 = q \cdot b_1$$

$$a_1 \mid q \cdot b_1 \text{ and } a_1 \perp b_1 \;\Rightarrow\; a_1 \mid q \;\Rightarrow\; q = \ell \cdot a_1$$

(The notebook writes $a_1 \perp q$; by the claim above, $a_1 \mid q$ — textbook p. 136.)

$$V = q \cdot b = \ell \cdot \underbrace{a_1 \cdot b}_{v} = \ell \cdot v$$

Every common multiple is a multiple of $v$, so $v$ really is $\operatorname{lcm}(a, b)$ (*$v$ je res $\operatorname{lcm}(a, b)$*). This works for $a, b > 0$. $\blacksquare$

In the last row of REA the (least — *najmanjši*) common multiple is written: from before (*od prej*) $81 \cdot 89$ and $28 \cdot 899$:

$$\operatorname{lcm}(89, 81) = 81 \cdot 89, \qquad \operatorname{lcm}(899, 812) = 28 \cdot 899 = 31 \cdot 812$$

### Problem: inclusion and exclusion with divisibility

**Problem** (*naloga*): how many numbers in the integer interval $[1, \dots, 96]$ are divisible by $6$ and divisible neither by $24$ nor by $32$?

$A_n$ is the set of numbers in the interval divisible by $n$. Then $A_m \cap A_n = A_{\operatorname{lcm}(m, n)}$ and $|A_n| = \left\lfloor \frac{96}{n} \right\rfloor$.

$$
\begin{aligned}
|A_6 \setminus (A_{24} \cup A_{32})| &= |A_6| - |A_6 \cap A_{24}| - |A_6 \cap A_{32}| + |A_6 \cap A_{24} \cap A_{32}| \\
&= |A_6| - |A_{\operatorname{lcm}(6, 24)}| - |A_{\operatorname{lcm}(6, 32)}| + |A_{\operatorname{lcm}(6, 24, 32)}| \\
&= |A_6| - |A_{24}| - |A_{96}| + |A_{96}| \\
&= |A_6| - |A_{24}| = \left\lfloor \tfrac{96}{6} \right\rfloor - \left\lfloor \tfrac{96}{24} \right\rfloor = 16 - 4 = 12
\end{aligned}
$$

### Diophantine equations (*diofantske enačbe*)

When an equation has integer data, we look for integer solutions (*če ima celoštevilske podatke, iščemo celoštevilske rešitve*).

A **linear Diophantine equation with two unknowns** (*linearna diofantska enačba z dvema neznankama*, LDE):

$$a \cdot x + b \cdot y = c, \qquad a, b, c \in \mathbb{Z},$$

and we look for an integer solution.

#### Example: cakes and cream slices (*torte in kremšnite*)

A group of children ate cakes and cream slices (*kremšnite*). How many cakes and how many cream slices did they eat, if the bill is €98.25, a cream slice costs €6.75 and a cake €5.25? They ate more cakes than cream slices.

- $x$: number of cream slices (*# kremšnit*)
- $y$: number of cakes (*# tort*)

$$6.75x + 5.25y = 98.25 \quad / \cdot 100 \ \text{("in cents" — *za cente*)}$$

Solving for $y = \frac{98.25 - 6.75x}{5.25}$ does not work (*ne gre tako*), because $x, y \in \mathbb{Z}$ (here even $x, y \in \mathbb{N}$).

$675x + 525y = 9825$, and dividing by $75$ (*deljimo z 75*):

$$9x + 7y = 131$$

| row | coefficients | remainder | division |
|---|---|---|---|
| I | $1 \cdot 9 + 0 \cdot 7$ | $= 9$ | |
| II | $0 \cdot 9 + 1 \cdot 7$ | $= 7$ | $9 = 1 \cdot 7 + 2$ |
| III | $1 \cdot 9 + (-1) \cdot 7$ | $= 2$ | $7 = 3 \cdot 2 + 1$ |
| IV | $(-3) \cdot 9 + 4 \cdot 7$ | $= 1$ $\quad / \cdot 131$ | $2 = 2 \cdot 1 + 0$ |
| V | $7 \cdot 9 + (-9) \cdot 7$ | $= 0$ $\quad / \cdot t$ | |

Multiply the second-to-last row by $131$, add $t$ times the last row (it adds $0$):

$$x_t = -3 \cdot 131 + 7t = -393 + 7t, \qquad y_t = 4 \cdot 131 - 9t = 524 - 9t$$

Both must be $\ge 0$ (for $\mathbb{N}$ — *za $\mathbb{N}$*):

$$-393 + 7t \ge 0 \;\Rightarrow\; t \ge \frac{393}{7} = 56.14 \;\Rightarrow\; t \ge 57$$

$$524 - 9t \ge 0 \;\Rightarrow\; t \le \frac{524}{9} = 58.22 \;\Rightarrow\; t \le 58$$

| $t$ | $x_t$ (cream slices) | $y_t$ (cakes) |
|---|---|---|
| $57$ | $6$ | $11$ |
| $58$ | $13$ | $2$ |

They ate more cakes than cream slices, so the answer is $t = 57$: **6 cream slices and 11 cakes** (boxed in the notebook).

#### Solvability

**Example:** find a solution of $6x + 15y = 7$ (*poišči rešitev*).

| row | coefficients | remainder | division |
|---|---|---|---|
| I | $1 \cdot 6 + 0 \cdot 15$ | $= 6$ | |
| II | $0 \cdot 6 + 1 \cdot 15$ | $= 15$ | $6 = 0 \cdot 15 + 6$ |
| III $=$ I $- 0 \cdot$ II | $1 \cdot 6 + 0 \cdot 15$ | $= 6$ | $15 = 2 \cdot 6 + 3$ |
| IV $=$ II $- 2 \cdot$ III | $(-2) \cdot 6 + 1 \cdot 15$ | $= 3$ | $6 = 2 \cdot 3 + 0$ |
| V $=$ III $- 2 \cdot$ IV | $5 \cdot 6 + (-2) \cdot 15$ | $= 0$ | |

To get $7$ we would have to multiply row IV by $\frac{7}{3}$ (*da dobimo 7*), which is not an integer. This equation is not solvable (*ta ni rešljiva*): $6x + 15y$ is always a multiple of $3$ (*vedno bo večkratnik 3*), and $3$ does not divide $7$ (*3 ne deli 7*).

> [!theorem] Solvability (*rešljivost*)
> $ax + by = c$ is solvable exactly when (*rešljive so, ko*) $\gcd(a, b) \mid c$.

> [!theorem] Theorem (*izrek*)
> Let the pair $x_0, y_0$ solve the LDE $ax + by = c$, and let $d = \gcd(a, b)$. Then
> $$x_t = x_0 + t \cdot \frac{b}{d}, \qquad y_t = y_0 - t \cdot \frac{a}{d},$$
> where $t$ is an arbitrary integer (*poljubno celo število*), are all solutions of this Diophantine equation (*vse rešitve te diofantske enačbe*).

(The notebook writes the index as $x_k$, $y_k$.)

With more unknowns:

$$a_1 x_1 + a_2 x_2 + \dots + a_n x_n = c$$

is solvable exactly when (*je rešljiva takrat, ko*)

$$\gcd(a_1, a_2, \dots, a_n) \mid c.$$

Linear equations with more variables are solved with Euler's method (*z Eulerjevo metodo*).

### Prime numbers (*praštevila*)

Reminder: if $a \mid b \cdot c$ and $a \perp b$, then $a \mid c$.

A **prime number** (*praštevilo*) is a natural number (without $0$ — *brez 0*) that has exactly $2$ positive divisors (*natanko 2 poz. delitelja*). Otherwise it is $1$ or a **composite number** (*sestavljeno število*).

**Twin primes** (*praštevilska dvojčka*) are primes of the form $(p, p + 2)$.

**Claims** (*trditve*):

1. Let $p$ be a prime and $a \in \mathbb{Z}$. Then $p \mid a$ or $p \perp a$.
   **Proof** (*dokaz*): $\gcd(a, p) \in \{1, p\}$.
   - If $\gcd(a, p) = 1$ … $a \perp p$.
   - If $\gcd(a, p) = p$ … $p \mid a$.
2. Let $p$ be a prime, $a, b \in \mathbb{Z}$ and $p \mid a \cdot b$. Then $p \mid a$ or $p \mid b$. Again $\gcd(a, p) \in \{1, p\}$:
   - if $\gcd(a, p) = 1$ ($a \perp p$) $\Rightarrow p \mid b$,
   - if $\gcd(a, p) = p$ $\Rightarrow p \mid a$.
3. Every $n \in \mathbb{N}$ with $n \ge 2$ is divisible by some prime (*je deljiv s katerim od praštevil*).
   - If $n$ is a prime, then $n \mid n$ ✓.
   - If $n$ is not a prime, let $d$ be the smallest of its (strictly positive) divisors that is $> 1$. Because $n$ has at least 3 divisors among the strictly positive natural numbers, $d < n$ and $d \ge 2$. We can use induction: inductively, $d$ is divisible by a prime (if it is not a prime itself — *če ni že sam praštevilo*).

> [!theorem] Euclid's theorem (*Evklidov izrek*)
> There are infinitely many primes (*obstaja neskončno mnogo praštevil*).

The prototype of a proof by contradiction (*prototip dokaza s protislovjem*).

**Proof.** Assume there are finitely many primes (*privzemimo, da obstaja končno mnogo praštevil*), and let $p_1, p_2, p_3, \dots, p_\ell$ be all the primes. Then

$$N = p_1 \cdot p_2 \cdot p_3 \cdots p_\ell + 1$$

is a natural number and $N \ge 2$. By claim 3, $N$ is divisible by one of the primes, but $N$ is not divisible by any of $p_1, p_2, \dots, p_\ell$ (each leaves the remainder $1$). Here we have a contradiction (*tukaj imam protislovje*) $\rightarrow\!\leftarrow$: there are infinitely many primes. $\blacksquare$

**Question:** are there infinitely many twin primes (*ali je praštevilskih dvojčkov neskončno mnogo*)?

#### Unique factorisation (*enolični razcep*)

(Claim used: every $n \ge 2$ is divisible by some prime.)

> [!theorem] Theorem (*izrek*)
> 1. Every natural number ($\ge 2$) can be written as a product of primes (*produkt praštevil*).
> 2. This factorisation is unique (*enoličnost razcepa*), up to the order of the factors.

**Proof of 1** — by induction (*z indukcijo*).

- **Base case** (BI): $2 = 2$, $3 = 3$, $4 = 2 \cdot 2$, $5 = 5$, $6 = 2 \cdot 3$.
- **Induction step** (IK): choose $n \in \mathbb{N}$, $n \ge 3$. Assume inductively that all natural numbers $m$ with $2 \le m \le n - 1$ have a prime factorisation (*praštevilski razcep*).
  - If $n$ is a prime, then $n = n$ is its prime factorisation.
  - If $n$ is not a prime, then $n = p \cdot n_1$, where $p$ is a prime and $n_1 \le n - 1$. By the induction hypothesis, $n_1$ has a prime factorisation $n_1 = p_1 \cdot p_2 \cdots p_j$, and so
    $$n = p \cdot p_1 \cdot p_2 \cdots p_j. \qquad \blacksquare$$

**Proof of 2** — by induction.

- **Base case** (BI): $2 = 2$, $3 = 3$, $4 = 2 \cdot 2$, $5 = 5$, $6 = 2 \cdot 3$.
- **Induction step** (IK): choose $n \in \mathbb{N}$, $n \ge 3$. Assume that every $m$ with $2 \le m \le n - 1$ has a "unique" prime factorisation. Let

  $$n = p_1 \cdot p_2 \cdots p_k, \qquad n = q_1 \cdot q_2 \cdots q_\ell$$

  $$p_1 \le p_2 \le \dots \le p_k, \qquad q_1 \le q_2 \le \dots \le q_\ell \qquad \text{and} \qquad q_1 \le p_1$$

  ($q_1 \le p_1$ without loss of generality — BŠS.)

  1. If $q_1 = p_1$, then I observe (*opazujem*)
     $$n_1 = p_2 \cdots p_k, \qquad n_1 = q_2 \cdots q_\ell$$
     are the same number. Because $n_1 < n$, the two factorisations are identical (*identična*), so all $q_i = p_i$.
  2. If $q_1 < p_1$, I reason like this (*razmišljam takole*): $q_1 \mid n$, so $q_1 \mid p_1 \cdot p_2 \cdots p_k$ and $q_1 \perp p_1$, so $q_1 \mid p_2 \cdots p_k$. (Induction:) $q_1 \mid p_2 \cdot p_3 \cdots p_k$ and $q_1 \perp p_2$, so $q_1 \mid p_3 \cdots p_k$, …, until $q_1 \mid p_k$ $\rightarrow\!\leftarrow$. $\blacksquare$

## Questions

- [ ] How does the lcm definition with $v > 0$ fit $\operatorname{lcm}(10, 0) = 0$? (No positive $v$ is a multiple of $0$.)
- [ ] Why does the last row of REA give the lcm ($28 \cdot 899 = 31 \cdot 812$)? The notebook states it without proof.
- [ ] How does Euler's method solve linear Diophantine equations with more than two unknowns?
- [ ] Are there infinitely many twin primes $(p, p + 2)$?

## Connections

- Course: [[Discrete structures]]
- Exercises: [[Sources/discrete_structures/photoNotes/vaje/vaje 9.pdf|vaje 9]]
- Previous lecture: [[2026-11-23 - Partial Orders, Functions and Cardinality of Sets - 8]] — divisibility as a partial order, the principle of inclusion and exclusion, the floor of $\frac{n}{m}$
- [[Greatest Common Divisor]], [[Least Common Multiple]], [[Euclidean Algorithm]], [[Coprime Integers]], [[Linear Diophantine Equation]], [[Prime Number]], [[Fundamental Theorem of Arithmetic]], [[Euclid's Theorem]], [[Twin Primes]]
- [[Inclusion–Exclusion Principle]]: counting multiples with $A_m \cap A_n = A_{\operatorname{lcm}(m, n)}$ ([[2026-11-23 - Partial Orders, Functions and Cardinality of Sets - 8|lecture 8]])
- [[Mathematical Induction]]: existence and uniqueness of the prime factorisation (strong induction)
- [[Proof by Contradiction]], [[Contradiction]]: Euclid's theorem
- [[Partial Order]]: divisibility $\mid$ partially orders $\{1, 2, 3, \dots\}$ but not $\mathbb{Z}$ ($5 \mid -5$ and $-5 \mid 5$)

## Sources

- Handwritten notes: [[Sources/discrete_structures/photoNotes/lectures/lecture 9/lecture 9.pdf|lecture 9]]
- G. Fijavž, *Diskretne strukture* (FRI, 2015): 7.2 Divisibility of integers, division theorem (Izrek 7.1, p. 128), gcd and lcm (pp. 129–131), counting multiples (pp. 131–132), REA (Izrek 7.2, pp. 132–135), coprime numbers and Trditev 7.4 (p. 135), $\gcd \cdot \operatorname{lcm} = ab$ (Izrek 7.5, p. 136), 7.3 Linear Diophantine equations (Izrek 7.6–7.8, pp. 137–139), 7.4 Prime numbers (Trditev 7.9, Lema 7.10, Izrek 7.11–7.12, pp. 140–142) — [[Sources/discrete_structures/ds.pdf#page=128|ds.pdf]]
