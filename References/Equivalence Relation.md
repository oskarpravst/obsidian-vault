---
type: "[[Concepts]]"
status: developed
aliases:
  - Ekvivalenčna relacija
  - Equivalence class
  - Ekvivalenčni razred
  - Factor set
  - Faktorska množica
---

# Equivalence Relation

## Definition

A [[Relation|relation]] $R \subseteq A \times A$ is an **equivalence relation** (*ekvivalenčna relacija*) if it is

1. reflexive (*refleksivna*),
2. symmetric (*simetrična*),
3. transitive (*tranzitivna*).

The **equivalence class** (*ekvivalenčni razred*) of $x$ is the set of all elements in relation with $x$:

$$R[x] = \{y;\ yRx\}$$

The **factor set** (*faktorska množica*) $A/R$ is the family of all equivalence classes.

## Explanation

- An equivalence relation is a **rough equality** (*groba enakost*): elements are "the same" in one respect (direction, eye colour, remainder).
- Classes are non-empty, because $x \in R[x]$ (reflexivity).
- **Claim:** $R[x] = R[y] \Leftrightarrow xRy$. The proof shows both inclusions with transitivity and symmetry.
- **Theorem:** the factor set $A/R$ is a [[Partition|partition]] (*razbitje*) of $A$: the classes cover $A$, are non-empty and pairwise disjoint.
- Conversely, every partition gives an equivalence relation: $aRb$ when $a$ and $b$ are in the same block. **Equivalence relation and partition are two views of the same concept.**
- **Algebraically:** reflexive $\Leftrightarrow \mathrm{id}_A \subseteq R$, symmetric $\Leftrightarrow R^{-1} = R$, transitive $\Leftrightarrow R^2 \subseteq R$.
- The natural projection $p: A \to A/R$, $p(x) = R[x]$, is surjective.

## Examples

**Equivalence relations** (Discrete structures, lecture 7):

| relation | factor set |
|---|---|
| parallel lines $\parallel$ in the plane | the set of all directions $\simeq [-\pi/2, \pi/2)$ |
| same eye colour | $\{\{\text{brown}\}, \{\text{green}\}, \{\text{blue}\}\}$ |
| $m \mid (x - y)$ in $\mathbb{Z}$ ([[Congruence\|congruence]] mod $m$) | remainders: for $m = 5$, $\{R[0], \dots, R[4]\} \simeq \{0, 1, 2, 3, 4\}$ |
| [[Logical Equivalence\|logical equivalence]] $\sim$ of formulas | classes such as $[p \Rightarrow q] = \{p \Rightarrow q, \neg q \Rightarrow \neg p, \neg p \lor q, \dots\}$ |

**Not equivalence relations** (lecture 7): "is approximately equal" on $\mathbb{R}$ (not transitive), "have a banknote of the same value in their wallet" (not transitive), the empty relation on a non-empty set (not reflexive).

**Congruence** (lecture 10): $a \equiv b \pmod m$ is an equivalence relation on $\mathbb{Z}$ that also respects $+$, $-$, $\cdot$.

**Conjugacy** (lecture 12): conjugacy of permutations is an equivalence relation in $S_n$.

## Connections

- [[2026-11-16 - Graph of a Relation, Operations, Closures and Equivalence Relations - 7]] — definition, examples, equivalence classes, factor set is a partition (Discrete structures)
- [[2026-11-23 - Partial Orders, Functions and Cardinality of Sets - 8]] — natural projection $A \to A/R$ is surjective (Discrete structures)
- [[2026-12-07 - Euler's Function, Congruences, Euler's Theorem and RSA - 10]] — congruence modulo $m$ (Discrete structures)
- [[2026-12-21 - Fifteen Puzzle, Permutation Equations, Conjugation and Graphs - 12]] — conjugacy in $S_n$ (Discrete structures)
- [[Relation]], [[Partition]], [[Logical Equivalence]], [[Congruence]], [[Partial Order]], [[Set]]

## Sources

- G. Fijavž, *Diskretne strukture* (FRI, 2015), 4.5 *Ekvivalenčna relacija*: definition and examples [[Sources/discrete_structures/ds.pdf#page=93|p. 93]], equivalence classes, Trditev 4.6 [[Sources/discrete_structures/ds.pdf#page=94|p. 94]], Izrek 4.7 (factor set is a partition) [[Sources/discrete_structures/ds.pdf#page=94|pp. 94–95]]
