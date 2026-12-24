---
type: "[[Concepts]]"
status: developed
aliases:
  - Magnetni pretok
---

# Magnetic Flux

## Definition

The **magnetic flux** (*magnetni pretok*) through a surface $\vec{S} = S\vec{n}$ in a homogeneous field $\vec{B}$:

$$\Phi_m = \vec{B}\cdot\vec{S} = BS\cos\varphi \qquad [\text{V s} = \text{T m}^2 = \text{Wb}]$$

For a non-homogeneous field we split the surface into small pieces and integrate:

$$\Phi_m = \int_S \vec{B}\cdot d\vec{S}$$

## Explanation

- It counts the **number of field lines through the surface** (*št. silnic skozi ploskev*).
- Only the component of $\vec{B}$ perpendicular to the surface counts ([[Dot Product|dot product]]): $\varphi = 0$ ($\vec{n}\parallel\vec{B}$) gives the maximum, $\varphi = \frac{\pi}{2}$ gives $0$.
- **Coil with $N$ turns:** the "topological trick", an $N$ times larger area: $\Phi_m = NBS_1$.
- **Inductance:** in a coil the flux is proportional to its own current, $\Phi_m = LI$, with $L = \mu\mu_0\frac{N^2S_1}{l}$.
- Magnetic field lines are closed loops, so the flux through a **closed** surface is always $0$ (compare [[Gauss's Law|Gauss's law]] for $\vec{E}$).
- It matters because of **induction**: a change of the flux, whatever causes it ($B$, $S$ or the angle), induces a voltage, $U_i = -\frac{d\Phi_m}{dt}$ ([[Faraday's Law]]).

## Examples

**Rotating loop** (Physics 10): a loop rotating in the Earth's field changes $\varphi$ and so the flux.

**Sliding bar** (Physics 10): $\Phi_m = BL(a + vt)$ grows with time, so $U_i = -BLv$.

**Generator** (Physics 11): a magnet rotating under a coil makes $\Phi_m \propto \cos(\omega t)$, which induces the alternating voltage $U_i = NS_1B\omega\sin(\omega t)$.

**Transformer** (Physics 11): both coils share the same flux in the iron core, so $\frac{U_1}{N_1} = \frac{U_2}{N_2}$.

## Connections

- [[2026-12-08 - Force Between Wires, Magnetic Materials and Induction - 10]] — definition, unit, flux through a coil, Faraday's law (Physics)
- [[2026-12-15 - Inductance, Alternating Current, Impedance and Transformer - 11]] — $\Phi_m = LI$, generator, transformer (Physics)
- [[2026-12-22 - Power Transmission, LC Circuit, Maxwell's Correction and Electromagnetic Waves - 12]] — transformer, Faraday's law in electromagnetic waves (Physics)
- [[Faraday's Law]], [[Lenz's Law]], [[Electromagnetic Induction]], [[Magnetic Field]], [[Inductance]], [[Transformer]], [[Gauss's Law]], [[Dot Product]]

## Sources

- M. Ambrožič, I. Drevenšek Olenik, M. Vilfan, *Fizika* (FRI, 2015), 16.1 *Magnetni pretok*: [[Sources/physics/FRI_Fizika.pdf#page=163|p. 163]]; 16.2 *Indukcija*: [[Sources/physics/FRI_Fizika.pdf#page=164|p. 164–165]]
