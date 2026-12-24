---
type: "[[Concepts]]"
status: developed
aliases:
  - Kondenzator
  - Ploščati kondenzator
  - Capacitance
  - Kapaciteta
---

# Capacitor

## Definition

A **capacitor** (*kondenzator*) is a device that stores charge: two metal plates close together that do not touch. Connected to a voltage $U$, the plates get the charges $+e$ and $-e$. The **capacitance** (*kapaciteta*) is

$$C = \frac{e}{U} \qquad \left[\frac{\text{As}}{\text{V}} = \text{F}\right] \text{ (farad)}$$

For a **parallel-plate capacitor** (*ploščati kondenzator*) with plate area $S$, distance $d$ and a dielectric $\varepsilon$ between the plates:

$$C = \frac{\varepsilon\varepsilon_0 S}{d}$$

## Explanation

- From [[Gauss's Law|Gauss's law]]: between the plates the field is homogeneous, $E = \frac{\sigma}{\varepsilon\varepsilon_0}$, and outside it is $0$. The voltage is $U = Ed$; inserting it into $e = \varepsilon\varepsilon_0SE$ gives $C$.
- A **dielectric** (*dielektrik*) polarizes and weakens the field by $\varepsilon$, so the same charge gives a smaller voltage and $C$ grows by $\varepsilon$.
- **Energy:** charging one small charge $de$ at a time costs $\frac{e_p}{C}de$; summing gives
  $$W_e = \frac{1}{2}\frac{e^2}{C} = \frac{1}{2}CU^2$$
  This energy is stored **in the field** with the density $w_e = \frac{1}{2}\varepsilon\varepsilon_0E^2$ (like a spring, $\frac{1}{2}kx^2$).
- **Combining** (*vezava*):
  - parallel: the same $U$, charges add, $C = C_1 + C_2$
  - series: by influence every capacitor has the same charge, voltages add, $\frac{1}{C} = \frac{1}{C_1} + \frac{1}{C_2}$
- **In alternating current** a capacitor has the [[Impedance|impedance]] $Z_C = \frac{1}{i\omega C}$: the current leads the voltage by $\frac{\pi}{2}$, and the average power is $0$.

## Examples

**Capacitor network** (vaje 10, task 10.3): $U = 7$ V, reduced step by step to $C_N = \frac{4}{7}\ \mu$F; the charge on one capacitor follows from the loop $U = \frac{e_{12}}{C_{12}} + \frac{e_3}{C_3}$.

**LC circuit** (Physics 12): a charged capacitor connected to a coil gives $\ddot{q} + \frac{1}{LC}q = 0$, i.e. [[Harmonic Oscillation|harmonic oscillation]] with $\omega = \frac{1}{\sqrt{LC}}$; the energy swings between the capacitor and the coil.

## Connections

- [[2026-11-17 - Electric Field, Gauss's Law and Capacitors - 7]] — field of the plates, $U = Ed$, $C = \varepsilon\varepsilon_0S/d$, parallel connection (Physics)
- [[2026-11-24 - Capacitor Energy, Electric Current and Semiconductors - 8]] — series connection, energy $W_e = \frac{1}{2}CU^2$, energy density (Physics)
- [[2026-12-15 - Inductance, Alternating Current, Impedance and Transformer - 11]] — impedance $Z_C = \frac{1}{i\omega C}$ (Physics)
- [[2026-12-22 - Power Transmission, LC Circuit, Maxwell's Correction and Electromagnetic Waves - 12]] — LC circuit, "current" in the capacitor in Maxwell's correction (Physics)
- [[Electric Field]], [[Voltage]], [[Gauss's Law]], [[Dielectric]], [[Impedance]], [[LC Circuit]], [[Harmonic Oscillation]]

## Sources

- M. Ambrožič, I. Drevenšek Olenik, M. Vilfan, *Fizika* (FRI, 2015), 12.1 *Električni kondenzator*: [[Sources/physics/FRI_Fizika.pdf#page=119|p. 119]]; 12.2 *Energija kondenzatorja in električnega polja*: [[Sources/physics/FRI_Fizika.pdf#page=123|p. 123]]; 12.4 *Dielektričnost in polarizacija*: [[Sources/physics/FRI_Fizika.pdf#page=130|p. 130]]; 17.2 *Impedanca*: [[Sources/physics/FRI_Fizika.pdf#page=171|p. 171–172]]
