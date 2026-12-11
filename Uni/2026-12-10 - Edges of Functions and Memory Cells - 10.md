---
type: "[[Lectures]]"
course: "[[Introduction to Digital Circuits]]"
date: 2026-12-10
week: "10"
---

# 2026-12-10 - Edges of Functions and Memory Cells

## Main Idea

The lecture continued with [[Sequential Circuit|sequential circuits]] (*sekvenčna vezja*), moving from edges to memory:

- **Edges of functions** (*fronte funkcij*): the rising or falling edge of $x_1 x_2$, $x_1 \lor x_2$, $a \nabla b$ and $a \to b$ is read from the truth table. Every change of the inputs that changes the function value gives one term. Edges are important for synchronising counters.
- **State diagram** (*diagram prehajanja stanj*): circles are states, arrows are transitions, and the condition is written above the arrow.
- **Memory** (*pomnjenje*): two inverters in a loop hold a stable state. Extending this gives the [[Memory Cell|memory cells]] (*pomnilne celice*). Each cell is described by its truth table, the equation for $D^1 q$ (the next state) and a state diagram:
  - **RS**: $D^1 q = s \lor \bar{r} q$, with $rs = 0$ (the input $r = s = 1$ is avoided)
  - **T** (trigger): $D^1 q = \bar{t} q \lor t \bar{q}$
  - **D** (delay): $D^1 q = d$
  - **JK**: $D^1 q = q \bar{k} \lor \bar{q} j$
- **Synchronous memory cells** (*sinhrone pomnilne celice*): a clock pulse (*urin impulz*) decides when the state may change.
- **Realising one cell with another**: a JK cell from an RS cell, an RS cell from a T cell, and an RS cell from a D cell. The input functions come from the excitation table and [[Veitch Diagram|Veitch]] minimisation.
- **Memory cell with pre-storage** (*pomnilna celica s predpomnjenjem*): two clocked D cells in a row. The output changes only on the falling edge of the clock.

## Notes

### Edges of functions (*fronte funkcij*)

![[Digital Circuits 10 edges of x and x negated.svg]]

The rising edge of $\bar{x}$ happens exactly when $x$ falls. So:

$$'\bar{x} = x'$$

#### Rising edge of a conjunction

![[Digital Circuits 10 AND gate.svg]]

| $x_1$ | $x_2$ | $x_1 x_2$ |
| :-: | :-: | :-: |
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

$'(x_1 x_2)$: there are 3 changes (*3 možnosti spremembe*) from 0 to 1. Rows 00, 01 and 10 can each go to 11:

$$'(x_1 x_2) = x_1\, 'x_2 \lor 'x_1\, x_2 \lor 'x_1\, 'x_2$$

#### Falling edge of a disjunction

| $x_1$ | $x_2$ | $x_1 \lor x_2$ |
| :-: | :-: | :-: |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

$(x_1 \lor x_2)'$: rows 01, 10 and 11 can each go to 00:

$$(x_1 \lor x_2)' = \bar{x}_1\, x_2' \lor x_1'\, \bar{x}_2 \lor x_1'\, x_2'$$

#### Falling edge of [[Exclusive Or|XOR]]

$$(a \nabla b)' = (a \bar{b} \lor \bar{a} b)' \dots$$

It is easier to do this with the truth table (*lažje preko pravilnostne tabele*):

| $a$ | $b$ | $a \nabla b$ |
| :-: | :-: | :-: |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

The value falls from 01 or 10 to 00, or from 01 or 10 to 11:

$$(a \nabla b)' = \bar{a}\, b' \lor a'\, \bar{b} \lor 'a\, b \lor a\, 'b$$

#### Rising edge of [[Implication|implication]]

| $a$ | $b$ | $a \to b$ |
| :-: | :-: | :-: |
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

The only 0 is in row 10, and it can change to 00, 01 or 11:

$$'(a \to b) = a'\, \bar{b} \lor a'\, 'b \lor a\, 'b$$

Edges are important for synchronising counters (*sinhronizacija števcev*).

### State diagram (*diagram prehajanja stanj*)

![[Digital Circuits 10 state diagram example.svg]]

- states: circles (*krogi*)
- transitions (*prehodi*): arrows, a change (*sprememba*) of state
- the conditions (*pogoji*) are written above the arrow

In the example, PA and K are the states, "end of class" (*konec ure*) is the condition for PA → K, and the loop on PA means that we stay in the same state.

### Memory (*pomnjenje*)

![[Digital Circuits 10 two inverters loop.svg]]

Two inverters in a loop are in a stable state (*stabilno stanje*), but we don't know which one (the outputs are either 0, 1 or 1, 0). This is a kind of memory.

### RS memory cell (*RS pomnilna celica*)

The loop built from two [[Peirce Arrow|NOR]] gates, with inputs $s$ and $r$, is stable:

![[Digital Circuits 10 NOR RS cell.svg]]

| $a$ | $b$ | $a \downarrow b$ |
| :-: | :-: | :-: |
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

With $a = 0$: $a \downarrow b = \bar{b}$. $q$ is the internal variable (*notranja spremenljivka*).

| $r$ | $s$ | $q$ | $D^1 q$ | |
| :-: | :-: | :-: | :-: | :-- |
| 0 | 0 | 0 | 0 | memory ($q$ does not change, *pomnenje*) |
| 0 | 0 | 1 | 1 | |
| 0 | 1 | 0 | 1 | set to 1 (*postavi na 1*) |
| 0 | 1 | 1 | 1 | |
| 1 | 0 | 0 | 0 | set to 0 (*postavi na 0*) |
| 1 | 0 | 1 | 0 | |
| 1 | 1 | 0 | X | avoided (*izogibamo*) |
| 1 | 1 | 1 | X | |

We avoid $r = s = 1$: with randomness we have problems (*z naključnostjo imamo težave*). In short:

| $r$ | $s$ | $D^1 q$ |
| :-: | :-: | :-: |
| 0 | 0 | $q$ |
| 0 | 1 | 1 |
| 1 | 0 | 0 |
| 1 | 1 | X |

Minimisation with a Veitch diagram:

![[Digital Circuits 10 RS Veitch.svg]]

$$D^1 q = s \lor \bar{r} q \qquad rs = 0$$

![[Digital Circuits 10 RS cell AND OR circuit.svg]]

The same equation written with time:

$$q(t + 1) = \bar{r}\, q(t) \lor s$$

![[Digital Circuits 10 RS state diagram.svg]]

### T (trigger) memory cell (*T pomnilna celica*)

| $t$ | $q$ | $D^1 q$ | |
| :-: | :-: | :-: | :-- |
| 0 | 0 | 0 | memory (*pomnjenje*) |
| 0 | 1 | 1 | |
| 1 | 0 | 1 | change (*sprememba*) |
| 1 | 1 | 0 | |

| $t$ | $D^1 q$ |
| :-: | :-: |
| 0 | $q$ |
| 1 | $\bar{q}$ |

$$D^1 q = \bar{t} q \lor t \bar{q}$$

![[Digital Circuits 10 T cell.svg]]

### D memory cell (*D pomnilna celica*)

$$D^1 q = d$$

The output equals the input, but in the next moment: a delay (*zakasnitev*).

![[Digital Circuits 10 D cell.svg]]

### JK memory cell (*JK pomnilna celica*)

| $j$ | $k$ | $D^1 q$ |
| :-: | :-: | :-: |
| 0 | 0 | $q$ |
| 0 | 1 | 0 |
| 1 | 0 | 1 |
| 1 | 1 | $\bar{q}$ |

After minimisation (*po minimizaciji*):

$$D^1 q = q \bar{k} \lor \bar{q} j$$

![[Digital Circuits 10 JK circuit.svg]]

![[Digital Circuits 10 JK state diagram.svg]]

### Synchronous memory cells (*sinhrone pomnilne celice*)

The clock pulse (*urin impulz*) tells when things change: it tells what $D^1$ is, the next moment (*naslednji trenutek*).

- low (*nizek*) → memory
- high (*visok*) → something happens

This turns an asynchronous cell into a synchronous one. A faster clock pulse makes things happen faster.

### Realising a JK cell with an RS memory cell (*realizacija JK celice z RS pomnilno celico*)

The building block (*gradnik*) is the RS cell. The inputs $j, k$ and the state $q$ determine what goes into $r$ and $s$:

![[Digital Circuits 10 JK from RS block.svg]]

The RS cell, and which $r, s$ cause each change of $q$ ($*$ = either value):

| $r$ | $s$ | $q$ | $D^1 q$ |
| :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | X |
| 1 | 1 | 1 | X |

| $q$ | $D^1 q$ | $r$ | $s$ |
| :-: | :-: | :-: | :-: |
| 0 | 0 | $*$ | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | $*$ |

For every row of the JK table we look up which $r$ and $s$ cause the change from $q$ to $D^1 q$:

| $j$ | $k$ | $q$ | $D^1 q$ | $f_1$ | $f_2$ |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | X | 0 |
| 0 | 0 | 1 | 1 | 0 | X |
| 0 | 1 | 0 | 0 | X | 0 |
| 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 | X |
| 1 | 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 1 | 0 | 1 | 0 |

$$f_1(j, k, q) = k q \qquad f_2(j, k, q) = j \bar{q}$$

![[Digital Circuits 10 JK from RS circuit.svg]]

### Realising an RS cell with a T cell (*realizacija RS s T*)

| $t$ | $q$ | $D^1 q$ |
| :-: | :-: | :-: |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

$t$ is 1 exactly when $q$ changes:

| $q$ | $D^1 q$ | $t$ |
| :-: | :-: | :-: |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

| $r$ | $s$ | $q$ | $D^1 q$ | $f(r, s, q)$ |
| :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | X | X |
| 1 | 1 | 1 | X | X |

Minimisation (*minimizacija*):

$$f(r, s, q) = r q \lor s \bar{q}$$

![[Digital Circuits 10 RS from T circuit.svg]]

The gates are labelled *dec.* in the notes and the T cell *pom* (memory, *pomnjenje*).

### Realising an RS cell with a D cell

What about the D memory cell (*kaj pa z D pom. celico?*) $D^1 q = d$, so the input function is just the next state:

| $r$ | $s$ | $q$ | $D^1 q$ | $f(r, s, q)$ |
| :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 1 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | X | X |
| 1 | 1 | 1 | X | X |

With a JK cell we don't need the feedback connections (*povratne vezave*), because they are already inside the JK cell.

### Playing with the clock (*pozabavajmo se z uro*)

A D cell with a clock input $u$:

$$D^1 q = u d \lor \bar{u} q$$

| $u$ | $d$ | $D^1 q$ |
| :-: | :-: | :-: |
| 0 | 0 | $q$ |
| 0 | 1 | $q$ |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

This is a latch (*zatič*).

### Memory cell with pre-storage (*pomnilna celica s predpomnjenjem*)

![[Digital Circuits 10 D cell with pre-storage.svg]]

It changes on the edge of the clock pulse (*spremeni ob fronti urinega impulza*).

| $d$ | $u$ | $D^1 q$ | |
| :-: | :-: | :-: | :-- |
| 0 | 0 | $q$ | |
| 0 | 1 | $q$ | |
| 1 | 0 | $q$ | |
| 1 | 1 | $q$ | |
| 0 | ↑ | $q$ | |
| 1 | ↑ | $q$ | |
| 0 | ↓ | 0 | sensitive only to the falling edge |
| 1 | ↓ | 1 | (*občutljiva samo na zadnjo fronto*) |

Why is this interesting? If the pulse is short, we will miss it (*če impulz je kratek ga bomo zgrešili*).

Symbols: a D cell with a clock input $u$, a cell that reacts to the rising edge (triangle), and one that reacts to the falling edge (triangle with a bubble):

![[Digital Circuits 10 D cell symbols.svg]]

State diagram, where the state is $y = (q_1, q)$ ($q_1$ is the first cell, $q$ the output):

![[Digital Circuits 10 D cell with pre-storage state diagram.svg]]

## Questions

- [ ] Why would a short clock pulse be missed (*če je impulz kratek, ga bomo zgrešili*), and how does the cell with pre-storage solve this?

## Connections

- Course: [[Introduction to Digital Circuits]]
- Previous lecture: [[2026-12-03 - Demultiplexer, Multiplexer Realisation and Time Operators - 9]] (time operator $D^k$, edges $'x$ and $x'$)
- [[2026-11-05 - Minimisation of Switching Functions - 5]] and [[2026-11-12 - Minimal Conjunctive Form, Incompletely Specified and Symmetric Functions - 6]]: Veitch minimisation with don't cares (X), used for the cell equations
- [[Sequential Circuit]], [[Memory Cell]], [[State Diagram]], [[Veitch Diagram]], [[Truth Table]], [[Exclusive Or]], [[Peirce Arrow]], [[Implication]]

## Sources

- Handwritten notes: [[Sources/introduction_to_digital_circuits/photoNotes/lectures/lecture 10.pdf|lecture 10]]
- Slides: [[Sources/introduction_to_digital_circuits/ODV.pdf#page=112|ODV]] (N. Zimic), chapter 8 *Sekvenčna vezja*: edges of functions (PDF pp. 112–113), state diagram (p. 114), simple memory cells and the RS cell (pp. 115–118), T cell (pp. 119–120), D cell (pp. 120–121), JK cell (pp. 122–123), synchronous memory cells (pp. 124–126), JK from RS (pp. 126–128), RS from T (pp. 128–130), cells with pre-storage (pp. 130–135)
- Script: [[Sources/introduction_to_digital_circuits/ODV_skripta.pdf#page=53|ODV skripta]], chapter 8: sequential circuits and simple memory cells (PDF pp. 53–60)
