---
type: "[[Concepts]]"
status: developed
aliases:
  - Produkt relacij
  - Relacijski produkt
  - Relational product
  - Product of relations
---

# Composition of Relations

## Definition

The **product of relations** (*produkt relacij*, relational product) of $R$ and $S$ in $A$:

$$x\,(R * S)\,z \;\Leftrightarrow\; \exists y:\ xRy \land ySz$$

Between $x$ and $z$ we insert some $y$: first a step of $R$, then a step of $S$.

## Explanation

**Laws** (for relations $R$, $S$, $T$ in $A$):

1. $(R * S) * T = R * (S * T)$ — associative
2. $R * (S \cup T) = (R * S) \cup (R * T)$ and $(R \cup S) * T = (R * T) \cup (S * T)$; these do **not** hold for intersection
3. $R * \mathrm{id}_A = \mathrm{id}_A * R = R$
4. $(R * S)^{-1} = S^{-1} * R^{-1}$ ([[Inverse Relation]])
5. $R \subseteq S \Rightarrow R * T \subseteq S * T$ and $T * R \subseteq T * S$
6. **Not commutative**: $R * S \ne S * R$ in general.

**Powers:** associativity makes powers well defined: $R^0 = \mathrm{id}_A$, $R^{n+1} = R^n * R$. In the graph, $xR^ny$ means that $y$ can be reached from $x$ in exactly $n$ steps. Transitive closure: $R^+ = \bigcup_{k \ge 1} R^k$, and $R^* = \bigcup_{k \ge 0} R^k$.

**Composition of functions:** for $f: A \to B$ and $g: B \to C$, $g \circ f = f * g$. The relational product is read **from left to right** (first $f$), the composition $\circ$ from right to left.

## Examples

**Family relations** (Discrete structures, lecture 7): "of" works like multiplication.

$$\text{ded} = \text{oče} * \text{oče} \cup \text{oče} * \text{mati} = \text{oče} * \text{roditelj}$$

$$\text{prednik} = \text{roditelj} \cup \text{roditelj}^2 \cup \text{roditelj}^3 \cup \dots$$

**Counterexample for intersection** (lecture 7): $a\,(R * T \cap S * T)\,d$ holds, but $R \cap S = \emptyset$, so $(R \cap S) * T = \emptyset$.

**Product of permutations** (lecture 11): with $\pi * \psi$ we read from left to right, $1 \xrightarrow{\pi} 2 \xrightarrow{\psi} 5$. The two products $\pi * \psi$ and $\psi * \pi$ differ.

## Connections

- [[2026-11-16 - Graph of a Relation, Operations, Closures and Equivalence Relations - 7]] — definition, family relations, laws, powers, closures (Discrete structures)
- [[2026-11-23 - Partial Orders, Functions and Cardinality of Sets - 8]] — composition of functions $g \circ f = f * g$ (Discrete structures)
- [[2026-12-14 - Permutations, Cycles, Powers and Parity - 11]] — product of permutations (Discrete structures)
- [[Relation]], [[Inverse Relation]], [[Transitive Closure]], [[Composition of Functions]], [[Permutation]], [[Quantifier]]

## Sources

- G. Fijavž, *Diskretne strukture* (FRI, 2015), 4.2 *Operacije z relacijami* [[Sources/discrete_structures/ds.pdf#page=84|pp. 84–87]]; 4.3 powers [[Sources/discrete_structures/ds.pdf#page=87|pp. 87–90]]; 4.4 closures [[Sources/discrete_structures/ds.pdf#page=90|pp. 90–92]]
