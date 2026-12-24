---
type: "[[Concepts]]"
status: developed
aliases:
  - Električno polje
  - Electric field strength
  - Jakost električnega polja
---

# Electric Field

## Definition

A charge changes the space around itself: it creates an **electric field** (*električno polje*), and another charge feels this change. The **electric field strength** (*jakost električnega polja*) is the force on a test charge $e_2$ per unit charge:

$$\vec{E} = \frac{\vec{F}_e}{e_2} \qquad \left[\frac{\text{V}}{\text{m}}\right], \qquad \vec{F}_e = e\vec{E}$$

Field of a point charge $e$ (from [[Coulomb's Law|Coulomb's law]]):

$$\vec{E} = \frac{e}{4\pi\varepsilon_0 r^2}\,\frac{\vec{r}}{r}$$

## Explanation

- The field replaces **action at a distance** (*delovanje na daljavo*): the charge $e_1$ is the **source of the field** (*izvor polja*). A particle does not feel its own field.
- **[[Superposition]]:** the fields of several sources add as vectors, $\vec{E} = \vec{E}_1 + \vec{E}_2 + \dots$
- **Field lines** (*silnice*) come out of positive charges and end on negative ones; the force is tangent to the field line. The number of field lines is proportional to the charge, which is [[Gauss's Law|Gauss's law]].
- **Equipotential surfaces** (*ekvipotencialne ploskve*) are always perpendicular to the field lines. The field and the potential are linked by $\Delta V = -\int \vec{E}\cdot d\vec{r}$ (see [[Voltage]]), and in the other direction by the gradient, $\vec{E} = -\nabla V$.
- **Homogeneous field** (*homogeno polje*): parallel field lines, the same force everywhere (e.g. inside a [[Capacitor|capacitor]], $E = U/d$).
- **In a metal** the charges move to the surface, so there is no field inside and the surface is an equipotential surface (Faraday cage). **In an insulator** the molecules polarize and weaken the field by the dielectric constant $\varepsilon \geq 1$: $E = \frac{e}{4\pi\varepsilon\varepsilon_0 r^2}$.
- The field stores energy with the density $w_e = \frac{1}{2}\varepsilon\varepsilon_0E^2$, and this energy can travel through space as an [[Electromagnetic Wave|electromagnetic wave]].

## Examples

**Electric dipole in a homogeneous field** (Physics 7): the forces on $+e$ and $-e$ cancel, but the [[Torque|torque]] does not: $\vec{M} = \vec{p}_e \times \vec{E}$, with energy $W_e = -\vec{p}_e\cdot\vec{E}$ (microwave oven).

**Charged plate and capacitor** (Physics 7): with Gauss's law one plate gives $E = \frac{\sigma}{2\varepsilon_0}$, two oppositely charged plates give $E = \frac{\sigma}{\varepsilon_0}$ between them and $0$ outside.

## Connections

- [[2026-11-10 - Physical Pendulum, Waves and Electrostatics - 6]] — Coulomb's law, potential energy and potential, built by analogy with gravitation (Physics)
- [[2026-11-17 - Electric Field, Gauss's Law and Capacitors - 7]] — definition, superposition, field lines, equipotential surfaces, dipole, metals and insulators (Physics)
- [[2026-11-24 - Capacitor Energy, Electric Current and Semiconductors - 8]] — energy density of the field $w_e = \frac{1}{2}\varepsilon\varepsilon_0E^2$, Ohm's law $\vec{j}_e = \vec{E}/\zeta$ (Physics)
- [[Coulomb's Law]], [[Gauss's Law]], [[Voltage]], [[Capacitor]], [[Electric Charge]], [[Superposition]], [[Electric Dipole]], [[Dielectric]], [[Magnetic Field]]

## Sources

- M. Ambrožič, I. Drevenšek Olenik, M. Vilfan, *Fizika* (FRI, 2015), 11.2 *Električno polje*: [[Sources/physics/FRI_Fizika.pdf#page=104|p. 104]]; 11.4 *Električni potencial* ($\vec{E} = -\nabla V$): [[Sources/physics/FRI_Fizika.pdf#page=108|p. 108]]; 12.4 *Dielektričnost in polarizacija*: [[Sources/physics/FRI_Fizika.pdf#page=130|p. 130]]
