---
type: "[[Lectures]]"
course: "[[Introduction to Digital Circuits]]"
date: 2026-12-17
week: "11"
---

# 2026-12-17 - JK Cell from D, Counters, Shift Register and Partitions

## Main Idea

The lecture finished chapter 8 on [[Sequential Circuit|sequential circuits]] (*sekvenčna vezja*) with uses of [[Memory Cell|memory cells]] and started chapter 9, *Mathematical tools* (*matematična orodja*). (Notes from a classmate.)

- **JK cell from a D cell with pre-storage**: the input function of the D cell is just the next state of the JK cell, $f(j, k, q) = q\bar{k} \lor \bar{q}j$.
- **Asynchronous set and reset** (*asinhroni set in reset*): `clr` and `set` change the cell immediately, regardless of the clock.
- **Parallel data capture** (*paralelno zajemanje podatkov*): several D cells on the same clock store several bits at once (a register).
- **Frequency divider** (*delilnik frekvence*): a JK cell with $j = k = 1$ divides the frequency by 2. Cells in a chain give a ripple [[Counter|counter]] (*števec*), but the cells do not all change at once.
- **Synchronous counter**: all cells share one clock and AND gates decide which cells toggle, so all change at the same time. With a reset input $R$ ($j = \bar{R}t$, $k = R \lor t$) the counter can be reset.
- **Shift register** (*pomikalni register*): D cells in a chain shift the input by one cell per clock pulse. With a NOR feedback it becomes a ring counter.
- **Digital clock**: oscillator 32 768 Hz → divider $2^{15}$ → counters mod 10 and mod 6 → decoders → 7-segment displays.
- **General model of a sequential circuit**: a decision circuit (*odločitveno vezje*) with memory cells in the feedback.
- **[[Partition|Partitions]]** (*particije*) of a set $Y$: blocks that cover $Y$ and do not overlap; product (intersection of blocks) and sum of partitions, the partitions of one $\pi_E$ and zero $\pi_\varnothing$.

## Notes

### JK memory cell based on a D cell (*JK pomnilna celica na osnovi D celice*)

A JK memory cell can be based on a D memory cell with pre-storage (*s predpomnjenjem*), slides 8-63, 8-64:

$$D^1 q = q\bar{k} \lor \bar{q}j$$

| $j$ | $k$ | $u$ | $D^1 q$ | $D^1 \bar{q}$ |
| :-: | :-: | :-: | :-: | :-: |
| x | x | 0 | $q$ | $\bar{q}$ |
| x | x | 1 | $q$ | $\bar{q}$ |
| x | x | ↓ | $q$ | $\bar{q}$ |
| 0 | 0 | ↑ | $q$ | $\bar{q}$ |
| 0 | 1 | ↑ | 0 | 1 |
| 1 | 0 | ↑ | 1 | 0 |
| 1 | 1 | ↑ | $\bar{q}$ | $q$ |

The JK cell and the D cell:

| $j$ | $k$ | $D^1 q$ |
| :-: | :-: | :-: |
| 0 | 0 | $q$ |
| 0 | 1 | 0 |
| 1 | 0 | 1 |
| 1 | 1 | $\bar{q}$ |

| $d$ | $D^1 q$ |
| :-: | :-: |
| 0 | 0 |
| 1 | 1 |

Because $D^1 q = d$, the input function $f(j, k, q)$ of the D cell is the same as $D^1 q$ (*isti*):

| $j$ | $k$ | $q$ | $D^1 q$ | $f(j, k, q)$ |
| :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 0 | 0 |

![[Digital Circuits 11 JK from D Veitch.svg]]

$$f(j, k, q) = q\bar{k} \lor \bar{q}j$$

### Synchronous memory cells with asynchronous set and reset (*sinhrone pomnilne celice z asinhronim set in reset*)

Example of a JK memory cell with an asynchronous input for set and reset (slides 8-65, 8-66): `clr` and `set` act directly on the NOR loop of the cell, not through the clock $u$.

| $j$ | $k$ | $u$ | clr | set | $D^1 q$ |
| :-: | :-: | :-: | :-: | :-: | :-: |
| x | x | 0 | 1 | 0 | 0 |
| x | x | 0 | 0 | 1 | 1 |
| 0 | 0 | 1 | 0 | 0 | $q$ |
| 0 | 1 | 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 | 0 | $\bar{q}$ |
| 0 | 0 | 0 | 0 | 0 | $q$ |

### Parallel data capture (*paralelno zajemanje podatkov*)

In computing we often store several bits at once (*v računalništvu pogosto hranimo več bitov hkrati*). The example (slide 8-67) shows four D memory cells that work synchronously with the same clock: $D_{in}0 \dots D_{in}3 \to D_{out}0 \dots D_{out}3$ on the clock $Clk$.

### Frequency divider (*delilnik frekvence*)

A JK memory cell can be used as a frequency divider (slides 8-68, 8-69): $j = k = 1$, the input (*vhod*) goes to the clock of the first cell, $Q_A$ to the clock of the second.

Every memory cell divides the frequency by 2 (*vsaka pomnilna celica deli frekvenco z 2*).

Two cells, at every pulse $P$ on $u$:

| $u$ | $q_A$ | $q_B$ |
| :-: | :-: | :-: |
| P | 0 | 0 |
| P | 1 | 1 |
| P | 0 | 1 |
| P | 1 | 0 |
| P | 0 | 0 |

Three cells: $q_B$ changes when $q_A$ goes from 0 to 1, $q_C$ when $q_B$ goes from 0 to 1:

| $u$ | $q_A$ | $q_B$ | $q_C$ |
| :-: | :-: | :-: | :-: |
| P | 0 | 0 | 0 |
| P | 1 | 1 | 1 |
| P | 0 | 1 | 1 |
| P | 1 | 0 | 1 |
| P | 0 | 0 | 1 |
| P | 1 | 1 | 0 |
| P | 0 | 1 | 0 |
| P | 1 | 0 | 0 |
| | | 0 | 0 |

### Counter (*števec*)

A JK memory cell can be used as a counter (slides 8-70, 8-71): the same chain, but the cells react to the other edge of the clock (*ura*), so $Q_B Q_A$ counts 0, 1, 2, 3, 0, 1, …

The cells do not all change immediately, which shows when you have more of them (*celice se ne spremenijo vse takoj, kar se pozna, ko jih imaš več*).

| $A$ | $B$ | $C$ |
| :-: | :-: | :-: |
| 0 | 0 | 0 |
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 0 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |
| 1 | 1 | 1 |
| 0 | 0 | 0 |
| ⋮ | ⋮ | ⋮ |

A change from 1 to 0 affects the others (*sprememba iz 1 v 0 vpliva na druge*). Modulus (*modul*) $2^n$: with $n$ cells the counter counts $0 \dots 2^n - 1$ (here $n = 3$: 8 states).

#### Synchronous counter

| $A$ | $B$ | $C$ | $D$ |
| :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 1 |
| 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 0 | 1 | 1 |
| ⋮ | ⋮ | ⋮ | ⋮ |

$D$ toggles at every pulse, $C$ when $D = 1$, $B$ when $C D = 1$ and $A$ when $B C D = 1$:

![[Digital Circuits 11 synchronous counter.svg]]

All cells change at the same time (*vsi se istočasno spremenijo*).

#### Counter with reset

A cell with inputs $t$ (toggle), clock and $R$ (reset), realised with a JK cell:

| $R$ | $t$ | $D^1 q$ | $j$ | $k$ |
| :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | $q$ | 0 | 0 |
| 0 | 1 | $\bar{q}$ | 1 | 1 |
| 1 | 0 | 0 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |

$$j = \bar{R}t \qquad k = R \lor t$$

![[Digital Circuits 11 T cell with reset.svg]]

The counter from these cells: the first cell has $t = 1$, the AND gates are the same as in the synchronous counter, and all $R$ inputs are driven by an AND gate with inputs $A$ and $D$:

![[Digital Circuits 11 counter with reset.svg]]

### Shift register (*pomikalni register*)

D memory cells as a shift register (slides 8-72, 8-73): the input (*vhod*) $\to d$ of the first cell, $Q_A \to d$ of the second, $Q_B \to d$ of the third, all on the same clock. At every clock pulse each value moves one cell to the right (in the notes: the input 0 and $Q_A Q_B Q_C = 1, 0, 1$ become $0, 1, 0$).

Ring counter: four D cells in a chain; a NOR gate of $A$, $B$ and $C$ feeds the first cell:

| $A$ | $B$ | $C$ | $D$ |
| :-: | :-: | :-: | :-: |
| 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 0 | 0 | 1 |
| 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 |

![[Digital Circuits 11 ring counter.svg]]

### Model of a sequential circuit (*model sekvenčnega vezja*)

General model (slide 8-74): the decision circuit (*odločitveno vezje*) takes the inputs $\tilde{x}$ and gives the outputs $\tilde{z}$; the memory cells PC 1 … PC $r$ take $y_1 \dots y_r$ and feed back $D^1 y_1 \dots D^1 y_r$.

Example: a digital clock.

![[Digital Circuits 11 digital clock.svg]]

The oscillator runs at 32 768 Hz (with $10^{-5}$ written below it), the divider divides by $2^{15}$ (the wire after it is marked 10 in the notes), then a counter mod 10 and a counter mod 6, each with a decoder (*dekoder*) and a 7-segment display.

Variables of a sequential circuit (*opredelitev spremenljivk*, slide 8-75):

- vector of input variables (*vhodnih*): $\tilde{x} = [x_1, x_2, \dots, x_n]$
- vector of output variables (*izhodnih*): $\tilde{z} = [z_1, z_2, \dots, z_m]$
- vector of control variables (*krmilnih*): $\tilde{y} = [y_1, y_2, \dots, y_r]$
- vector of the outputs of the memory cells: $D^1\tilde{y} = [D^1 y_1, D^1 y_2, \dots, D^1 y_r]$

The decision circuit defines the functions (slide 8-76):

- output functions (*izhodne funkcije*): $\tilde{z} = f(\tilde{x}, D^{-1}\tilde{y})$
- control functions (*krmilne funkcije*): $\tilde{y} = h(\tilde{x}, D^{-1}\tilde{y})$

Synchronisation is done with the clock that enters the memory cells.

### Mathematical tools: partitions (*matematična orodja: particije*)

The set $Y = \{y_1, y_2, \dots, y_r\}$ can be divided into subsets. If we choose subsets $B_1, B_2, \dots, B_q$ such that

$$B_1 \cup B_2 \cup \dots \cup B_q = Y, \qquad B_i \cap B_j = \varnothing; \quad i \neq j$$

we get a partition (*particija*):

$$\pi = \{B_1, B_2, \dots, B_q\}$$

All elements must be covered, and each can be in only one subset (*vsi elementi morajo biti zavzeti in vsak je lahko samo v 1 podmnožici*).

![[Digital Circuits 11 partition.svg]]

For example (*npr.*), a 4-block partition (*4-bločna particija*) and a 2-block partition:

$$\pi = \{\overline{y_1, y_2, y_4},\ \overline{y_3, y_5, y_6},\ \overline{y_7},\ \overline{y_8, y_9}\} = \{B_1, B_2, B_3, B_4\}$$

$$\pi_p = \{\overline{y_1, y_2, y_3, y_4, y_5, y_6},\ \overline{y_7, y_8, y_9}\}$$

An element $B$ is a block. With $q$ blocks we have a $q$-block partition. Two operators are defined on partitions: product and sum.

**Product** of partitions is the intersection of blocks: every block intersected with every block (*vsak blok presek z vsakim blokom*):

$$\pi = \pi_i \cdot \pi_j = \pi_i\pi_j, \qquad B \in \pi, \qquad B = B_i \cap B_j; \quad B_i \in \pi_i,\ B_j \in \pi_j$$

**Sum** of partitions $\pi = \pi_i + \pi_j$: its blocks $B$ are the smallest subsets of $Y$ that contain whole blocks $B_i$ and $B_j$:

$$B_i \in \pi_i,\ B_j \in \pi_j,\ B \in \pi: \qquad B_i \cap B = B_i \ \text{ or } \ B_i \cap B = \varnothing, \qquad B_j \cap B = B_j \ \text{ or } \ B_j \cap B = \varnothing$$

Each block must be entirely inside or not inside at all (*mora biti cel noter ali pa ni noter*).

Example (*primer*):

$$Y = \{1, 2, 3, 4, 5, 6, 7, 8\}$$

$$\pi_i = \{\overline{1}, \overline{2, 3, 4}, \overline{5, 6, 7}, \overline{8}\}, \qquad \pi_j = \{\overline{1, 2}, \overline{3, 4}, \overline{5, 7}, \overline{6}, \overline{8}\}$$

$$\pi_i\pi_j = \{\overline{1}, \overline{2}, \overline{3, 4}, \overline{5, 7}, \overline{6}, \overline{8}\}, \qquad \pi_i + \pi_j = \{\overline{1, 2, 3, 4}, \overline{5, 6, 7}, \overline{8}\}$$

There are two special partitions:

- the partition of one (*particija enote*) $\pi_E$, which has all elements of $Y$ in one block
- the partition of zero (*particija niča*) $\pi_\varnothing$, where every element of $Y$ is its own block

For any partition $\pi$:

$$\pi_\varnothing\,\pi = \pi_\varnothing \qquad \pi_E\,\pi = \pi \qquad \pi_\varnothing + \pi = \pi \qquad \pi_E + \pi = \pi_E$$

## Questions

- [ ] Why does the ripple counter from slide 8-70 count up while the divider from slide 8-68 (the same chain, other clock edge) counts down?
- [ ] What modulus does the AND gate of $A$ and $D$ give in the counter with reset, and is that the mod 10 counter used in the digital clock?
- [ ] What does $10^{-5}$ under the oscillator mean (accuracy of the crystal?), and is the wire after the $2^{15}$ divider 1 Hz?
- [ ] What are partitions used for in sequential circuits (e.g. reducing the number of states)?

## Connections

- Course: [[Introduction to Digital Circuits]]
- Previous lecture: [[2026-12-10 - Edges of Functions and Memory Cells - 10]]: RS, T, D and JK memory cells, realising one cell with another, the D cell with pre-storage
- [[2026-12-03 - Demultiplexer, Multiplexer Realisation and Time Operators - 9]]: time operator $D^k$, edges
- [[2026-11-26 - Matrix Normal Forms, Encoder, Decoder and Multiplexer - 8]]: [[Decoder|decoder]] (used for the 7-segment display)
- [[2026-11-05 - Minimisation of Switching Functions - 5]]: [[Veitch Diagram|Veitch]] minimisation
- [[2026-11-16 - Graph of a Relation, Operations, Closures and Equivalence Relations - 7]] (Discrete structures): [[Partition|partitions]] and equivalence relations
- [[Sequential Circuit]], [[Memory Cell]], [[Counter]], [[Frequency Divider]], [[Shift Register]], [[Register]], [[Peirce Arrow]]

## Sources

- Notes from a classmate (handwriting on printed slides): [[Sources/introduction_to_digital_circuits/photoNotes/lectures/lecture 11.pdf|lecture 11]]
- Slides: [[Sources/introduction_to_digital_circuits/ODV.pdf#page=138|ODV]] (N. Zimic), chapter 8 *Sekvenčna vezja*: JK cell based on a D cell (PDF p. 138), asynchronous set and reset (p. 139), parallel data capture and frequency divider (pp. 140–141), counter (pp. 141–142), shift register (pp. 142–143), model of a sequential circuit (pp. 143–144); chapter 9 *Matematična orodja*: partitions (pp. 145–147)
