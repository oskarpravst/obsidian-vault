---
type: "[[Concepts]]"
status: developed
aliases:
  - Relacija
  - Relacije
  - Binary relation
  - Dvomestna relacija
---

# Relation

## Definition

A set $R$ is a **binary relation** (*dvomestna relacija*) if each of its elements is an ordered pair. $R$ is a **relation in $A$** if $R \subseteq A \times A$ ([[Cartesian Product|Cartesian product]]). Instead of $(x, y) \in R$ we write $xRy$.

- **Domain** (*domena*): $D_R = \{x;\ \exists y:\ xRy\}$
- **Range** (*zaloga vrednosti*): $Z_R = \{y;\ \exists x:\ xRy\}$

## Explanation

**Special relations:** the empty relation $\emptyset$, the universal relation $U_A = A \times A$, and the identity $\mathrm{id}_A = \{(x, x);\ x \in A\}$ (the relation "$=$").

**Properties** (*lastnosti*) of $R$ in $A$, and how to see them in the graph (points = elements, arrow $x \to y$ for $xRy$):

| property | definition | in the graph |
|---|---|---|
| reflexive (*refleksivna*) | $\forall x:\ xRx$ | all loops |
| symmetric (*simetrična*) | $xRy \Rightarrow yRx$ | all arrows go both ways |
| antisymmetric (*antisimetrična*) | $xRy \land yRx \Rightarrow x = y$ | no pair of opposite arrows |
| transitive (*tranzitivna*) | $xRy \land yRz \Rightarrow xRz$ | all shortcuts |
| connected (*sovisna*) | $x \ne y \Rightarrow xRy \lor yRx$ | an arrow between every two points |
| functional (*enolična*) | $xRy \land xRz \Rightarrow y = z$ | at most one arrow leaves each point |

**Operations:** union, intersection, difference, complement $R^c = U_A \setminus R$, the [[Inverse Relation|inverse]] $R^{-1}$ and the [[Composition of Relations|product]] $R * S$. Powers $R^n$ and the closures $R^+$, $R^*$ come from the product.

**Algebraic characterisation:** reflexive $\Leftrightarrow \mathrm{id}_A \subseteq R$, symmetric $\Leftrightarrow R^{-1} = R$, antisymmetric $\Leftrightarrow R \cap R^{-1} \subseteq \mathrm{id}_A$, transitive $\Leftrightarrow R^2 \subseteq R$.

**Important kinds:** [[Equivalence Relation|equivalence relations]] (reflexive, symmetric, transitive), [[Partial Order|partial orders]] (reflexive, antisymmetric, transitive), and functions (functional relations defined on all of $A$).

## Examples

**Properties of known relations** (Discrete structures, lecture 6):

| relation | refl. | sym. | anti. | trans. | conn. | func. |
|---|---|---|---|---|---|---|
| $\mathrm{id}_A$ in $A$ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ |
| $\le$ in $\mathbb{N}$ | ✓ | ✗ | ✓ | ✓ | ✓ | ✗ |
| $<$ in $\mathbb{N}$ | ✗ | ✗ | ✓ | ✓ | ✓ | ✗ |
| $\subseteq$ in $\mathcal{P}A$ | ✓ | ✗ | ✓ | ✓ | ✗ | ✗ |
| "father" in {people} | ✗ | ✗ | ✓ | ✗ | ✗ | ✗ |

**$\le$ as a set** (lecture 6): $\le\ = \{(x, y);\ x, y \in \mathbb{N} \land \exists z \in \mathbb{N}:\ y = x + z\}$, so $3 \le 5$ means $(3, 5) \in\ \le$.

**A permutation is a relation** (lecture 11): its graph is drawn like the graph of any relation, and it splits into cycles.

## Connections

- [[2026-11-09 - Set Equations, Cartesian Product and Relations - 6]] — definition, domain and range, properties with a table of examples (Discrete structures)
- [[2026-11-16 - Graph of a Relation, Operations, Closures and Equivalence Relations - 7]] — graph of a relation, operations, powers, closures, algebraic characterisation (Discrete structures)
- [[2026-12-14 - Permutations, Cycles, Powers and Parity - 11]] — graph of a permutation (Discrete structures)
- [[Cartesian Product]], [[Inverse Relation]], [[Composition of Relations]], [[Equivalence Relation]], [[Partial Order]], [[Transitive Closure]], [[Predicate Logic]], [[Set]]

## Sources

- G. Fijavž, *Diskretne strukture* (FRI, 2015), 4 *Relacije* and 4.1 properties of relations [[Sources/discrete_structures/ds.pdf#page=81|pp. 81–84]]; 4.2 operations [[Sources/discrete_structures/ds.pdf#page=84|pp. 84–87]]; 4.3 graph of a relation and powers [[Sources/discrete_structures/ds.pdf#page=87|pp. 87–90]]
