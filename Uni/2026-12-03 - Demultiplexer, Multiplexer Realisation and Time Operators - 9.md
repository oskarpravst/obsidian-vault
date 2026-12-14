---
type: "[[Lectures]]"
course: "[[Introduction to Digital Circuits]]"
date: 2026-12-03
week: "9"
---

# 2026-12-03 - Demultiplexer, Multiplexer Realisation and Time Operators

## Main Idea

The lecture finished the building blocks of **structural switching circuits** (*strukturalna preklopna vezja*) and then started **sequential circuits** (*sekvenčna vezja*):

- A [[Decoder|decoder]] in front of a [[Multiplexer|multiplexer]] reduces the number of connections (17 → 12 for 3 address inputs).
- The **demultiplexer** (*demultiplekser*) does the inverse of the multiplexer. The input $y$ is routed to the one output chosen by the minterm vector: $\tilde{k} = y \mathbin{\lor\&} \tilde{m}$.
- **Adder** (*seštevalnik*): the truth table of a 2- and 3-bit adder (sum $s$ and carry $c$), built as a decoder followed by an [[Encoder|encoder]].
- **Realisation of switching functions with a multiplexer** (*realizacija preklopnih funkcij*): the inputs are split into an address part and a data part. The address variables go to the address inputs, and the **function residues** (*funkcijski ostanki*) $f(w_{1i}, \dots, w_{ai}, x_{a+1}, \dots, x_n)$ go to the data inputs.
- **Read-only memory** (*bralni pomnilnik*, ROM).
- **Sequential circuits**: variables depend on time. The **time operator** (*časovni operator*) $D^k$ shifts a signal in time. **Edges** (*fronte*) are changes of a signal: rising edge $'x$ and falling edge $x'$.

## Notes

### Decoder in front of a multiplexer

![[Digital Circuits 9 multiplexer and decoder.svg]]

Left: a multiplexer with address inputs $x_1, x_2$ and data inputs $k_0, \dots, k_3$. Right: the address inputs (*naslovni vhodi*) $x_1, x_2, x_3$ go into a decoder (DK), whose 8 minterm outputs $m_0, \dots, m_7$ drive a multiplexer with data inputs $k_0, \dots, k_7$.

17 connections (*priključkov*) → 12 connections. Without the decoder, the multiplexer needs the 8 minterm inputs, 8 data inputs and the output (17). With the decoder in front, only the 3 address inputs, 8 data inputs and the output remain (12).

### Demultiplexer

The demultiplexer does the inverse function of the multiplexer.

- input variable $y$
- minterm vector: determines which output is active

![[Digital Circuits 9 demultiplexer.svg]]

Only one output is active: with $\tilde{m} = [0, 0, 1, 0]$, output $k_2 = y$ and the others are $0$.

$$\tilde{m} = [m_0, m_1, m_2, m_3] \qquad \tilde{k} = [k_0, k_1, k_2, k_3]$$

$$\tilde{k} = y \mathbin{\lor\&} \tilde{m}$$

With several inputs $\tilde{y} = [y_0, y_1, \dots, y_n]$, the output is a matrix $K$:

$$K = \tilde{y}^T \mathbin{\lor\&} \tilde{m}$$

If we also have a decoder in front, $\tilde{m}$ is replaced by the decoder:

$$\tilde{k} = y \mathbin{\lor\&} (\tilde{x} \mathbin{\&\equiv} D^T)$$

Without a decoder in front, for 8 outputs:

$$\tilde{k} = y \mathbin{\lor\&} \tilde{m} \qquad \tilde{m} = [m_0, m_1, m_2, \dots, m_7]$$

$$\tilde{k} = [k_0, k_1, \dots, k_7] = y \mathbin{\lor\&} [m_0, m_1, m_2, m_3, m_4, m_5, m_6, m_7] = [y m_0, y m_1, y m_2, y m_3, y m_4, y m_5, y m_6, y m_7]$$

The $\lor$ is not used here ($y$ is a single variable, so each element is a single product), but you have to write it.

With a decoder and $\tilde{x} = [x_1, x_2, x_3]$:

$$\tilde{k} = y \mathbin{\lor\&} (\tilde{x} \mathbin{\&\equiv} D^T) = y \mathbin{\lor\&} \left([x_1, x_2, x_3] \mathbin{\&\equiv} \begin{bmatrix} 0 & 0 & 0 & 0 & 1 & 1 & 1 & 1 \\ 0 & 0 & 1 & 1 & 0 & 0 & 1 & 1 \\ 0 & 1 & 0 & 1 & 0 & 1 & 0 & 1 \end{bmatrix}\right)$$

$$\tilde{x} \mathbin{\&\equiv} D^T = [\bar{x}_1 \bar{x}_2 \bar{x}_3,\ \bar{x}_1 \bar{x}_2 x_3,\ \dots,\ x_1 x_2 x_3]$$

### Adder (*seštevalnik*)

$s$ is the result (*rezultat*), $c$ the carry (*prenos*).

2-bit, $\tilde{x} = [x_1, x_2]$:

| $x_1$ | $x_2$ | $s$ | $c$ |
| :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

3-bit, $\tilde{x} = [x_1, x_2, x_3]$:

| $x_1$ | $x_2$ | $x_3$ | $s$ | $c$ |
| :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

The output vector is $\tilde{y} = [s, c]$. We build a decoder and an encoder:

![[Digital Circuits 9 adder decoder and encoder.svg]]

### Realisation of switching functions (*realizacija preklopnih funkcij*)

![[Digital Circuits 9 switching function inputs.svg]]

We split the inputs into two sets: the address part (*naslovni*) and the data part (*podatkovni*).

$$x_a = (x_{i_1}, x_{i_2}, \dots, x_{i_a})$$

$a$ variables; $i$ means the $i$-th permutation.

$$f(x_1, x_2, \dots, x_n) = \bigvee_{i=0}^{2^a - 1} x_1^{w_{1i}} x_2^{w_{2i}} \cdots x_a^{w_{ai}}\, f(w_{1i}, w_{2i}, \dots, w_{ai}, x_{a+1}, x_{a+2}, \dots, x_n)$$

$$y = (\tilde{x} \mathbin{\&\equiv} W^T) \mathbin{\lor\&} \tilde{f} = \tilde{m} \mathbin{\lor\&} \tilde{f} \qquad \text{PDNO}$$

$$y = (\tilde{x} \mathbin{\&\equiv} D^T) \mathbin{\lor\&} \tilde{k} \qquad \text{MUX}$$

$$y = \bigvee_{i=0}^{2^n - 1} m_i f_i$$

$$y = \bigvee_{i=0}^{2^a - 1} x_1^{w_{1i}} x_2^{w_{2i}} \cdots x_a^{w_{ai}}\, k_i$$

#### $a = n$

| $x_1$ | $x_2$ | $f(x_1, x_2)$ |
| :-: | :-: | :-: |
| 0 | 0 | 0 = $f_0$ |
| 0 | 1 | 1 = $f_1$ |
| 1 | 0 | 1 = $f_2$ |
| 1 | 1 | 0 = $f_3$ |

$n = 2$, $a = 2$:

$$y = \bar{x}_1 \bar{x}_2 f_0 \lor \bar{x}_1 x_2 f_1 \lor x_1 \bar{x}_2 f_2 \lor x_1 x_2 f_3 \qquad \text{(PDNO)}$$

$$y = \bar{x}_1 \bar{x}_2 k_0 \lor \bar{x}_1 x_2 k_1 \lor x_1 \bar{x}_2 k_2 \lor x_1 x_2 k_3$$

The function values go directly to the data inputs:

![[Digital Circuits 9 multiplexer two address inputs.svg]]

#### $a < n$

$$y = \bigvee_{i=0}^{2^a - 1} x_1^{w_{1i}} x_2^{w_{2i}} \cdots x_a^{w_{ai}}\, k_i$$

$$y = \bigvee_{i=0}^{2^a - 1} x_1^{w_{1i}} x_2^{w_{2i}} \cdots x_a^{w_{ai}}\, \underbrace{f(w_{1i}, w_{2i}, \dots, w_{ai}, x_{a+1}, x_{a+2}, \dots, x_n)}_{\text{function residue (funkcijski ostanek)}}$$

**$n = 2$, $a = 1$** (the same function; group I is $x_1$):

$$y = \bigvee_{i=0}^{2^1 - 1} x_1^{w_{1i}} f(w_{1i}, x_2) = \bigvee_{i=0}^{1} x_1^{w_{1i}} f(w_{1i}, x_2) = \underbrace{\bar{x}_1 f(0, x_2)}_{k_0} \lor \underbrace{x_1 f(1, x_2)}_{k_1}$$

$$f(0, x_2) = x_2 \qquad f(1, x_2) = \bar{x}_2$$

![[Digital Circuits 9 multiplexer one address input.svg]]

**$n = 3$, $a = 2$:**

$$y = \bigvee_{i=0}^{2^2 - 1} x_1^{w_{1i}} x_2^{w_{2i}} f(w_{1i}, w_{2i}, x_3) \qquad y = \bigvee_{i=0}^{3} x_1^{w_{1i}} x_2^{w_{2i}} k_i$$

| $k_i$ | residue |
| :-: | :-: |
| $k_0$ | $f(0, 0, x_3)$ |
| $k_1$ | $f(0, 1, x_3)$ |
| $k_2$ | $f(1, 0, x_3)$ |
| $k_3$ | $f(1, 1, x_3)$ |

![[Digital Circuits 9 multiplexer residues.svg]]

In general the multiplexer has $2^a$ data inputs and the address inputs $x_1, \dots, x_a$:

![[Digital Circuits 9 multiplexer general.svg]]

**Connecting multiplexers (into a tree)** (*povezovanje multiplekserjev v drevo*): the notes only have the heading.

#### Example: $a = 2$, $n = 4$

| $x_1$ | $x_2$ | $x_3$ | $x_4$ | $f(x_1, x_2, x_3, x_4)$ | residue |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 0 | |
| 0 | 0 | 0 | 1 | 0 | $x_1 = 0,\ x_2 = 0$: |
| 0 | 0 | 1 | 0 | 1 | $x_3 \bar{x}_4$ |
| 0 | 0 | 1 | 1 | 0 | |
| 0 | 1 | 0 | 0 | 0 | |
| 0 | 1 | 0 | 1 | 1 | $x_1 = 0,\ x_2 = 1$: |
| 0 | 1 | 1 | 0 | 1 | $\bar{x}_3 x_4 \lor x_3 \bar{x}_4$ |
| 0 | 1 | 1 | 1 | 0 | |
| 1 | 0 | 0 | 0 | 0 | |
| 1 | 0 | 0 | 1 | 1 | $\bar{x}_3 x_4$ |
| 1 | 0 | 1 | 0 | 0 | |
| 1 | 0 | 1 | 1 | 0 | |
| 1 | 1 | 0 | 0 | 0 | |
| 1 | 1 | 0 | 1 | 0 | $x_3$ |
| 1 | 1 | 1 | 0 | 1 | |
| 1 | 1 | 1 | 1 | 1 | |

$$f(x_1, x_2, x_3, x_4) = \bigvee_{i=0}^{3} x_1^{w_{1i}} x_2^{w_{2i}} f(w_{1i}, w_{2i}, x_3, x_4)$$

| residue | value |
| :-: | :-: |
| $f(0, 0, x_3, x_4)$ | $x_3 \bar{x}_4$ |
| $f(0, 1, x_3, x_4)$ | $\bar{x}_3 x_4 \lor x_3 \bar{x}_4$ |
| $f(1, 0, x_3, x_4)$ | $\bar{x}_3 x_4$ |
| $f(1, 1, x_3, x_4)$ | $x_3$ |

$$f = \bar{x}_1 \bar{x}_2 f(0, 0, x_3, x_4) \lor \bar{x}_1 x_2 f(0, 1, x_3, x_4) \lor x_1 \bar{x}_2 f(1, 0, x_3, x_4) \lor x_1 x_2 f(1, 1, x_3, x_4)$$

#### Example: changing the order of the variables

A new function of four variables:

| $x_1$ | $x_2$ | $x_3$ | $x_4$ | $f$ |
| :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 0 |

We change the order of the variables (*spremenimo vrstni red*) to $x_2, x_3, x_1, x_4$, so that $x_2, x_3$ become the address inputs (*naslovni vhodi*):

| $x_2$ | $x_3$ | $x_1$ | $x_4$ | $f$ | residue |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 0 | |
| 0 | 0 | 0 | 1 | 0 | $f(x_1, 0, 0, x_4) = x_1$ |
| 0 | 0 | 1 | 0 | 1 | |
| 0 | 0 | 1 | 1 | 1 | |
| 0 | 1 | 0 | 0 | 0 | |
| 0 | 1 | 0 | 1 | 1 | $f(x_1, 0, 1, x_4) = x_4$ |
| 0 | 1 | 1 | 0 | 0 | |
| 0 | 1 | 1 | 1 | 1 | |
| 1 | 0 | 0 | 0 | 1 | |
| 1 | 0 | 0 | 1 | 1 | $f(x_1, 1, 0, x_4) = 1$ |
| 1 | 0 | 1 | 0 | 1 | |
| 1 | 0 | 1 | 1 | 1 | |
| 1 | 1 | 0 | 0 | 1 | |
| 1 | 1 | 0 | 1 | 0 | $f(x_1, 1, 1, x_4) = \bar{x}_4$ |
| 1 | 1 | 1 | 0 | 1 | |
| 1 | 1 | 1 | 1 | 0 | |

![[Digital Circuits 9 multiplexer reordered variables.svg]]

### Read-only memory (*bralni pomnilnik*, ROM)

ROM = read-only memory. The notes only have the heading.

### Sequential circuits (*sekvenčna vezja*)

Time is linear → decision making (*odločanje*) → memory (*pomnjenje*). Echo: what comes back with a delay is memory. The variables depend on time.

![[Digital Circuits 9 signal.svg]]

There can also be several variables, e.g. an AND of two signals:

![[Digital Circuits 9 AND of signals.svg]]

### Time operators (*časovni operatorji*)

Delay (*zakasnitev*). In calculations we can also use a shift into the future: $D^{x}$ with exponent $-1$ shifts →, with exponent $1$ shifts ←.

- $D^0$ ~ present (*sedanjost*)
- $D^1 x$ ~ future (*prihodnost*)
- $D^{-1} x$ ~ past (*preteklost*)

$$D^{-1} x(t) = x(t - 1) \qquad D^{+1} x(t) = x(t + 1)$$

Properties (*lastnosti*):

$$D^0 x = x$$

$$D^k (D^j x) = D^{k+j} x$$

$$D^k (x_1 x_2) = D^k x_1\, D^k x_2$$

$$\overline{D^k x} = \bar{D}^k x = D^k \bar{x}$$

![[Digital Circuits 9 delay operators.svg]]

Two delays in a row add up. Delaying the AND gives the same result as ANDing the delayed inputs.

### Edges (*fronte*)

Changes (*spremembe*) of a signal are edges (*fronta*):

- rising edge (*prva fronta*) $0 \to 1$, written $'x$
- falling edge (*zadnja fronta*) $1 \to 0$, written $x'$

![[Digital Circuits 9 signal edges.svg]]

$$'x = (D^{-1} \bar{x})\, x \qquad x' = (D^{-1} x)\, \bar{x}$$

If we left out the time of the edge, this would be $0$ (without the delay, $\bar{x} x = 0$).

![[Digital Circuits 9 edge detector.svg]]

The NOT gate's delay (*zakasnitev*, 5–7 nanoseconds) plays the role of $D^{-1}$, so for a short time after $x$ rises both AND inputs are $1$.

Relations (*relacije*):

$$'x = (\bar{x})' \qquad x' = {}'(\bar{x})$$

## Questions

- [ ] 

## Connections

- Course: [[Introduction to Digital Circuits]]
- Previous lecture: [[2026-11-26 - Matrix Normal Forms, Encoder, Decoder and Multiplexer - 8]] (PDNO in matrix form, encoder, decoder, multiplexer)
- [[2026-10-22 - Veitch Diagrams, Shannon Expansion and Decomposition - 3]]: separating a function by variables, the basis of the function residues
- [[Multiplexer]], [[Decoder]], [[Encoder]], [[Demultiplexer]], [[Minterm]], [[Disjunctive Normal Form]], [[Truth Table]], [[Shannon Expansion]]
- Exercises: [[Sources/introduction_to_digital_circuits/vaje/vaja9/vaje9.pdf|vaje 9]]

## Sources

- Handwritten notes: [[Sources/introduction_to_digital_circuits/photoNotes/lectures/lecture 9.pdf|lecture 9]]
- Slides: [[Sources/introduction_to_digital_circuits/ODV.pdf#page=95|ODV]] (N. Zimic), chapter 7: demultiplexer (PDF pp. 95–97), adder (pp. 98–99), realisation of switching functions (pp. 99–102), connecting multiplexers (p. 103), read-only memory (pp. 104–106); chapter 8 *Sekvenčna vezja*: time in switching circuits (pp. 107–108), time operator (pp. 109–111), edges (pp. 111–113)
- Script: [[Sources/introduction_to_digital_circuits/ODV_skripta.pdf#page=47|ODV skripta]], realisation of switching functions with a multiplexer (PDF pp. 47–51)
