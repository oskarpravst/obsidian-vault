---
type: "[[Lectures]]"
course: "[[Discrete structures]]"
date: 2026-12-21
week: "12"
---

# 2026-12-21 - Fifteen Puzzle, Permutation Equations, Conjugation and Graphs

## Main Idea

The lecture finishes [[Permutation|permutations]] and starts [[Graph|graphs]]. First an application of the [[Parity of a Permutation|theorem on the parity of permutations]]: in the **15 puzzle** (*igra 15*) a position is a permutation, the goal is the identity and a move is a [[Transposition|transposition]] with the empty field $16$. If the empty field starts and ends bottom right, the number of moves is even, so only even positions can be solved; swapping $14$ and $15$ gives an odd one. Then **equations with permutations**: a linear equation $\alpha * \pi * \beta = \gamma$ is always uniquely solvable, $\pi = \alpha^{-1} * \gamma * \beta^{-1}$. A **power equation** (*potenčna enačba*) $\pi^k = \alpha$ depends on how the [[Cycle Notation|cyclic structure]] of $\alpha$ relates to the exponent $k$: we find all cyclic structures that $k$ maps to that of $\alpha$, then write $\pi$ with undetermined coefficients (*nedoločeni koeficienti*). Two permutations are **conjugate** (*konjugirani*), $\beta = \pi^{-1} * \alpha * \pi$, when they have the same cyclic structure; $\pi$ is read off by writing $\alpha$ above $\beta$. The second part defines a **simple undirected graph** $G = (V, E)$, the [[Degree of a Vertex|degree]] of a vertex, [[Regular Graph|d-regular graphs]], the [[Handshaking Lemma|handshaking lemma]] $\sum \deg(v) = 2m$ (proved by double counting) with two corollaries, and [[Graph Isomorphism|graph isomorphism]], which preserves the number of vertices, edges, degrees, triangles, ….

## Notes

### Theorem on the parity of permutations: the 15 puzzle (*izrek o parnosti permutacij, igra 15*)

**Goal** (*cilj*): by moving the tiles (*s premikanjem ploščic*) we reach the goal position (*dosežemo ciljno pozicijo*):

| | | | |
|---|---|---|---|
| 1 | 2 | 3 | 4 |
| 5 | 6 | 7 | 8 |
| 9 | 10 | 11 | 12 |
| 13 | 14 | 15 | **16** |

**Connection with permutations** (*zveza s permutacijo*): on a small $2 \times 2$ board, the position

| | |
|---|---|
| 2 | 1 |
| 3 | ☐ |

is the permutation

$$\begin{pmatrix} 1 & 2 & 3 & 4 \\ 2 & 1 & 3 & 4 \end{pmatrix}$$

where $4$ is the empty field (*prazno polje*). On the big board $16$ is the empty field, and:

- playing position (*igralna pozicija*) … permutation,
- goal position (*ciljna pozicija*) … $\mathrm{id}$,
- move (*poteza*) … transposition (not every transposition is a move — *ni vsaka transpozicija poteza*: only a swap of $16$ with a neighbouring tile).

**Example:** from the position

| | | | |
|---|---|---|---|
| 1 | 2 | 3 | 4 |
| 5 | 6 | 7 | 8 |
| 9 | **16** | 10 | 12 |
| 13 | 14 | 11 | 15 |

the moves $*(16\ 10)$, $*(16\ 11)$, $*(16\ 15)$ (the empty field moves right, down, right) give the goal position.

In general, if the position $\pi_z$ is solved with the moves $\tau_1, \dots, \tau_k$:

$$\pi_z * \tau_1 * \tau_2 * \tau_3 * \dots * \tau_k = \mathrm{id}$$

$$\pi_z = \mathrm{id} * \tau_1 * \tau_{k-1} * \dots * \tau_2 * \tau_1$$

so $\pi_z$ is a product of transpositions (*produkt transpozicij*).

Assume (*predpostavimo*) the empty field is bottom right (*prazno polje desno spodaj*) at the start and at the end. Count the moves (*št. potez*): the empty field moves left as many times as right, and up as many times as down:

$$\#\text{"left moves"} = \#\text{"right moves"}, \qquad \#\text{"up moves"} = \#\text{"down moves"}$$

So the number of moves is even (*torej je sodo mnogo potez*), and therefore $\pi_z$ is an **even permutation** (*torej je $\pi_z$ soda permutacija*).

Branko Gradišnik (*Igre: volčje in ovčje*): if we swap $14$ and $15$, we get an odd permutation, so you will not be able to solve it (*če zamenjamo 14 in 15, potem je liha permutacija — torej ne boš mogel rešiti*).

### Equations with permutations

$\alpha, \beta, \gamma$ … given permutations (*dane permutacije*), $\pi$ … the unknown permutation (*permutacija neznanka*).

$$\alpha * \pi * \beta = \gamma \quad \Big/ * \beta^{-1} \text{ (from the right — \textit{z desne})}$$

$$\alpha * \pi * \beta * \beta^{-1} = \gamma * \beta^{-1}$$

$$\alpha * \pi = \gamma * \beta^{-1} \quad \Big/ \ \alpha^{-1} * \text{ (from the left — \textit{z leve})}$$

$$\alpha^{-1} * \alpha * \pi = \alpha^{-1} * \gamma * \beta^{-1}$$

$$\mathrm{id} * \pi = \alpha^{-1} * \gamma * \beta^{-1}$$

$$\boxed{\pi = \alpha^{-1} * \gamma * \beta^{-1}}$$

The equation is **uniquely solvable** (*je enolično rešljiva*). The product is not commutative, so $\beta^{-1}$ must go on the right and $\alpha^{-1}$ on the left.

What about (*kaj pa*)

$$\pi^{24} = \alpha^{-1} * \gamma * \beta^{-1}\ ?$$

It depends on the relation between the cyclic structure on the right and the exponent of the power on the left (*odvisno od zveze ciklične strukture na desni in eksponentom potence na levi*). Compare with numbers: in $x^2 = a$ the exponent and the sign (*predznak*) of $a$ decide; for permutations the cyclic structure (*ciklična struktura*) plays the role of the sign.

### Power equation (*potenčna enačba*)

#### Task: $\pi^{2022} = (1\,2)(3\,4)(5\,6\,7\,8\,9)$

$$\pi^k = (1\,2)(3\,4)(5\,6\,7\,8\,9), \qquad k = 2022$$

What can the cyclic structure (c. s.) of $\pi$ be, if some power of it has c. s. $[2, 2, 5]$ (*kakšna je lahko c. s. $\pi$, če naj ima neka potenca c. s. $[2, 2, 5]$*)?

- the $5$-cycle can only come from a $5$-cycle in $\pi$ (*samo iz 5-cikla v $\pi$*),
- the two $2$-cycles come from a $4$-cycle in $\pi$ or from two $2$-cycles in $\pi$ (*iz 4-cikla v $\pi$ ali iz dveh 2-ciklov v $\pi$*).

Two options (*dve možnosti*): $[2, 2, 5]$ or $[4, 5]$.

What happens at concrete values of the exponent $k$ (*kaj se dogaja pri konkretni vrednosti eksponenta $k$*):

| $k$ | possible c. s. of $\pi$ |
|---|---|
| $2022$ | $[2, 2, 5] \xrightarrow{2022} [1, 1, 1, 1, 5]$ ✗, $\ [4, 5] \xrightarrow{2022} [2, 2, 5]$ ✓ |
| $2023$ | $[2, 2, 5]$ ✓, $\ [4, 5]$ ✗ |
| $2024$ | none (*nič*) |
| $2025$ | none |
| $2026$ | $[4, 5]$ |
| $2027$ | $[2, 2, 5]$ |

Notation: $[\text{c. s. } 1] \xrightarrow{k} [\text{c. s. } 2]$ means that a permutation with c. s. $1$ raised to the power $k$ has c. s. $2$.

**Solving** $\pi^{2022} = (1\,2)(3\,4)(5\,6\,7\,8\,9)$ (*rešujem*): I know that the solution $\pi$ (if it exists — *če obstaja*) has c. s. $[4, 5]$. We write it with undetermined letters:

$$
\begin{aligned}
\pi &= (a\,b\,c\,d)(e\,f\,g\,h\,i) \\
\pi^{2022} &= (a\,b\,c\,d)^{2022}(e\,f\,g\,h\,i)^{2022} \\
&= (a\,b\,c\,d)^{2022 \bmod 4}(e\,f\,g\,h\,i)^{2022 \bmod 5} \\
&= (a\,b\,c\,d)^2(e\,f\,g\,h\,i)^2 \\
&= (a\,c)(b\,d)(e\,g\,i\,f\,h) \\
&= (1\,2)(3\,4)(5\,6\,7\,8\,9)
\end{aligned}
$$

Comparing letter by letter: $a = 1, c = 2, b = 3, d = 4$ and $e = 5, g = 6, i = 7, f = 8, h = 9$:

$$\pi = (1\ 3\ 2\ 4\ 5\ 8\ 6\ 9\ 7)$$

#### Task: $\pi^k = (1\,2)(3\,4)(5\,6)(7\,8)(9\,10)(11\,12)$

What about (*kaj pa*) $[2, 2, 2, 2, 2, 2]$? Candidates for the c. s. of $\pi$:

$$[2, 2, 2, 2, 2, 2], \quad [4, 4, 4], \quad [6, 6], \quad [12], \quad [10, 2], \quad [6, 2, 2, 2]$$

These seem fine but are not (*zdi da kul, ampak ne*):

$$[8, 2, 2], \quad [4, 4, 2, 2], \quad [6, 4, 2], \quad [4, 2, 2, 2, 2]$$

because of the problem with two of $2, 4, 8$ (*težava dveh izmed 2, 4, 8*): only one of them can break into cycles of length $2$ (*samo eden lahko razpade na cikle dolžine 2*) at the same exponent.

When (what is the exponent — *kakšen je eksponent*) do cycles of length … break into $2$-cycles (*razpadejo na 2-cikle*)?

| cycle length | exponent $k$ |
|---|---|
| $2$ | odd (*lih*) |
| $4$ | even, but not divisible by $4$ (*sod, a ne deljiv s 4*) |
| $6$ | divisible by $3$, but not by $2$ (and odd — *deljiv s 3, a ne z 2 (in lih)*) |
| $10$ | divisible by $5$ and odd (*deljiv s 5 in lih*) |
| $12$ | divisible by $6$, but not by $12$ (*deljiv s 6, a ne z 12*) |

| $k$ | admissible c. s. of $\pi$ |
|---|---|
| $2022$ | $[4, 4, 4]$ ✓, $[12]$ ✓ |
| $2023$ | $[2, 2, 2, 2, 2, 2]$ ✓ |
| $2024$ | none |
| $2025$ | $[2, 2, 2, 2, 2, 2]$ ✓, $[6, 6]$ ✓, $[10, 2]$ ✓, $[6, 2, 2, 2]$ ✓ |
| $2026$ | $[4, 4, 4]$ ✓ |
| $2027$ | $[2, 2, 2, 2, 2, 2]$ |
| $2028$ | none |

For

$$\pi^{2025} = (1\,2)(3\,4)(5\,6)(7\,8)(9\,10)(11\,12)$$

the solution, if it exists, has c. s. $[2, 2, 2, 2, 2, 2]$ or $[6, 6]$ or $[6, 2, 2, 2]$ or $[10, 2]$ (*rešitev, če obstaja, ima c. s. …*).

For each of these c. s. I can find a solution with undetermined coefficients (*za vsako od teh c. s. lahko določim rešitev z nedoločenimi koeficienti*).

**Solution with c. s. $[6, 2, 2, 2]$** (*iščem rešitev s c. s.*):

$$
\begin{aligned}
\pi &= (a\,b\,c\,d\,e\,f)(g\,h)(i\,j)(k\,l) \\
\pi^{2025} &= (a\,b\,c\,d\,e\,f)^{2025}(g\,h)^{2025}(i\,j)^{2025}(k\,l)^{2025} \\
&= (a\,b\,c\,d\,e\,f)^3(g\,h)^1(i\,j)^1(k\,l)^1 \\
&= (a\,d)(b\,e)(c\,f)(g\,h)(i\,j)(k\,l) \\
&= (1\,2)(3\,4)(5\,6)(7\,8)(9\,10)(11\,12)
\end{aligned}
$$

$$\Rightarrow \quad \pi = (1\,3\,5\,2\,4\,6)(7\,8)(9\,10)(11\,12)$$

**Solution with c. s. $[10, 2]$:**

$$
\begin{aligned}
\pi &= (a\,b\,c\,d\,e\,f\,g\,h\,i\,j)(k\,l) \\
\pi^{2025} &= (a\,b\,c\,d\,e\,f\,g\,h\,i\,j)^{2025}(k\,l)^{2025} \\
&= (a\,b\,c\,d\,e\,f\,g\,h\,i\,j)^5(k\,l)^1 \\
&= (a\,f)(b\,g)(c\,h)(d\,i)(e\,j)(k\,l) \\
&= (1\,2)(3\,4)(5\,6)(7\,8)(9\,10)(11\,12)
\end{aligned}
$$

$$\pi = (1\ 3\ 5\ 7\ 9\ 2\ 4\ 6\ 8\ 10\ 11\ 12)$$

There are more solutions (*večje št. rešitev*): permutations can be written in different ways (*permutacije lahko zapišemo na različne načine*), e.g. a cycle can start at any of its elements and the $2$-cycles can be matched in a different order.

### Conjugate permutations

(The notebook's heading here is *konguruenčna enačba*.)

$\alpha$ and $\beta$ are **conjugate** (*konjugirani*) if there is a permutation $\pi$ such that

$$\beta = \pi^{-1} * \alpha * \pi$$

Say (*recimo*):

$$\alpha = (1\,5)(2)(3\,4\,7\,6), \qquad \beta = (2\,4)(3)(1\,6\,5\,7)$$

We write the cycles of $\alpha$ above the matching cycles of $\beta$ (same lengths):

| $\alpha$ | $(1\ 5)$ | $(2)$ | $(3\ 4\ 7\ 6)$ |
|---|---|---|---|
| $\beta$ | $(2\ 4)$ | $(3)$ | $(1\ 6\ 5\ 7)$ |

and read $\pi$ as "$\alpha$ over $\beta$" (*$\pi = \binom{\alpha}{\beta}$*): every element of $\alpha$ goes to the element below it.

$$\pi = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 \\ 2 & 3 & 1 & 6 & 4 & 7 & 5 \end{pmatrix}$$

Check:

$$\pi^{-1} * \alpha * \pi = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 \\ 3 & 1 & 2 & 5 & 7 & 4 & 6 \end{pmatrix} * (1\,5)(2)(3\,4\,7\,6) * \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 \\ 2 & 3 & 1 & 6 & 4 & 7 & 5 \end{pmatrix}$$

$$= (1\,6\,5\,7)(2\,4)(3) = \beta$$

- Conjugacy is an [[Equivalence Relation|equivalence relation]] in $S_n$ (*konjugiranost je ekvivalenčna relacija v $S_n$*).
- $\alpha$ and $\beta$ are conjugate if they have the same cyclic structure (*$\alpha$ in $\beta$ sta konjugirani, če imata isto ciklično strukturo*).

### What is a graph (*kaj je graf*)

A (simple, undirected — *enostaven, neusmerjen*) **graph** $G$ is an ordered pair

$$G = (V, E)$$

- $V$ (vertices): a non-empty finite set of points (*neprazna končna množica točk, vozlišč*),
- $E$ (edges): a set of edges, each edge a pair of points (*množica povezav, vsaka povezava par točk*; an edge is a set of two different points — *povezava je množica dveh različnih točk*).

**Example** (*zgled*):

$$V = \{u, v, w, x, y\}, \qquad E = \{\{u, v\}, \{u, w\}, \{v, w\}, \{v, x\}\}$$

![[Discrete structures 12 example graph.svg]]

Instead of $e = \{u, v\}$ we rather write (*namesto … raje*) $e = uv$ or $e = vu$. Here $u$ and $v$ are the **endpoints** (*krajišči*) of $e$, and they are **adjacent** (*sosednji*), $u \sim v$. We write $V = V(G)$ and $E = E(G)$.

Other classes of graphs (*drugi razredi grafov*):

- multigraph (*multigraf*),
- pseudograph (*psevdo graf*),
- directed graph (*usmerjen graf*).

We will not allow loops (*zank ne bomo dovolili*). Our graphs are graphs of [[Symmetric Relation|symmetric relations]] without loops (*naši grafi so grafi simetričnih relacij brez zank*).

### Degrees of vertices (*stopnje točk*)

The **degree** of $v \in V(G)$ is the number of edges that have $v$ as an endpoint (*število povezav, ki imajo $v$ za krajišče*). We denote it by $\deg(v)$. It is the same as the number of neighbours (*isto kot št. sosedov*).

In the example:

| vertex | $\deg$ | |
|---|---|---|
| $x$ | $1$ | **leaf** (*list*) |
| $w$ | $2$ | |
| $v$ | $3$ | |
| $u$ | $2$ | |
| $y$ | $0$ | **isolated vertex** (*izolirana točka*) |

### Regular graphs (*regularni grafi*)

$G$ is **$d$-regular** (*$d$-regularen*) if all vertices of $G$ have degree $d$. $3$-regular graphs are called **cubic graphs** (*kubični grafi*).

![[Discrete structures 12 regular graphs.svg]]

In the drawing of the cube the crossing of two edges is a flaw of the drawing (*slabost risbe*): it is not a vertex of the graph (*ni točka grafa*). The notebook draws the $4$-regular graph (octahedron? — *oktaeder?*) twice, in two different ways.

### Handshaking lemma (*izrek, lema o rokovanju*)

> [!theorem] Theorem (handshaking lemma — *lema o rokovanju*)
> Let $G$ be a graph with $n$ vertices and $m$ edges (*$G$ z $n$ točkami in $m$ povezavami*). Then
> $$\sum_{i=1}^{n} \deg(v_i) = 2 \cdot m,$$
> which is even (*sodo*).

Proof idea: **double counting** (*dvojno štetje*). Every edge is counted once at each of its two endpoints:

![[Discrete structures 12 handshake double counting.svg]]

**Corollary** (*posledica*): in every graph there is an even number of vertices of odd degree (*v vsakem grafu je sodo mnogo točk lihe stopnje*).

$$\underbrace{\sum_{\substack{v \in V(G) \\ v \text{ even degree}}} \deg(v)}_{\text{even}} + \underbrace{\sum_{\substack{v \in V(G) \\ v \text{ odd degree}}} \deg(v)}_{\text{even}} = 2m$$

The first sum is even (*soda*), so the second sum is even too. A sum of odd numbers is even only with an even number of terms (*sodo členov*).

The notebook then draws a **"ray"** (*"žarek"*):

![[Discrete structures 12 ray.svg]]

**Corollary** (*posledica*): if $G$ is a $d$-regular graph with $n$ vertices and $m$ edges, then

$$n \cdot d = 2 \cdot m$$

### Graph isomorphism (*izomorfizem grafov*)

![[Discrete structures 12 graph on 1 to 5.svg]]

Is this graph equal to the one before (*ali sta enaka z unim prej*)? No (*ne*): it has different vertices. But it has the same shape. **Isomorphism** (*izomorfizem*) means "the same shape" (*iste oblike*), a rough equality (*groba enakost*).

> [!definition] Isomorphic graphs (*izomorfna grafa*)
> $G_1$ and $G_2$ are isomorphic if there is a map
> $$f : V(G_1) \to V(G_2)$$
> such that (*za katero velja*):
> 1. $f$ is bijective (*$f$ je bijektivna*),
> 2. $u \sim_{G_1} v \iff f(u) \sim_{G_2} f(v)$.
>
> We write $G_1 \cong G_2$.

The isomorphism between the graph above and the example graph:

| $x$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|---|---|---|---|---|---|
| $f(x)$ | $x$ | $v$ | $w$ | $u$ | $y$ |

#### Examples (*zgledi*): are they isomorphic (*ali sta izomorfna*)?

**No** (*ne*): the vertex of degree $3$ on the left has three neighbours, and no vertex on the right does, so the neighbours cannot be mapped bijectively (*sosedov ne moramo bijektivno preslikati*).

![[Discrete structures 12 claw and path.svg]]

**No** (*ne*): the left graph has triangles (the circled vertices), while in the right one there is not a single triple of vertices that are pairwise adjacent (*niti ni trojice točk, ki so paroma sosednje*).

![[Discrete structures 12 prism and K33.svg]]

**No:** the left graph has an edge between two vertices of degree $2$ (*ima 2-2 povezavo*), the right one does not (*nima 2-2 povezave*). The circled vertices have degree $2$.

![[Discrete structures 12 degree-2 edge.svg]]

**An isomorphism** (*izomorfizem*): the last page of the notebook draws two graphs on the vertices $1, \dots, 7$ in different shapes, with an arrow "isomorphism" between them (see page 16 of the [[Sources/discrete_structures/photoNotes/lectures/lecture12/lecture 12.pdf#page=16|handwritten notes]]).

An isomorphism preserves (*izomorfizem ohranja*) the number of vertices (*število točk*), the number of edges (*število povezav*), the degrees of the vertices (*stopnje točk*), …

## Questions

- [ ] What is the "ray" (*žarek*) after the handshaking lemma meant to show: an infinite graph where the lemma and its corollary fail, because only the end vertex has odd degree?
- [ ] How do we prove that conjugate permutations are exactly those with the same cyclic structure (both directions)?
- [ ] Why can only one of the cycle lengths $2, 4, 8$ break into $2$-cycles at the same exponent?
- [ ] What is the general method to decide whether two graphs are isomorphic, beyond checking invariants (vertices, edges, degrees, triangles)?

## Connections

- Course: [[Discrete structures]]
- Previous lecture: [[2026-12-14 - Permutations, Cycles, Powers and Parity - 11]]: parity of permutations and transpositions (the 15 puzzle), powers of cycles $\alpha^k = \alpha^{k \bmod n}$ and the $\gcd(n, k)$ rule (power equations), cyclic structure, inverse permutation
- [[2026-11-30 - Divisibility, Euclidean Algorithm, Diophantine Equations and Prime Numbers - 9]]: divisibility of the exponent, $\gcd$
- [[2026-11-16 - Graph of a Relation, Operations, Closures and Equivalence Relations - 7]]: graph of a relation, symmetric relations, equivalence relations (conjugacy)
- [[2026-11-23 - Partial Orders, Functions and Cardinality of Sets - 8]]: [[Bijective Function|bijective functions]] (isomorphism)
- [[Permutation]], [[Transposition]], [[Parity of a Permutation]], [[Cycle Notation]], [[Conjugate Permutations]], [[Fifteen Puzzle]]
- [[Graph]], [[Degree of a Vertex]], [[Regular Graph]], [[Handshaking Lemma]], [[Double Counting]], [[Graph Isomorphism]]

## Sources

- Handwritten notes: [[Sources/discrete_structures/photoNotes/lectures/lecture12/lecture 12.pdf|lecture 12]]
- G. Fijavž, *Diskretne strukture* (FRI, 2015). [[Sources/discrete_structures/ds.pdf#page=170|ds.pdf]]
  - pp. 170–174: 8.3 *Potenčna enačba s permutacijami*: notation $\xi \xrightarrow{k} \zeta$, admissible cyclic structures, Trditev 8.12 with the same example $\varphi^2 = (1\,2)(3\,4)(5\,6\,7\,8\,9)$ and solution $(1\,3\,2\,4)(5\,8\,6\,9\,7)$, the method of undetermined coefficients
  - pp. 175–177: 9.1 *Osnove*: graph, adjacency, $uv$, $V(G)$, $E(G)$, degree, leaf, isolated vertex, $d$-regular and cubic graphs, Trditev 9.1 (handshaking lemma, double counting), Trditev 9.2 ($d \cdot n = 2m$), Trditev 9.3 (even number of odd-degree vertices)
  - p. 179: other classes of graphs (infinite, directed, multigraphs, loops)
  - pp. 179–180: 9.2 *Izomorfizem grafov*: (IZO1), (IZO2), $G \cong G'$, the table notation, a non-isomorphic pair argued by degrees
