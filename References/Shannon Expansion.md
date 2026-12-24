---
type: "[[Concepts]]"
status: developed
aliases:
  - Ločenje
  - Ločenje preklopnih funkcij
  - Shannonov teorem
  - Shannon's theorem
  - Function residue
  - Funkcijski ostanek
---

# Shannon Expansion

## Definition

**Separation** (*ločenje*, Shannon's theorem) splits a [[Switching Function|switching function]] of $n$ variables by one variable into two functions of $n - 1$ variables:

$$f(x_1, x_2, \dots, x_n) = f(0, x_2, \dots, x_n)\,\bar{x}_1 \lor f(1, x_2, \dots, x_n)\,x_1$$

**Dual form** (*dualna oblika*):

$$f(x_1, x_2, \dots, x_n) = \big(f(0, x_2, \dots, x_n) \lor x_1\big)\big(f(1, x_2, \dots, x_n) \lor \bar{x}_1\big)$$

$f_0 = f(0, x_2, \dots, x_n)$ and $f_1 = f(1, x_2, \dots, x_n)$ are the **function residues** (*funkcijski ostanki*).

## Explanation

- **In the [[Truth Table|truth table]]:** separating by the first variable splits the table into halves: the upper half is $f_0$, the lower half $f_1$.
- **Why it holds:** for $x_1 = 0$ only the first term remains and gives $f(0, \dots)$; for $x_1 = 1$ only the second.
- **Separating by all variables** halves the table again and again and ends in the PDNO, $f = \bigvee_i m_i f_i$ ([[Disjunctive Normal Form]], [[Minterm|minterms]]). The dual form ends in the PKNO ([[Conjunctive Normal Form]]).
- Residues are often simpler than $f$, because inserting the constants $0$ and $1$ simplifies the expression.
- **Symmetric functions:** separating a [[Symmetric Switching Function|symmetric function]] by one variable gives residues that are again symmetric, with shifted symmetry numbers.
- **Multiplexer:** a function is realised with a [[Multiplexer|multiplexer]] by separating it by the address variables; the residues go to the data inputs.

## Examples

**$f(x_1, x_2, x_3) = (x_1 \nabla x_2) \lor x_1x_2x_3$** (Digital circuits, lecture 3), separated by $x_1$:

$$f = (x_2)\,\bar{x}_1 \lor (\bar{x}_2 \lor x_2x_3)\,x_1$$

Separating further by $x_2$ and $x_3$ gives $m_2 \lor m_3 \lor m_4 \lor m_5 \lor m_7$; the dual form gives $M_7 M_6 M_1$.

**Symmetric function** (lecture 7):

$$f_{\{2\}}(x_1, x_2, x_3) = x_1 f_{\{1\}}(x_2, x_3) \lor \bar{x}_1 f_{\{2\}}(x_2, x_3)$$

**Multiplexer realisation** (lecture 9): with address variables $x_1, \dots, x_a$,

$$y = \bigvee_{i=0}^{2^a - 1} x_1^{w_{1i}} \cdots x_a^{w_{ai}}\, f(w_{1i}, \dots, w_{ai}, x_{a+1}, \dots, x_n)$$

## Connections

- [[2026-10-22 - Veitch Diagrams, Shannon Expansion and Decomposition - 3]] — the theorem, dual form, separating to PDNO and PKNO, examples (Digital circuits)
- [[2026-11-19 - Separating and Testing Symmetric Functions, Structural Switching Circuits - 7]] — separating symmetric functions (Digital circuits)
- [[2026-12-03 - Demultiplexer, Multiplexer Realisation and Time Operators - 9]] — function residues on the data inputs of a multiplexer (Digital circuits)
- [[Switching Function]], [[Truth Table]], [[Disjunctive Normal Form]], [[Conjunctive Normal Form]], [[Minterm]], [[Maxterm]], [[Duality]], [[Symmetric Switching Function]], [[Multiplexer]], [[Functional Decomposition]]

## Sources

- Slides: [[Sources/introduction_to_digital_circuits/ODV.pdf#page=34|ODV]] (N. Zimic), 3-45 – 3-64
- Script: [[Sources/introduction_to_digital_circuits/ODV_skripta.pdf#page=45|ODV skripta]], 7.1 *Ločenje preklopnih funkcij* (PDF p. 45)
