---
type: "[[Concepts]]"
status: developed
aliases:
  - gcd
  - GCD
  - Največji skupni delitelj
  - NSD
---

# Greatest Common Divisor

## Definition

If $m$ and $n$ are not both $0$, their **greatest common divisor** (*največji skupni delitelj*) is

$$\gcd(m, n) = \max\{d \in \mathbb{Z};\ d \mid m \text{ and } d \mid n\}$$

Example: $\gcd(10, 25) = 5$. Special cases: $\gcd(10, 0) = 10$, $\gcd(0, 0) = 0$.

## Explanation

- $m \mid n$ (*$m$ deli $n$*) means that $n = x \cdot m$ has an integer solution.
- $\gcd$ is **commutative and associative**, so $\gcd(a, b, c)$ makes sense.
- It is computed with the [[Euclidean Algorithm|(extended) Euclidean algorithm]], which also writes it as an integer linear combination $s \cdot m + t \cdot n = \gcd(m, n)$.
- Every common divisor of $m$ and $n$ divides every integer linear combination of them, so it also divides $\gcd(m, n)$.
- **[[Coprime Integers|Coprime]]** (*tuja*) numbers: $\gcd(a, b) = 1$, written $a \perp b$. If $a \mid bc$ and $a \perp b$, then $a \mid c$.
- **Link with lcm:** for $a, b \in \mathbb{N}$, $\gcd(a, b) \cdot \operatorname{lcm}(a, b) = a \cdot b$ ([[Least Common Multiple]]).
- **[[Linear Diophantine Equation|Linear Diophantine equations]]:** $ax + by = c$ is solvable exactly when $\gcd(a, b) \mid c$. All solutions are $x_0 + t\frac{b}{d}$, $y_0 - t\frac{a}{d}$ with $d = \gcd(a, b)$.

## Examples

**$\gcd(899, 812) = 29$** (Discrete structures, lecture 9), with the extended Euclidean algorithm.

**$6x + 15y = 7$ has no solution** (lecture 9): $\gcd(6, 15) = 3$ and $3 \nmid 7$.

**No power of 8 is $\equiv 1 \pmod{12}$** (lecture 10): that would need $8x + 12y = 1$, but $\gcd(8, 12) = 4 \nmid 1$.

**Powers of a cycle** (lecture 11): if $\alpha$ is one cycle of length $n$, then $\alpha^k$ splits into $\gcd(n, k)$ cycles of length $\frac{n}{\gcd(n, k)}$.

**Pairs with a given gcd** (Programming 1, exercises week 4): print all pairs from $[1, n]$ whose gcd is $g$. Both numbers must be multiples of $g$, so the loops step by $g$; a pair is still checked with `gcd(i, j) == ciljniGCD`, because e.g. $\gcd(6, 12) = 6 \ne 3$.

## Connections

- [[2026-11-02 - Exercises for Methods and Recursion - 4]] — task *Največji skupni delitelj*, recursive `gcd` (Programming 1)
- [[2026-11-30 - Divisibility, Euclidean Algorithm, Diophantine Equations and Prime Numbers - 9]] — definition, REA, coprime numbers, $\gcd \cdot \operatorname{lcm} = ab$, Diophantine equations (Discrete structures)
- [[2026-12-07 - Euler's Function, Congruences, Euler's Theorem and RSA - 10]] — coprime numbers in Euler's function, solvability of $8x + 12y = 1$, RSA keys (Discrete structures)
- [[2026-12-14 - Permutations, Cycles, Powers and Parity - 11]] — powers of a cycle (Discrete structures)
- [[Euclidean Algorithm]], [[Least Common Multiple]], [[Coprime Integers]], [[Linear Diophantine Equation]], [[Prime Number]], [[Recursion]]

## Sources

- G. Fijavž, *Diskretne strukture* (FRI, 2015), 7.2 *Deljivost celih števil*: gcd and lcm [[Sources/discrete_structures/ds.pdf#page=129|pp. 129–131]], REA [[Sources/discrete_structures/ds.pdf#page=132|pp. 132–135]], Izrek 7.5 ($\gcd \cdot \operatorname{lcm} = ab$) [[Sources/discrete_structures/ds.pdf#page=136|p. 136]]; 7.3 Linear Diophantine equations [[Sources/discrete_structures/ds.pdf#page=137|pp. 137–139]]
