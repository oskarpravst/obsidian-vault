---
type: "[[Lectures]]"
course: "[[Discrete structures]]"
date: 2026-12-07
week: "10"
---

# 2026-12-07 - Euler's Function, Congruences, Euler's Theorem and RSA

## Main Idea

The lecture continues number theory in four steps.

1. **[[Euler's Totient Function|Euler's function]]** $\varphi$ (*Eulerjeva funkcija*) counts the numbers between $1$ and $n$ that are [[Coprime Integers|coprime]] to $n$. For a prime, $\varphi(p) = p - 1$, and for a prime power, $\varphi(p^n) = p^n - p^{n-1}$. Because $\varphi$ is multiplicative, it can be computed from the [[Fundamental Theorem of Arithmetic|prime factorisation]] of any number.
2. **[[Congruence|Congruences]]** (*kongruence*) $a \equiv b \pmod m$ form an equivalence relation that respects $+$, $-$, $\cdot$ and powers. A common factor may be cancelled only when it is coprime to the modulus. With congruences we compute remainders of huge powers ($3^{120}$ mod $13$, $9^{8^{7^6}}$ mod $11$) by looking for the period of the remainders.
3. **[[Euler's Theorem]]**: $a^{\varphi(m)} \equiv 1 \pmod m$ for $a \perp m$. The proof uses the bijection $x \mapsto a \cdot x \bmod m$. Its special case is **[[Fermat's Little Theorem|Fermat's little theorem]]**.
4. **[[RSA]]**, the public-key cryptosystem (*kriptosistem*) built on these results, followed by the **Fermat primality test** (*Fermatov praštevilski test*).

## Notes

### Euler's function (*Eulerjeva formula / funkcija* $\varphi$)

$$\varphi : \mathbb{N} \to \mathbb{N}, \qquad \varphi(n) = \left|\{k \in \mathbb{N};\ 1 \le k \le n \text{ and } k \perp n\}\right|$$

For example, for $\varphi(10)$ we look among the 10 numbers $1, \dots, 10$ for those that are coprime to $10$ (*me zanimajo števila, ki so tuja 10-tki*).

**Examples** (*zgledi*):

| $n$ | $\varphi(n)$ | numbers coprime to $n$ |
|---|---|---|
| $4$ | $2$ | $1, \not 2, 3, \not 4$ → $\{1, 3\}$ |
| $5$ | $4$ | $1, 2, 3, 4, \not 5$ |
| $6$ | $2$ | |
| $2$ | $1$ | |
| $1$ | $1$ | |
| $0$ | $0$ | |

> [!theorem] Claim (*trditev*)
> If $p$ is a prime, then $\varphi(p) = p - 1$: all of $1, 2, \dots, p - 1$ are coprime to $p$, and $p$ itself is not.

> [!theorem] Claim
> $$\varphi(p^n) = p^n - p^{n-1}$$

**Proof.** Take $a \in [1, \dots, p^n]$. When is $a \perp p^n$, or rather, when is $a$ **not** coprime to $p^n$, i.e. $\gcd(a, p^n) \ne 1$?

- The divisors of $p^n$ are $1, p, p^2, \dots, p^k, \dots, p^n$.
- So if $\gcd(a, p^n) \ne 1$, then $\gcd(a, p^n) = p^k$ for some $1 \le k \le n$.
- $p^k \mid a \Rightarrow p \mid a$.

The numbers that are not coprime to $p^n$ are therefore exactly the multiples of $p$ (*to so natančno večkratniki $p$*). There are exactly $p^{n-1}$ such multiples in $[1, p^n]$, and so $\varphi(p^n) = p^n - p^{n-1}$. $\blacksquare$

> [!theorem] Claim: $\varphi$ is a multiplicative function (*multiplikabilna funkcija*)
> Let $a, b \in \mathbb{N}$ and $a \perp b$. Then … (the notebook says "missing — write it" (*manjka — napiši*). The textbook, Trditev 7.15, p. 143, states it: $\varphi(a \cdot b) = \varphi(a) \cdot \varphi(b)$.)

Let $n = p_1^{k_1} \cdot p_2^{k_2} \cdots p_n^{k_n}$. Then

$$
\begin{aligned}
\varphi(n) &= \varphi(p_1^{k_1}) \cdot \varphi(p_2^{k_2}) \cdots \varphi(p_n^{k_n}) \\
&= (p_1^{k_1} - p_1^{k_1 - 1})(p_2^{k_2} - p_2^{k_2 - 1}) \cdots (p_n^{k_n} - p_n^{k_n - 1}) \\
&= p_1^{k_1 - 1}(p_1 - 1) \cdot p_2^{k_2 - 1}(p_2 - 1) \cdots p_n^{k_n - 1}(p_n - 1)
\end{aligned}
$$

A second possibility (*druga možnost*):

$$
\varphi(n) = p_1^{k_1}\left(1 - \tfrac{1}{p_1}\right) \cdot p_2^{k_2}\left(1 - \tfrac{1}{p_2}\right) \cdots p_n^{k_n}\left(1 - \tfrac{1}{p_n}\right) = n\left(1 - \tfrac{1}{p_1}\right)\left(1 - \tfrac{1}{p_2}\right) \cdots \left(1 - \tfrac{1}{p_n}\right)
$$

To compute Euler's function we must know the prime factorisation of $n$ (*nujno moramo poznati praštevilski razcep*).

**Examples:**

$$\varphi(1000) = \varphi(2^3 \cdot 5^3) = \varphi(2^3) \cdot \varphi(5^3) = 2^2(2 - 1) \cdot 5^2(5 - 1) = 400$$

The notebook first tries $\varphi(720) = \varphi(8 \cdot 9 \cdot 10) = 4 \cdot 6 \cdot 4 = 96$. This is wrong (*to je narobe*), because $8$ and $10$ are not coprime (*nista tuji*). The factors must be pairwise coprime:

$$\varphi(720) = \varphi(16 \cdot 9 \cdot 5) = \varphi(16) \cdot \varphi(9) \cdot \varphi(5) = 2^3(2 - 1) \cdot 3^1(3 - 1) \cdot 5^0(5 - 1) = 8 \cdot 3 \cdot 2 \cdot 4 = 192$$

### Congruences (*kongruence*)

Let $a \in \mathbb{Z}$ and $m \in \mathbb{N}$, $m \ge 2$. Then $a \bmod m$ is the remainder of $a$ when divided by $m$.

**Congruence modulo $m$** (*kongruenca po modulu $m$*):

$$a \equiv b \pmod m \iff m \mid (a - b) \iff a \bmod m = b \bmod m$$

**Properties of congruence** (*lastnosti kongruence*):

1. It is an [[Equivalence Relation|equivalence relation]] on $\mathbb{Z}$.
2. If $a \equiv b \pmod m$, then
   $$a \pm c \equiv b \pm c, \qquad a \cdot c \equiv b \cdot c, \qquad a^n \equiv b^n \pmod m.$$
   **Proof** for powers: we know $a \equiv b \pmod m$, i.e. $m \mid (a - b)$. Is $a^n \equiv b^n \pmod m$, i.e. does $m \mid (a^n - b^n)$? Yes, because
   $$a^n - b^n = (a - b)(a^{n-1} + a^{n-2}b + \dots + ab^{n-2} + b^{n-1}). \checkmark$$
3. If $a \equiv b \pmod m$ and $c \equiv d \pmod m$, then
   $$a \pm c \equiv b \pm d \pmod m, \qquad a \cdot c \equiv b \cdot d \pmod m.$$
   **Proof:** $m \mid (a - b)$ and $m \mid (c - d)$.
   - Sum: $(a + c) - (b + d) = (a - b) + (c - d)$. ✓
   - Product: $a \cdot c - b \cdot d = a \cdot c - b \cdot c + b \cdot c - b \cdot d = (a - b) \cdot c + b\,(c - d)$. ✓

**Cancelling** (*krajšanje*): $4 \equiv 14 \pmod{10}$, i.e. $2 \cdot 2 \equiv 2 \cdot 7 \pmod{10}$, but $2 \not\equiv 7 \pmod{10}$. We may not cancel the factor $2$ (*ne smem krajšat*).

We may cancel factors that are coprime to the modulus (*lahko krajšam faktorje, ki so tuji modulu*):

$$a \cdot c \equiv b \cdot c \pmod m \text{ and } c \perp m$$
$$m \mid a \cdot c - b \cdot c, \qquad m \mid (a - b) \cdot c \;\Rightarrow\; m \mid (a - b)$$

### Remainders of large powers

**Example:** the remainder of $3^{120}$ when divided by $13$ (*ostanek pri deljenju*).

$$
\begin{aligned}
3^0 &\equiv 1 \pmod{13} \\
3^1 &\equiv 3 \pmod{13} \\
3^2 &\equiv 9 \pmod{13} \\
3^3 &= 3^2 \cdot 3 \equiv 9 \cdot 3 = 27 \equiv 1 \pmod{13} \\
3^4 &\equiv 3^3 \cdot 3 \equiv 1 \cdot 3 \equiv 3 \pmod{13} \\
3^5 &\equiv 3^3 \cdot 3^2 \equiv 1 \cdot 9 \equiv 9 \pmod{13} \\
3^6 &\equiv 3^3 \cdot 3^3 \equiv 1 \cdot 1 \equiv 1 \pmod{13}
\end{aligned}
$$

So $3^{a+3} \equiv 3^a \pmod{13}$, and

$$3^{120} = 3^{3 \cdot 40} = (3^3)^{40} \equiv 1 \pmod{13}.$$

**Example:** the last digit (*zadnja cifra*) of $9^{8^{7^6}}$, i.e. its remainder modulo $10$.

$$9^0 \equiv 1, \qquad 9^1 \equiv 9, \qquad 9^2 \equiv 1 \pmod{10}$$

$9^{8^{7^6}}$ is an even power of $9$ (*soda potenca*): $8^{7^6} = 2 \cdot k$ for a suitably chosen $k \in \mathbb{N}$. So

$$9^{8^{7^6}} \equiv 9^{2k} \equiv (9^2)^k \equiv 1 \pmod{10},$$

and the last digit is $1$.

**Example:** the remainder of $9^{8^{7^6}}$ when divided by $11$. We work from the top of the tower down.

1. What are the remainders of powers of $9$ modulo $11$?
$$9^0 \equiv 1, \quad 9^1 \equiv 9 \equiv -2, \quad 9^2 \equiv 4, \quad 9^3 \equiv -8 \equiv 3, \quad 9^4 \equiv 5, \quad 9^5 \equiv 1 \pmod{11}$$
They repeat with period $5$ (*se ponavljajo s periodo 5*), so we need $8^{7^6} \bmod 5$.
2. What are the remainders of powers of $8$ modulo $5$?
$$8^0 \equiv 1, \quad 8^1 \equiv 3, \quad 8^2 \equiv 4, \quad 8^3 \equiv 2, \quad 8^4 \equiv 1 \pmod 5$$
They repeat with period $4$, so we need $7^6 \bmod 4$.
3. What are the remainders of powers of $7$ modulo $4$?
$$7^0 \equiv 1, \quad 7^1 \equiv 3, \quad 7^2 \equiv 1 \pmod 4, \qquad 7^6 = 7^2 \cdot 7^2 \cdot 7^2 \equiv 1 \cdot 1 \cdot 1 = 1 \pmod 4$$

Now back up the tower:

$$
\begin{aligned}
\exists k:\ 7^6 &= 4k + 1 \\
8^{7^6} &\equiv 8^{4k+1} \equiv (8^4)^k \cdot 8^1 \equiv 1^k \cdot 3 \equiv 3 \pmod 5 \\
\exists \ell:\ 8^{7^6} &= 5\ell + 3 \\
9^{8^{7^6}} &\equiv 9^{5\ell + 3} \equiv (9^5)^\ell \cdot 9^3 \equiv 1^\ell \cdot 3 \equiv 3 \pmod{11}
\end{aligned}
$$

**Example:** what remainders do the powers of $8$ give modulo $12$?

$$8^0 \equiv 1, \quad 8^1 \equiv 8, \quad 8^2 \equiv 4, \quad 8^3 \equiv 8, \quad 8^4 \equiv 4 \pmod{12}$$

We never get back to $1$ (*nikoli ne pridemo več do 1*). If $8^k \equiv 1 \pmod{12}$ for some $k \ge 1$, then we could write

$$8 \cdot 8^{k-1} + 12 \cdot y = 1, \qquad \text{i.e.} \qquad 8 \cdot x + 12 \cdot y = 1,$$

and this [[Linear Diophantine Equation|LDE]] would have a solution. (The notebook writes *ima rešitev*; correct is: it has **no** solution, because $\gcd(8, 12) = 4 \nmid 1$ — solvability of LDE, [[2026-11-30 - Divisibility, Euclidean Algorithm, Diophantine Equations and Prime Numbers - 9|lecture 9]]; textbook, Izrek 7.6. So no power of $8$ is $\equiv 1 \pmod{12}$.)

### Euler's theorem (*Eulerjev izrek*)

> [!theorem] Euler's theorem
> Let $a \in \mathbb{Z}$, $m \in \mathbb{N}$, $m \ge 2$, and $a \perp m$. Then
> $$a^{\varphi(m)} \equiv 1 \pmod m.$$

**Proof.** Let $J = \{a_1, a_2, \dots, a_{\varphi(m)}\}$ be the set of numbers between $1$ and $m$ that are coprime to $m$. These are the remainders when dividing by $m$ that are coprime to $m$. Define

$$\Phi : J \to J, \qquad x \mapsto a \cdot x \bmod m, \qquad a_1 \mapsto a \cdot a_1 \bmod m, \quad a_2 \mapsto a \cdot a_2 \bmod m, \ \dots$$

Do we land in this set again (*ali znova padem v to množico*)?

1. **Is $\Phi$ well defined** (*dobro definirana*), i.e. $\Phi(x) \in J$ when $x \in J$?
   - For $x \in J$: $0 \le a \cdot x \bmod m < m$, because it is a remainder when dividing by $m$.
   - We still have to show that it is coprime to $m$: $\gcd(a \cdot x \bmod m,\ m) = \gcd(a \cdot x,\ m)$.
   - Because $a \perp m$ and $x \perp m$, also $a \cdot x \perp m$.
2. **$\Phi$ is injective and surjective** (Dirichlet). Look at $\Phi(a_i)$ and $\Phi(a_j)$, with $a_i \ge a_j$. If $\Phi(a_i) = \Phi(a_j)$, then
   $$a \cdot a_i \bmod m = a \cdot a_j \bmod m, \qquad m \mid (a \cdot a_i - a \cdot a_j), \qquad m \mid a\,(a_i - a_j) \;\Rightarrow\; m \mid (a_i - a_j) \;\Rightarrow\; a_i = a_j.$$
   (Textbook, p. 146: the factor $a$ is coprime to $m$, so it can be cancelled, and $a_i \equiv a_j \pmod m$ is only possible when $a_i = a_j$. Textbook, p. 147: by Izrek 6.1 the injective map is also surjective and bijective.) The notebook draws $\Phi$ as arrows from $J$ to $J$:

   ![[Discrete structures 10 Euler theorem bijection.svg]]

Therefore the product of all elements of $J$ equals the product of all their images:

$$1 \cdot a_1 \cdot a_2 \cdots a_{\varphi(m)} \equiv a a_1 \cdot a a_2 \cdots a a_{\varphi(m)} \pmod m$$

All $a_i$ are coprime to $m$, so we cancel them (*tuji $m$, krajšamo*):

$$1 \equiv a^{\varphi(m)} \pmod m. \qquad \blacksquare$$

**Examples:**

$$9^{\varphi(11)} \equiv 1 \pmod{11}, \text{ i.e. } 9^{10} \equiv 1 \pmod{11}; \qquad 8^{\varphi(5)} \equiv 1 \pmod 5, \text{ i.e. } 8^4 \equiv 1 \pmod 5$$

Euler's theorem is a shortcut to a period (*bližnjica do periode*), but not necessarily the smallest one. It does not determine the basic period (*ne določa osnovne periode*).

### Fermat's little theorem (*mali Fermatov izrek*)

> [!theorem] Fermat's little theorem
> Let $p$ be a prime and $a \perp p$. Then
> $$a^{p-1} \equiv 1 \pmod p.$$
> For all $a \in \mathbb{Z}$:
> $$a^p \equiv a \pmod p.$$

(Textbook, Izrek 7.18, p. 147: Fermat's little theorem is a consequence of Euler's theorem, since $\varphi(p) = p - 1$.)

From $a^p \equiv a \pmod p$ we multiply repeatedly by $a^{p-1}$ ($/ \cdot a^{p-1}$). We rewrite $a^p$ as $a^{(p-1)+1}$, and then

$$a^{2(p-1)+1} \equiv a^{(p-1)+1}, \qquad a^{3(p-1)+1} \equiv a^{2(p-1)+1}, \qquad \dots$$

By induction, for every $\ell$:

$$a^{\ell(p-1)+1} \equiv a \pmod p.$$

### RSA cryptosystem (*RSA kriptosistem*): the basis

> [!theorem] Claim
> Let $p$ and $q$ be distinct primes. Then
> $$a \equiv b \pmod p \text{ and } a \equiv b \pmod q \iff a \equiv b \pmod{pq}.$$

**Proof.**

- ($\Leftarrow$) If $a \equiv b \pmod{p \cdot q}$, i.e. $pq \mid a - b$, then $p \mid a - b$ and $q \mid a - b$.
- ($\Rightarrow$) Assume $p \mid a - b$ and $q \mid a - b$. There is $k$ with $a - b = p \cdot k$. Then $q \mid p \cdot k$, and because $p \perp q$, $q \mid k$. So $k = \ell \cdot q$, and $a - b = p \cdot q \cdot \ell$. $\blacksquare$

> [!theorem] Claim
> Let $p$ and $q$ be distinct primes. Then
> $$a^{k \cdot \varphi(pq) + 1} = a^{k(p-1)(q-1)+1} \equiv a \pmod{pq}.$$

### RSA: public and private keys

RSA works on the principle of public and private keys (*javnih in privatnih ključev*):

| | person A | person B | |
|---|---|---|---|
| private keys (*privatni*) | $P_A$ | $P_B$ | kept to yourself (*hraniti pri sebi*) |
| public keys (*javni*) | $J_A$ | $J_B$ | visible to everyone (*v pogled vsem*) |

**Communication between A and B** (*komunikacija*), message $x$, A → B:

$$x,\ J_B(x) \xrightarrow{\ !\ } J_B(x),\ P_B(J_B(x)) = x$$

How does Borut (B) know who sent him the message? A first applies her own private key:

$$x,\ P_A(x),\ J_B(P_A(x)) \xrightarrow{\ !\ } J_B(P_A(x)),\ P_B(J_B(P_A(x))) = P_A(x),\ J_A(P_A(x)) = x$$

**What must hold** (*veljati mora*):

1. $P_A$ and $J_A$, and $P_B$ and $J_B$, are inverse maps (*inverzni preslikavi*).
2. If we know $J_A$, we cannot compute $P_A$ from it.

### Why RSA works

The system works because it is hard to factor natural numbers into prime factors (*težko razcepiti naravna števila na prafaktorje*).

- **Polynomial vs. exponential** (*polinomski vs. eksponentni*). Running time is measured in the size of the input: the number of bits needed to write it down (*št. bitov za zapis*). How many bits for $N$? The size of $N$ is $\log(N)$, written $|n| = \log n$. Factorisation does not run in polynomial time (*ne teče v polinomskem času*) in this size.
- Numbers that are a product of two large primes (*dve veliki praštevili zmnožim*) are hard to factor. Such a number is a **semiprime** (*polpraštevilo*). (The notebook writes *pseudopraštevila*, but a pseudoprime is a composite number that passes the Fermat test — [Wikipedia: Semiprime](https://en.wikipedia.org/wiki/Semiprime), [Pseudoprime](https://en.wikipedia.org/wiki/Pseudoprime).)

**Keys.** In

$$e \cdot d = 1 + k \cdot \varphi$$

$d$ and $\varphi$ are given (*podatek*), and we look for $e$ (and $k$) (*iščem*). The equation

$$d \cdot e + (-\varphi) \cdot k = 1$$

is solvable (*je rešljiva*), because $d \perp \varphi$. After that, we must get rid of $\varphi$ (*$\varphi$ bi se morali znebiti*), so that nobody can reach the private key (*da noben ne more do priv. ključa*). Then

$$x^{d \cdot e} = x^{\varphi(n) \cdot k + 1}$$

**Key sizes:**

- 2048-bit keys are currently enough (600 digits, *600-mestno*).
- They need primes with about 300 digits; about every 700th such number is a prime (*vsako 700 je praštevilo*).
- 4096-bit keys would be safer for the more distant future (*za daljšo prihodnost varnejše*).

### Fermat primality test (*Fermatov praštevilski test*)

How do we get primes (*kako dobimo praštevila*)? There are tests that claim with 100% probability (*z 100% verjetnostjo*) that a number is …; the sentence is left unfinished in the notebook.

Fermat primality test: choose a random $a$ with $1 < a < p$ and decide whether

$$a^{p-1} \equiv 1 \pmod p.$$

- **NO** → $p$ is not a prime. This is certainly correct (*je gotovo pravilno*).
- **YES** → we cannot say anything yet (*ne moremo še ničesar reči*).

Monte Carlo, Las Vegas algorithms (*algoritmi*). The lecture notebook calls the Fermat test a probabilistic test of the Monte Carlo type.

The notebook ends with: Randall Munroe — "The magic words are squeamish ossifrage".

### RSA example notebook (`rsa_zgled.ipynb`)

The lecture's Python notebook builds RSA keys with `sympy`:

1. Take two primes of comparable size (`p = prime(1000000000)`, `q = prime(800000000)`) and their product `n = p*q`.
2. Since the factorisation is known, Euler's function is easy: `phi = (p-1)*(q-1)`. `sympy`'s `ecm(n)` and `totient(n)` can also find it, because this `n` is small. The notebook notes that keys like this are therefore not safe at all.
3. Choose a random `d` coprime to `phi`. The pair `(n, d)` is Borut's private key.
4. Solve $e d = 1 + k\varphi$, i.e. $e \cdot d \equiv 1 \pmod{\varphi}$: `e = pow(d, -1, phi)` (the inverse of `d` for multiplication modulo `phi`). The pair `(n, e)` is Borut's public key. Then `phi` must be thrown away.
5. Ančka locks a message smaller than `n` with the public key: `pow(sporocilo, e, n)`. Borut unlocks it with the private key: `pow(zaklenjenosporocilo, d, n)`, and gets the original message back.

The notebook also has:
- `fermat_test(n, k)`, which tries `k` random bases and answers "composite" (certain) or "probably prime";
- a remark that the Miller–Rabin test is better, and that the AKS algorithm decides primality in polynomial time but is too slow in practice;
- the **discrete logarithm problem** (*problem diskretnega logaritma*): $k = \log_a b \pmod n$ if $a^k \equiv b \pmod n$. It is also hard to compute in general.

## Questions

- [ ] Why is the period from Euler's theorem not always the smallest one (powers of $9$ mod $11$ have period $5$, but $\varphi(11) = 10$)? Is the smallest period always a divisor of $\varphi(m)$?
- [ ] What do the tests "with 100% probability" claim? The sentence is unfinished in the notebook.
- [ ] How do Las Vegas algorithms differ from Monte Carlo algorithms?
- [ ] What is "the magic words are squeamish ossifrage" about?

## Connections

- Course: [[Discrete structures]]
- Previous lecture: [[2026-11-30 - Divisibility, Euclidean Algorithm, Diophantine Equations and Prime Numbers - 9]]: coprime numbers, $a \mid bc$ and $a \perp b \Rightarrow a \mid c$, solvability of LDE, prime factorisation
- [[Euler's Totient Function]], [[Congruence]], [[Euler's Theorem]], [[Fermat's Little Theorem]], [[RSA]], [[Public-key Cryptography]], [[Fermat Primality Test]]
- [[Coprime Integers]], [[Prime Number]], [[Fundamental Theorem of Arithmetic]], [[Linear Diophantine Equation]], [[Euclidean Algorithm]]: computing $e$ from $d$
- [[Equivalence Relation]]: congruence modulo $m$ ([[2026-11-16 - Graph of a Relation, Operations, Closures and Equivalence Relations - 7|lecture 7]])
- [[Pigeonhole Principle]]: an injective $\Phi : J \to J$ is surjective (proof of Euler's theorem)
- [[Mathematical Induction]]: $a^{\ell(p-1)+1} \equiv a \pmod p$
- Exercises: [[Sources/discrete_structures/photoNotes/vaje/vaje 10.pdf|vaje 10]]

## Sources

- Handwritten notes: [[Sources/discrete_structures/photoNotes/lectures/lecture10/lecture 10.pdf|lecture 10]]
- Lecture notebook: [[Sources/discrete_structures/photoNotes/lectures/lecture10/rsa_zgled.ipynb|rsa_zgled.ipynb]] (RSA keys, Fermat test, discrete logarithm)
- G. Fijavž, *Diskretne strukture* (FRI, 2015): 7.5 Euler's function (Trditev 7.13–7.15, Izrek 7.16, pp. 142–144; the same examples $\varphi(720) = 192$), 7.6 Modular arithmetic (congruences and cancelling, pp. 145–146; Euler's theorem, Izrek 7.17, pp. 146–147; Fermat's little theorem, Izrek 7.18, p. 147). [[Sources/discrete_structures/ds.pdf#page=142|ds.pdf]]
