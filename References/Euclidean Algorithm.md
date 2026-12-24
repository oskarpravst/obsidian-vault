---
type: "[[Concepts]]"
status: developed
aliases:
  - Evklidov algoritem
  - Extended Euclidean algorithm
  - Razširjen Evklidov algoritem
  - REA
---

# Euclidean Algorithm

## Definition

The **Euclidean algorithm** (*Evklidov algoritem*) computes the [[Greatest Common Divisor|greatest common divisor]] by repeated division with remainder:

$$\gcd(a, b) = \begin{cases} a & b = 0 \\ \gcd(b, a \bmod b) & \text{otherwise} \end{cases}$$

The **extended Euclidean algorithm** (*razširjen Evklidov algoritem*, REA) also writes every remainder as an integer linear combination of the inputs.

## Explanation

- **Division theorem** (*izrek o deljenju*): for $m > 0$ there are unique $k$, $r$ with $n = k \cdot m + r$, $0 \le r < m$. Each step replaces the pair by (smaller number, remainder), so the numbers keep falling and the algorithm ends.
- **REA as a table** (Discrete structures): start with rows $1 \cdot a + 0 \cdot b = a$ and $0 \cdot a + 1 \cdot b = b$. Each new row is an earlier row minus (quotient) × the row above it.
- **REA theorem:** $\gcd(m, n)$ is the last non-zero remainder, in the **second-to-last row**, and that row gives $s \cdot m + t \cdot n = \gcd(m, n)$.
- The **last row** (remainder $0$) gives the [[Least Common Multiple|least common multiple]].
- For positive inputs the signs of the coefficients alternate, because all quotients are positive.
- **Why it works:** every row is an integer linear combination of $a$ and $b$, so every common divisor divides every remainder, also the last non-zero one.
- **Uses:** solving [[Linear Diophantine Equation|linear Diophantine equations]], checking [[Coprime Integers|coprimality]], and finding the RSA key $e$ from $d \cdot e + (-\varphi) \cdot k = 1$.

## Examples

**$\gcd(899, 812)$** (Discrete structures, lecture 9):

| row | coefficients | remainder | division |
|---|---|---|---|
| I | $1 \cdot 899 + 0 \cdot 812$ | $= 899$ | |
| II | $0 \cdot 899 + 1 \cdot 812$ | $= 812$ | $899 = 1 \cdot 812 + 87$ |
| III $=$ I $- 1 \cdot$ II | $1 \cdot 899 + (-1) \cdot 812$ | $= 87$ | $812 = 9 \cdot 87 + 29$ |
| IV $=$ II $- 9 \cdot$ III | $(-9) \cdot 899 + 10 \cdot 812$ | $= 29$ | $87 = 3 \cdot 29 + 0$ |
| V $=$ III $- 3 \cdot$ IV | $28 \cdot 899 + (-31) \cdot 812$ | $= 0$ | |

$\gcd = 29$ (row IV), and $\operatorname{lcm}(899, 812) = 28 \cdot 899 = 31 \cdot 812$ (row V).

**In Java** (Programming 1, exercises week 4), the sheet's formula as a [[Recursion|recursive]] method, and the same with a [[While Loop|while loop]]:

```java
private static int gcd(int a, int b) {
	if (b == 0)
		return a;
	return gcd(b, a % b);
}
```

```java
private static int gcd(int a, int b) {
	while (b > 0) {
		int t = a;
		a = b;
		b = t % b;
	}
	return a;
}
```

## Connections

- [[2026-11-02 - Exercises for Methods and Recursion - 4]] — recursive and iterative `gcd` (Programming 1)
- [[2026-11-30 - Divisibility, Euclidean Algorithm, Diophantine Equations and Prime Numbers - 9]] — division theorem, REA table, REA theorem, Diophantine equations (Discrete structures)
- [[2026-12-07 - Euler's Function, Congruences, Euler's Theorem and RSA - 10]] — computing the RSA key $e$ from $d$ (Discrete structures)
- [[Greatest Common Divisor]], [[Least Common Multiple]], [[Coprime Integers]], [[Linear Diophantine Equation]], [[RSA]], [[Recursion]], [[While Loop]]

## Sources

- G. Fijavž, *Diskretne strukture* (FRI, 2015), Izrek 7.1 (division theorem) [[Sources/discrete_structures/ds.pdf#page=128|p. 128]], REA and Izrek 7.2 [[Sources/discrete_structures/ds.pdf#page=132|pp. 132–135]]
