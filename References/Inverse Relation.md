---
type: "[[Concepts]]"
status: developed
aliases:
  - Inverzna relacija
  - Obratna relacija
---

# Inverse Relation

## Definition

The **inverse relation** (*inverzna relacija*) of $R$ swaps the coordinates of every pair:

$$R^{-1} := \{(y, x);\ (x, y) \in R\}, \qquad xRy \Leftrightarrow yR^{-1}x$$

## Explanation

- In the graph of the [[Relation|relation]], **all arrows are reversed**.
- $(R^{-1})^{-1} = R$.
- With the [[Composition of Relations|product]]: $(R * S)^{-1} = S^{-1} * R^{-1}$ (the order turns around, as for inverse matrices).
- $R$ is symmetric exactly when $R^{-1} = R$.
- $R^{-1} * R$ is in general **not** $\mathrm{id}_A$: exponents with different signs cannot be added ($R^{-n} := (R^{-1})^n$).
- **Functions:** for $f: A \to B$ the inverse $f^{-1}$ always exists as a relation. It is functional exactly when $f$ is injective, and $f^{-1}: B \to A$ is a function exactly when $f$ is bijective.

## Examples

**Order relations** (Discrete structures, lecture 7): $\subseteq^{-1} = \supseteq$, $\subset^{-1} = \supset$, $\le^{-1} = \ge$.

**Family relations** (lecture 7): $\text{roditelj}^{-1} = \text{otrok}$, $\text{zakonec}^{-1} = \text{zakonec}$, $\text{prednik}^{-1} = \text{potomec}$. So $\text{sorodnik} = \text{prednik}^{-1} * \text{prednik}$ (two people with a common ancestor), which is not $\mathrm{id}$.

**Proof of $(R * S)^{-1} = S^{-1} * R^{-1}$** (lecture 7):

$$x\,(R * S)^{-1}\,y \;\ldots\; y\,(R * S)\,x \;\ldots\; \exists z\,(yRz \land zSx) \;\ldots\; \exists z\,(xS^{-1}z \land zR^{-1}y) \;\ldots\; x\,(S^{-1} * R^{-1})\,y$$

**Inverse permutation** (lecture 11): reading the table of $\pi$ from bottom to top; $\pi * \pi^{-1} = \mathrm{id}$.

## Connections

- [[2026-11-16 - Graph of a Relation, Operations, Closures and Equivalence Relations - 7]] — definition, reversed arrows, $(R * S)^{-1}$, family relations (Discrete structures)
- [[2026-11-23 - Partial Orders, Functions and Cardinality of Sets - 8]] — inverse function, injective and bijective functions (Discrete structures)
- [[2026-12-14 - Permutations, Cycles, Powers and Parity - 11]] — inverse permutation (Discrete structures)
- [[Relation]], [[Composition of Relations]], [[Bijective Function]], [[Injective Function]], [[Permutation]]

## Sources

- G. Fijavž, *Diskretne strukture* (FRI, 2015), 4.2 *Operacije z relacijami* [[Sources/discrete_structures/ds.pdf#page=84|pp. 84–87]]
