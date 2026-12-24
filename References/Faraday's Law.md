---
type: "[[Concepts]]"
status: developed
aliases:
  - Faradayev zakon
  - Indukcijski zakon
  - Faraday's law of induction
---

# Faraday's Law

## Definition

**Faraday's law of induction** (*indukcijski oz. Faradayev zakon*): a changing [[Magnetic Flux|magnetic flux]] through a loop induces the voltage

$$U_i = -\dot{\Phi}_m = -\frac{d\Phi_m}{dt}$$

The minus sign is [[Lenz's Law|Lenz's rule]]: the induced current opposes the change of the flux.

## Explanation

- Only the **change** of the flux matters, and **how fast** it changes. It does not matter what changes: the field $B$, the area $S$ or the angle between them.
- Mechanical work → electrical work (*mehansko delo → električno*): this is how generators and power stations work.
- Units: $\frac{\text{V s}}{\text{s}} = \text{V}$.
- **Coil:** $\Phi_m = LI$, so a changing current through the coil induces a voltage on the coil itself, $U_L = L\dot{I}$. It is there because of induction, not because of Ohm's law; for a constant current it is $0$.
- **Maxwell:** a changing magnetic field makes an electric field, and (Maxwell's correction of Ampère's law) a changing electric field makes a magnetic field. Together they sustain each other and give the [[Electromagnetic Wave|electromagnetic wave]].

## Examples

**Sliding bar** (Physics 10): a bar of length $L$ slides with velocity $v$ on rails in a homogeneous field. $\Phi_m = BL(a + vt)$, so

$$U_i = -BLv, \qquad I = \frac{U_i}{R}$$

The force on the bar $\vec{F}_m = I\vec{L}\times\vec{B}$ opposes the motion, so we must pull with $\vec{F}_z = -\vec{F}_m$: we supply mechanical work.

**Generator** (Physics 11): a magnet rotating uniformly under a coil gives $\Phi_m = NS_1B\cos(\omega t)$ and

$$U_i = NS_1B\omega\sin(\omega t) = U_0\sin(\omega t)$$

the alternating voltage. Three coils at $120°$ give three-phase current.

**Practical uses** (Physics 10): reading cassettes, hard disks and bank cards.

## Connections

- [[2026-12-08 - Force Between Wires, Magnetic Materials and Induction - 10]] — the law, Lenz's rule, sliding bar, uses (Physics)
- [[2026-12-15 - Inductance, Alternating Current, Impedance and Transformer - 11]] — coil, inductance, $U_L = L\dot{I}$, generator, transformer (Physics)
- [[2026-12-22 - Power Transmission, LC Circuit, Maxwell's Correction and Electromagnetic Waves - 12]] — together with Maxwell's correction gives the electromagnetic wave (Physics)
- [[Magnetic Flux]], [[Lenz's Law]], [[Electromagnetic Induction]], [[Inductance]], [[Alternating Current]], [[Transformer]], [[Lorentz Force]], [[Electromagnetic Wave]], [[Derivative]]

## Sources

- M. Ambrožič, I. Drevenšek Olenik, M. Vilfan, *Fizika* (FRI, 2015), 16.2 *Indukcija* ($U_i = -d\Phi_m/dt$, sliding bar $d\Phi/dt = Bbv$): [[Sources/physics/FRI_Fizika.pdf#page=164|p. 164–165]]
