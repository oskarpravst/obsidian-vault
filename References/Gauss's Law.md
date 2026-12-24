---
type: "[[Concepts]]"
status: developed
aliases:
  - Gaussov zakon
  - Gaussov stavek
  - Gaussov izrek
---

# Gauss's Law

## Definition

**Gauss's law for the electric field** (*Gaussov zakon*, *Gaussov stavek*): the flux of $\varepsilon_0\vec{E}$ through any closed surface $S$ equals the charge inside it:

$$e = \oint_S (\varepsilon_0\vec{E})\cdot d\vec{S}$$

$d\vec{S}$ points along the **outer normal** (*zunanja normala*). $\vec{D} = \varepsilon_0\vec{E}$ is the density of the electric field (*gostota el. polja*).

## Explanation

- **Idea from the lecture:** the number of field lines is proportional to the charge, and $E$ is the number of field lines per unit area. For a sphere around a point charge, $(\varepsilon_0E)(4\pi r^2) = e$, which is just [[Coulomb's Law|Coulomb's law]]. Gauss's law says the same for any closed surface: we only count the field lines (*samo štejemo silnice*).
- Charges outside the surface do not count: their field lines go in and out again.
- It is useful when the problem has **symmetry** (sphere, cylinder, plane), so that $\vec{E}$ is constant and parallel or perpendicular to each part of the surface. Then $\vec{E}\cdot d\vec{S}$ is either $E\,dS$ or $0$, and the integral becomes a product.
- **Magnetic counterpart:** magnetic field lines are closed loops (no monopoles), so the magnetic flux through any closed surface is $0$. Ampère's law plays the same role for $\vec{B}$ as Gauss's law for $\vec{E}$.
- It is one of the four Maxwell equations.

## Examples

**One charged plate** (Physics 7): a cylinder through the plate; the mantle contributes nothing, both bases do: $e = 2\varepsilon_0ES_0 \implies E = \frac{\sigma}{2\varepsilon_0}$, with $\sigma = e/S_0$.

**Parallel-plate [[Capacitor|capacitor]]** (Physics 7): a cylinder with one base between the plates, the field passes only through the inner base: $E = \frac{\sigma}{\varepsilon_0}$. A cylinder around both plates holds $e = 0$, so the field outside is $0$.

**Charged cylinder** (book, p. 115): a coaxial cylinder of radius $r$ and length $d$ gives $E\cdot 2\pi rd = \frac{\mu d}{\varepsilon_0}$, so $E = \frac{\mu}{2\pi\varepsilon_0 r}$ ($\mu$ … charge per unit length).

## Connections

- [[2026-11-17 - Electric Field, Gauss's Law and Capacitors - 7]] — derivation from counting field lines, charged plate, capacitor (Physics)
- [[2026-12-01 - Magnetic Field, Ampère's Law and Lorentz Force - 9]] — Ampère's law as the magnetic counterpart (Physics)
- [[2026-12-22 - Power Transmission, LC Circuit, Maxwell's Correction and Electromagnetic Waves - 12]] — electric flux in Maxwell's correction of Ampère's law (Physics)
- [[Electric Field]], [[Coulomb's Law]], [[Capacitor]], [[Ampère's Law]], [[Magnetic Flux]], [[Integral]], [[Dot Product]]

## Sources

- M. Ambrožič, I. Drevenšek Olenik, M. Vilfan, *Fizika* (FRI, 2015), 11.4 *Električni potencial* (Gaussov stavek $\oint\vec{E}\cdot d\vec{S} = e/\varepsilon_0$, charged cylinder): [[Sources/physics/FRI_Fizika.pdf#page=114|p. 114–115]]; 16.1 *Magnetni pretok* (magnetic flux through a closed surface is $0$): [[Sources/physics/FRI_Fizika.pdf#page=163|p. 163]]
