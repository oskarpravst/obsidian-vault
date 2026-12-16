---
type: "[[Lectures]]"
course: "[[Discrete structures]]"
date: 2026-12-14
week: "11"
---

# 2026-12-14 - Permutations, Cycles, Powers and Parity

## Main Idea

A [[Permutation|permutation]] (*permutacija*) answers the question in what order we can arrange some objects (*v kakšnem vrstnem redu lahko razvrstimo neke objekte*). Formally it is a [[Bijective Function|bijective map]] $f : A \to A$. The lecture goes through the topic in five steps, all on the same example permutations $\pi$ and $\psi$:

1. **Tabular notation, product and inverse.** Permutations are multiplied with the relational product (*relacijski produkt*), which reads from left to right. The product is not commutative.
2. **Disjoint cycles** (*disjunktni cikli*). The graph of a permutation splits into cycles. This gives the cycle notation and the **cyclic structure** (*ciklična struktura*).
3. **Powers** (*potenciranje*). Disjoint cycles commute, so each cycle is raised to the power separately. A single cycle of length $n$ satisfies $\alpha^k = \alpha^{k \bmod n}$, and $\alpha^k$ splits into $\gcd(n, k)$ cycles of length $\frac{n}{\gcd(n, k)}$.
4. **Order** (*red*): the smallest $k > 0$ with $\pi^k = \mathrm{id}$, which is the [[Least Common Multiple|least common multiple]] of the cycle lengths.
5. **Transpositions and parity.** Every permutation is a product of [[Transposition|transpositions]] (*transpozicije*). The number of factors is not unique, but its parity is: a permutation is **even** or **odd**, and its parity equals the parity of the number of **inversions** (*inverzije*).

## Notes

### Permutations (*permutacije*)

$A$ is an arbitrary set (*poljubna množica*). A **permutation on $A$** is every bijective map $f : A \to A$.

A **permutation of order $n$** (*permutacija reda $n$*) is a permutation on $\{1, 2, \dots, n\}$. The [[Composition of Functions|composition]] (*kompozitum*) of two bijective maps is again a bijective map.

The **symmetric group of order $n$** (*simetrična grupa reda $n$*), $S_n$, is the set of all permutations of order $n$.

A permutation of order 6:

$$\begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 \\ 2 & 3 & 4 & 1 & 5 & 6 \end{pmatrix}$$

The last two columns ($5 \mapsto 5$, $6 \mapsto 6$) are only **padding**. This is why

$$S_1 \subseteq S_2 \subseteq S_3 \subseteq \dots$$

We get from $S_n$ to $S_{n+1}$ by adding columns (*dodajamo stolpce*).

### Product of permutations (*produkt permutacij*)

The product of permutations is the **relational product** ([[Composition of Relations|relacijski produkt]]), because it is more natural to read (*bolj naravno brati*). The two example permutations in **tabular notation** (*tabelarični zapis*) are:

$$
\pi = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 \\ 2 & 3 & 4 & 1 & 7 & 6 & 5 \end{pmatrix}, \qquad
\psi = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 \\ 7 & 5 & 4 & 2 & 3 & 1 & 6 \end{pmatrix}
$$

$\pi * \psi$ is read **from left to right** (*tukaj iz leve proti desni*): first $\pi$, then $\psi$. For example, $1 \xrightarrow{\pi} 2 \xrightarrow{\psi} 5$. If $*$ were the composition of functions, we would read it from right to left (*če tukaj kompozitum: iz desne proti levi*).

$$
\pi * \psi = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 \\ 5 & 4 & 2 & 7 & 6 & 1 & 3 \end{pmatrix}, \qquad
\psi * \pi = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 \\ 5 & 7 & 1 & 3 & 4 & 2 & 6 \end{pmatrix}
$$

So the two products differ: the product of permutations is **not commutative** (*torej nista komutativni*).

### Inverse permutation (*inverzna preslikava*)

$$
\pi^{-1} = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 \\ 4 & 1 & 2 & 3 & 7 & 6 & 5 \end{pmatrix}, \qquad
\psi^{-1} = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 \\ 6 & 4 & 5 & 3 & 2 & 7 & 1 \end{pmatrix}
$$

$$
\pi * \pi^{-1} = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 \\ 1 & 2 & 3 & 4 & 5 & 6 & 7 \end{pmatrix} = \mathrm{id}
$$

There is only one identity (*id je ena sama*): it belongs to every $S_n$.

### Notation with disjoint cycles (*zapis permutacije z disjunktnimi cikli*)

Draw the graph of the permutation, as for any [[Relation|relation]]:

![[Discrete structures 11 graph of pi.svg]]

![[Discrete structures 11 graph of psi.svg]]

Exactly one arrow leaves each point (*iz vsake točke natanko 1 puščica*). The graph therefore splits into cycles, and these are the **disjoint cycles**:

$$\pi = (1\,2\,3\,4)(5\,7)(6), \qquad \psi = (1\,7\,6)(2\,5\,3\,4)$$

The notation is **not uniquely determined** (*ni enolično določen*). Equivalent notations (*enakovreden zapis*):

$$\pi = (3\,4\,1\,2)(7\,5)(6) = (5\,7)(2\,3\,4\,1), \qquad \psi = (2\,5\,3\,4)(6\,1\,7)$$

Products in cycle notation:

$$\pi * \psi = (1\,2\,3\,4)(5\,7) * (1\,7\,6)(2\,5\,3\,4) = (1\,5\,6)(2\,4\,7\,3)$$

$$\psi * \pi = (1\,7\,6)(2\,5\,3\,4) * (1\,2\,3\,4)(5\,7) = (1\,5\,4\,3)(2\,7\,6) = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 \\ 5 & 7 & 1 & 3 & 4 & 2 & 6 \end{pmatrix}$$

**Inverse permutation:** read $\pi$ backwards (*$\pi$ preberemo nazaj*):

$$\pi^{-1} = (6)(7\,5)(4\,3\,2\,1) = (1\,4\,3\,2)(5\,7)$$

### Cyclic structure (*ciklična struktura permutacije*)

- $\pi$ is the product of a 4-cycle, a 2-cycle and a 1-cycle (*$\pi$ je produkt 4 cikla, 2 cikla, 1 cikla*).
- $\psi$ is the product of a 3-cycle and a 4-cycle.

The cyclic structure lists the cycle lengths:

$$\text{cyclic structure of } \pi = [1, 2, 4], \qquad \text{cyclic structure of } \psi = [3, 4]$$

A **1-cycle** is a **fixed point** of the permutation (*fiksna točka permutacije*). A **2-cycle** is called a **transposition** (*2-ciklu rečemo transpozicija*).

### Powers of permutations (*potenciranje permutacij*)

Goal: compute $\pi^{2027}$ and $\psi^{2027}$.

For two disjoint cycles, the order does not matter (*disjunktna cikla — vseeno vrstni red*). The notebook adds that this affects the solvability of equations related to this equation (*vpliva na rešljivost enačb v zvezi s to enačbo, kot predznak*).

Disjoint cycles behave like multiplication (*kot množenje*), so they can be reordered:

$$
\begin{aligned}
\pi &= (1\,2\,3\,4)(5\,7) \\
\pi^2 &= (1\,2\,3\,4) * (5\,7) * (1\,2\,3\,4) * (5\,7) \\
&= (1\,2\,3\,4) * (1\,2\,3\,4) * (5\,7) * (5\,7) \\
&= (1\,2\,3\,4)^2 (5\,7)^2 \\
\pi^3 &= (1\,2\,3\,4)^3 (5\,7)^3
\end{aligned}
$$

To raise a permutation to a power, it is enough to know the powers of its cycles (*za potenciranje je dovolj poznati potence njenih ciklov*).

#### Powers of a 5-cycle

$$
\begin{aligned}
\alpha &= (1\,2\,3\,4\,5) \\
\alpha^0 &= \mathrm{id} \\
\alpha^1 &= (1\,2\,3\,4\,5) \\
\alpha^2 &= (1\,2\,3\,4\,5) * (1\,2\,3\,4\,5) = (1\,3\,5\,2\,4) \\
\alpha^3 &= (1\,2\,3\,4\,5) * (1\,3\,5\,2\,4) = (1\,4\,2\,5\,3) \\
\alpha^4 &= (1\,2\,3\,4\,5) * (1\,4\,2\,5\,3) = (1\,5\,4\,3\,2) \\
\alpha^5 &= (1\,2\,3\,4\,5) * (1\,5\,4\,3\,2) = (1)(2)(3)(4)(5) = \mathrm{id} \\
\alpha^6 &= \alpha * \alpha^5 = \alpha * \mathrm{id} = \alpha
\end{aligned}
$$

$$\alpha^n = \alpha^{n \bmod 5}$$

#### Powers of a 6-cycle

$$
\begin{aligned}
\beta &= (1\,2\,3\,4\,5\,6) \\
\beta^0 &= \mathrm{id} \\
\beta^1 &= (1\,2\,3\,4\,5\,6) \\
\beta^2 &= (1\,2\,3\,4\,5\,6) * (1\,2\,3\,4\,5\,6) = (1\,3\,5)(2\,4\,6) \\
\beta^3 &= (1\,2\,3\,4\,5\,6) * (1\,3\,5)(2\,4\,6) = (1\,4)(2\,5)(3\,6) \\
\beta^4 &= (1\,2\,3\,4\,5\,6) * (1\,4)(2\,5)(3\,6) = (1\,5\,3)(2\,6\,4) \\
\beta^5 &= (1\,2\,3\,4\,5\,6) * (1\,5\,3)(2\,6\,4) = (1\,6\,5\,4\,3\,2) \\
\beta^6 &= (1\,2\,3\,4\,5\,6) * (1\,6\,5\,4\,3\,2) = (1)(2)(3)(4)(5)(6) = \mathrm{id} \\
\beta^8 &= \beta^2 * \mathrm{id} = \beta^2
\end{aligned}
$$

$$\beta^n = \beta^{n \bmod 6}$$

where $6$ is the length of the cycle $\beta$ (*dolžina cikla $\beta$*).

How the cyclic structure changes with the powers $\beta^1, \dots, \beta^6$ and $\alpha^1, \dots, \alpha^5$:

$$
\begin{aligned}
\beta &: [6] \to [3, 3] \to [2, 2, 2] \to [3, 3] \to [6] \to [1, 1, 1, 1, 1, 1] \\
\alpha &: [5] \to [5] \to [5] \to [5] \to [1, 1, 1, 1, 1]
\end{aligned}
$$

The difference: $5$ is a prime ($5 \cdot 1$ or $1 \cdot 5$), while $6$ can be written as $2 \cdot 3$, $3 \cdot 2$, $1 \cdot 6$ or $6 \cdot 1$.

![[Discrete structures 11 graph of alpha.svg]]

![[Discrete structures 11 graph of beta.svg]]

The inverse is also a power:

$$\alpha^{-1} = (5\,4\,3\,2\,1) = \alpha^4, \qquad \beta^{-1} = (6\,5\,4\,3\,2\,1) = \beta^5$$

When a power of a cycle splits, the resulting cycles are all of the same length (*razpadli produkti bodo vsi iste dolžine*). For example, a power of a 6-cycle never has the structure $[2, 4]$: $[6] \not\to [2, 4]$.

> [!theorem] Claim (*trditev*)
> Let $\alpha$ be a permutation consisting of one cycle of length $n$. The permutation $\alpha^k$ consists of $\gcd(n, k)$ disjoint cycles, all of length $\dfrac{n}{\gcd(n, k)}$.

**Corollary** (*posledica*):

$$\alpha^n = \mathrm{id}, \qquad \alpha^{-1} = \alpha^{n-1}$$

#### Powers of any permutation

> [!theorem] Theorem (*izrek*)
> If $\pi = \alpha_1 * \alpha_2 * \dots * \alpha_m$ (written with disjoint cycles), then
> $$\pi^k = \alpha_1^k * \alpha_2^k * \dots * \alpha_m^k$$

Each cycle is raised to the power separately (*vsakega od ciklov potenciramo posebej*):

$$
\begin{aligned}
\pi^{2027} &= (1\,2\,3\,4)^{2027} * (5\,7)^{2027} * (6)^{2027} \\
&= (1\,2\,3\,4)^{2027 \bmod 4} * (5\,7)^{2027 \bmod 2} * (6)^{2027 \bmod 1} \\
&= (1\,2\,3\,4)^3 * (5\,7)^1 \\
&= (1\,4\,3\,2)(5\,7)
\end{aligned}
$$

The factor $(6)^{2027 \bmod 1}$ is the identity and drops out (*id, odpade*).

$$
\begin{aligned}
\psi^{2027} &= (1\,7\,6)^{2027} (2\,5\,3\,4)^{2027} \\
&= (1\,7\,6)^2 (2\,5\,3\,4)^3 \\
&= (1\,6\,7)(2\,4\,3\,5)
\end{aligned}
$$

### Order of a permutation (*red permutacije*)

The **order** of a permutation is the smallest positive number $k$ for which $\pi^k = \mathrm{id}$.

Let $\pi = \alpha_1 * \alpha_2 * \dots * \alpha_m$, where $\alpha_i$ are the disjoint cycles of $\pi$. Then

$$\pi^k = \alpha_1^k * \alpha_2^k * \dots * \alpha_m^k \overset{?}{=} \mathrm{id}$$

For this, all $\alpha_i^k$ must be $\mathrm{id}$ (*vsi $\alpha_i^k$ morajo biti id*). So $k$ is a common multiple of the lengths of the cycles $\alpha_1, \alpha_2, \dots, \alpha_m$ (*skupni večkratnik dolžin ciklov*). The order is the smallest such exponent (*red: najmanjši eksponent za id*).

### Writing a permutation with transpositions (*zapis permutacije s transpozicijami*)

Every permutation in $S_n$, $n \ge 2$, can be written as a **product of transpositions**. Transpositions are the basic building blocks of permutations (*osnovni gradniki za gradnjo permutacij*), but they are not necessarily disjoint (*ne bodo nujno disjunktni*).

**Example** (*zgled*): an $n$-cycle needs $n - 1$ transpositions:

$$
\begin{aligned}
\alpha &= (1\,2\,3\,4\,5) = (1\,2)(1\,3)(1\,4)(1\,5) \\
\beta &= (1\,2\,3\,4\,5\,6) = (1\,2)(1\,3)(1\,4)(1\,5)(1\,6) \\
\gamma &= (3\,7\,2\,4\,1\,8\,9\,6) = (3\,7)(3\,2)(3\,4)(3\,1)(3\,8)(3\,9)(3\,6)
\end{aligned}
$$

This is the **recipe** (*recept*): pair the first element of the cycle with every other element, in order. Check for $\gamma$: $4 \to 3 \to 1$ ✓ (the transposition $(3\,4)$ sends $4$ to $3$, and then $(3\,1)$ sends $3$ to $1$, just as in the cycle, where $4$ is followed by $1$).

The notation of a cycle is not unique (*zapis cikla ni enoličen*), so the recipe can start at any element:

$$\beta = (4\,5\,6\,1\,2\,3) = (4\,5)(4\,6)(4\,1)(4\,2)(4\,3)$$

The example permutations:

$$
\begin{aligned}
\pi &= (1\,2\,3\,4)(5\,7)(6) = (1\,2)(1\,3)(1\,4)(5\,7) \\
\psi &= (1\,7\,6)(2\,5\,3\,4) = (1\,7)(1\,6)(2\,5)(2\,3)(2\,4)
\end{aligned}
$$

The product of transpositions is not unique either. For example, the identity:

$$\mathrm{id} = (1\,2)(1\,2) = (1\,3)(1\,3) = (1\,2)(1\,2)(1\,3)(1\,3) = (1\,2)(1\,3)(1\,3)(1\,2)$$

> [!theorem] Theorem on the parity of permutations (*izrek o parnosti permutacij*)
> If $\pi$ can be written as a product of $m$ transpositions and also as a product of $n$ transpositions, then
> $$m \equiv n \pmod 2$$

### Parity of permutations (*parnost permutacij*)

- **Even** (*soda*): a product of an even number of transpositions.
- **Odd** (*liha*): a product of an odd number of transpositions.
- No permutation is both even and odd (*ni soda in liha hkrati*).

**Inversions.** Take again

$$\pi = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 \\ 2 & 3 & 4 & 1 & 7 & 6 & 5 \end{pmatrix}$$

The numbers $1$ and $2$ are **in inversion** (*v inverziji*): in the bottom row, the larger number $2$ stands to the left of the smaller number $1$. All pairs in inversion in $\pi$:

$$\{1, 2\}, \ \{1, 3\}, \ \{1, 4\}, \ \{5, 6\}, \ \{5, 7\}, \ \{6, 7\}$$

The number of inversions is a property of the permutation itself (*lastnost permutacije*). Unlike the number of transpositions, it is uniquely determined.

**The parity of a permutation equals the parity of its number of inversions** (*parnost permutacije je enaka parnosti števila inverzij*). For $\pi$: 6 inversions, and $\pi = (1\,2)(1\,3)(1\,4)(5\,7)$ uses 4 transpositions, so both are even.

Idea of the proof:

1. $\mathrm{id}$ is an even permutation with 0 inversions (*id — soda permutacija, 0 inverzij*).
2. Build $\pi$ from the identity, one transposition at a time:
   $$\pi = \mathrm{id} * \tau_1 * \tau_2 * \tau_3 * \dots * \tau_{k-1} * \tau_k$$
   where $\tau_i$ are transpositions.

**Example** (*zgled*): multiplying by a transposition from the right swaps two numbers in the bottom row:

$$
\begin{pmatrix} 1 & 2 & \cdots & & & & & & n \\ & & 7 & 4 & 3 & 1 & 9 & 11 & \end{pmatrix} * (7\,11)
= \begin{pmatrix} 1 & 2 & \cdots & & & & & & n \\ & & 11 & 4 & 3 & 1 & 9 & 7 & \end{pmatrix}
$$

Only $7$ and $11$ swap places (*samo 7 in 11 se zamenjata*). The swap can be done step by step by swapping neighbours. First $11$ moves left past $9, 1, 3, 4, 7$:

$$(11\,9)(11\,1)(11\,3)(11\,4)(11\,7)$$

which gives $11\ 7\ 4\ 3\ 1\ 9$. Then $7$ moves right past $4, 3, 1, 9$:

$$(7\,4)(7\,3)(7\,1)(7\,9)$$

which gives $11\ 4\ 3\ 1\ 9\ 7$. That is $5 + 4 = 9$ neighbour swaps, an **odd** number (*liho*).

## Questions

- [ ] What does the notebook mean by "this affects the solvability of equations related to this equation, like a sign" (*vpliva na rešljivost enačb v zvezi s to enačbo, kot predznak*) after "for disjoint cycles the order does not matter"?
- [ ] How does the proof of the claim on $\alpha^k$ show that all cycles of $\alpha^k$ have the same length $\frac{n}{\gcd(n, k)}$?
- [ ] Why does the parity of the number of inversions decide the parity of the permutation, i.e. how does the proof finish after $\pi = \mathrm{id} * \tau_1 * \dots * \tau_k$?

## Connections

- Course: [[Discrete structures]]
- Previous lecture: [[2026-12-07 - Euler's Function, Congruences, Euler's Theorem and RSA - 10]]: computing large powers modulo $m$, here $\alpha^{2027} = \alpha^{2027 \bmod n}$
- [[2026-11-23 - Partial Orders, Functions and Cardinality of Sets - 8]]: [[Bijective Function|bijective functions]], [[Composition of Functions|composition]]
- [[2026-11-16 - Graph of a Relation, Operations, Closures and Equivalence Relations - 7]]: [[Composition of Relations|relational product]], [[Inverse Relation|inverse relation]], graph of a relation
- [[2026-11-30 - Divisibility, Euclidean Algorithm, Diophantine Equations and Prime Numbers - 9]]: [[Greatest Common Divisor|gcd]] and [[Least Common Multiple|lcm]], used for powers and the order of a permutation
- [[Permutation]], [[Symmetric Group]], [[Cycle Notation]], [[Transposition]], [[Parity of a Permutation]], [[Inversion]]
- Exercises: [[Sources/discrete_structures/photoNotes/vaje/vaje11.pdf|vaje 11]]

## Sources

- Handwritten notes: [[Sources/discrete_structures/photoNotes/lectures/lecture11/lecture 11.pdf|lecture 11]]
- G. Fijavž, *Diskretne strukture* (FRI, 2015), chapter 8 *Permutacije*. [[Sources/discrete_structures/ds.pdf#page=155|ds.pdf]]
  - pp. 155–158: definition, $S_n$, the relational product, the inverse, Izrek 8.1
  - pp. 158–160: disjoint cycles, cyclic structure, fixed points, transpositions
  - pp. 161–165: powers; Trditev 8.2 (disjoint cycles commute), Trditev 8.3 ($\varphi^k = \alpha_1^k * \dots * \alpha_\ell^k$), Trditev 8.4 ($\gcd(n, k)$ cycles of length $n / \gcd(n, k)$), Trditev 8.5 ($\alpha^{-1} = \alpha^{n-1}$), Izrek 8.6
  - p. 165: order, Trditev 8.7 (order = lcm of the cycle lengths)
  - pp. 166–170: transpositions; Izrek 8.8, the recipe (8.7), Izrek 8.9 (parity), inversions, Trditev 8.10 and 8.11
