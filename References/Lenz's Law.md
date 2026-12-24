---
type: "[[Concepts]]"
status: developed
aliases:
  - Lenzovo pravilo
  - Lenz's rule
---

# Lenz's Law

## Definition

**Lenz's rule** (*Lenzovo pravilo*): the direction of the induced current is such that the system opposes the change of the [[Magnetic Flux|magnetic flux]] (*smer induciranega toka je taka, da se sistem upira spremembi*). It is the minus sign in [[Faraday's Law|Faraday's law]]:

$$U_i = -\frac{d\Phi_m}{dt}$$

## Explanation

- The induced current creates its own, **induced magnetic field** $\vec{B}_i$. If the flux grows, $\vec{B}_i$ points against the external field; if the flux falls, it points along it. Either way it partly compensates the change.
- It follows from **conservation of energy**. The opposite situation would be a system that accelerates itself, and we would get energy from nothing (*energijo dobimo iz ničesar*).
- So in a generator we must always do mechanical work to get electrical energy.

## Examples

**Sliding bar** (Physics 10): pulling the bar makes the area and the flux grow. The induced current makes $\vec{B}_i$ opposite to the external field, and the force on the bar $\vec{F}_m = I\vec{L}\times\vec{B}$ points against $\vec{v}$. For uniform motion we must pull with $\vec{F}_z = -\vec{F}_m$.

**Coil** (Physics 11): a changing current through a coil changes its own flux $\Phi_m = LI$, so the coil gets the induced voltage $U_L = L\dot{I}$. How its sign fits with $U_i = -\dot{\Phi}_m$ is still an open question in the lecture.

## Connections

- [[2026-12-08 - Force Between Wires, Magnetic Materials and Induction - 10]] — the rule in words, sliding bar, energy from nothing (Physics)
- [[2026-12-15 - Inductance, Alternating Current, Impedance and Transformer - 11]] — signs in $U_i = -\dot{\Phi}_m$ and $U_L = L\dot{I}$ on a coil (Physics)
- [[Faraday's Law]], [[Magnetic Flux]], [[Electromagnetic Induction]], [[Lorentz Force]], [[Inductance]]

## Sources

- M. Ambrožič, I. Drevenšek Olenik, M. Vilfan, *Fizika* (FRI, 2015), 16.2 *Indukcija* (Lenzovo pravilo): [[Sources/physics/FRI_Fizika.pdf#page=164|p. 164]]
