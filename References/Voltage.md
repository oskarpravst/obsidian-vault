---
type: "[[Concepts]]"
status: developed
aliases:
  - Napetost
  - Električna napetost
  - Electric potential
  - Potencial
---

# Voltage

## Definition

The **electric potential** (*potencial*) is the electric [[Potential Energy|potential energy]] of a test charge $e_2$ per unit charge:

$$V = \frac{W_{ep}}{e_2} \qquad [\text{V} - \text{volt}]$$

The **voltage** (*napetost*) between two points is the difference of potentials:

$$U = \Delta V = V(\vec{r}_2) - V(\vec{r}_1) = \frac{\Delta W_{ep}}{e_2} = -\int_{\vec{r}_1}^{\vec{r}_2} \vec{E}\cdot d\vec{r}$$

## Explanation

- The electric force is a [[Conservative Force|conservative force]], so a potential energy exists, $\Delta W_{ep} = -\int \vec{F}_e\cdot d\vec{r}$. Dividing by the test charge removes it and leaves a property of the field alone.
- **Convention** (*dogovor*): the potential far away is $0$, so everything is computed with respect to $\infty$. Only differences matter, as with height for gravitation.
- Potential of a point charge: $V = \frac{e}{4\pi\varepsilon_0 r}$. Potentials are scalars and **add** (no vectors needed).
- **Equipotential surfaces** (*ekvipotencialne ploskve*) connect points with the same $V$; moving along them costs no work, so they are perpendicular to the field lines (like contour lines on a map, *izohipse*).
- **Homogeneous field:** $U = Ed$, so $E = \frac{U}{d}$ (the unit of $E$ is V/m). Along the field the potential decreases.
- **Work on a charge:** moving the charge $e$ across the voltage $U$ takes the work $A = eU$.
- **Sign:** the lecture writes $U = \Delta V = -Ed$ for a step along the field and then uses the size $|E| = U/d$. The book gives the same: with the sign it is $-Ed$, without it $U = Ed$.

## Examples

**Capacitor** (Physics 7, 8): $U = Ed$ between the plates, $e = CU$, energy $W_e = \frac{1}{2}CU^2$ (see [[Capacitor]]).

**Battery** (Physics 6): the voltage in the specifications of a battery is a difference of potentials.

**Circuits** (Physics 8, vaje 10): Ohm's law $U = RI$, Kirchhoff's 2nd law $\sum U = 0$ around a loop.

**Induced voltage** (Physics 10): a changing magnetic flux creates a voltage $U_i = -\frac{d\Phi_m}{dt}$ ([[Faraday's Law]]).

## Connections

- [[2026-11-10 - Physical Pendulum, Waves and Electrostatics - 6]] — electric potential energy, potential and voltage, test charge (Physics)
- [[2026-11-17 - Electric Field, Gauss's Law and Capacitors - 7]] — equipotential surfaces, $\Delta V = -\int\vec{E}\cdot d\vec{r}$, voltage in a capacitor $U = Ed$ (Physics)
- [[2026-11-24 - Capacitor Energy, Electric Current and Semiconductors - 8]] — energy of a capacitor, Ohm's law $U = RI$, resistors in series and parallel (Physics)
- [[Electric Field]], [[Potential Energy]], [[Conservative Force]], [[Capacitor]], [[Ohm's Law]], [[Kirchhoff's Laws]], [[Faraday's Law]], [[Gradient]]

## Sources

- M. Ambrožič, I. Drevenšek Olenik, M. Vilfan, *Fizika* (FRI, 2015), 11.3 *Električna potencialna energija*: [[Sources/physics/FRI_Fizika.pdf#page=106|p. 106]]; 11.4 *Električni potencial*: [[Sources/physics/FRI_Fizika.pdf#page=108|p. 108]]; 11.5 *Ekvipotencialne ploskve*: [[Sources/physics/FRI_Fizika.pdf#page=116|p. 116]]; 11.6 *Električna napetost*: [[Sources/physics/FRI_Fizika.pdf#page=118|p. 118]]
