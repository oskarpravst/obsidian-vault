---
type: "[[Concepts]]"
status: developed
aliases:
  - Impedanca
---

# Impedance

## Definition

**Impedance** (*impedanca*) is the extended notion of resistance (*razširjen pojem upora*) for alternating current: the ratio of voltage and current,

$$Z = \frac{U}{I}$$

computed with [[Complex Number|complex numbers]]. Its size gives $\frac{U_0}{I_0}$, and its argument gives the phase shift $\delta$ between voltage and current.

| Element | Impedance | Size $U_0/I_0$ | Phase shift |
|---|---|---|---|
| Resistor | $Z_R = R$ | $R$ | $\delta = 0$ (in phase) |
| Coil | $Z_L = i\omega L$ | $\omega L$ | $\delta = \frac{\pi}{2}$ (current lags) |
| Capacitor | $Z_C = \frac{1}{i\omega C}$ | $\frac{1}{\omega C}$ | $\delta = -\frac{\pi}{2}$ (current leads) |

## Explanation

- **Why complex numbers:** with real sines we would need the addition theorems (*adicijski izreki*). With [[Euler's Formula|Euler's formula]] we write $U^c = U_0e^{i\omega t}$, $I^c = I_0e^{i(\omega t - \delta)}$; a derivative becomes multiplication by $i\omega$, and $i = e^{i\pi/2}$ is a phase shift of $\frac{\pi}{2}$. The real quantity is the imaginary part (lecture, with $\sin$) or the real part (book, with $\cos$).
- **Coil:** $U = L\dot{I}$ gives $Z_L = i\omega L$. The impedance grows with frequency.
- **Capacitor:** $U = \frac{e}{C}$, and after one derivative $\dot{U} = \frac{I}{C}$, so $Z_C = \frac{1}{i\omega C}$. The impedance falls with frequency.
- **Power:** the average power is $\bar{P} = \frac{1}{2}U_0I_0\cos\delta$. On a coil and a capacitor $\cos\delta = 0$, so they use no average power; only resistors do.
- **Series connection** (book): impedances add as complex numbers, e.g. $|Z| = \sqrt{R^2 + \left(\omega L - \frac{1}{\omega C}\right)^2}$.
- **Filters** (*filtri*): because $Z_L$ and $Z_C$ depend on $\omega$, coils and capacitors are used to filter frequencies.

## Examples

**Coil, derived with real functions** (Physics 11): $I(t) = \frac{1}{L}\int U_0\sin(\omega t)\,dt = \frac{U_0}{\omega L}\sin\left(\omega t - \frac{\pi}{2}\right)$, so $Z_L = \omega L$ and $\delta = \frac{\pi}{2}$.

**The same with complex notation** (Physics 11): $U_0e^{i\omega t} = L\cdot i\omega I_0e^{i(\omega t - \delta)}$, so $\frac{U_0}{I_0}e^{i\delta} = i\omega L$.

## Connections

- [[2026-12-15 - Inductance, Alternating Current, Impedance and Transformer - 11]] — power in AC, $U_\text{eff}$, impedance of a resistor, coil and capacitor (Physics)
- [[2026-12-22 - Power Transmission, LC Circuit, Maxwell's Correction and Electromagnetic Waves - 12]] — impedances recalled for the LC circuit (Physics)
- [[2026-10-14 - Polar Form of Complex Numbers - 2]] — polar form and Euler's formula (Calculus)
- [[Complex Number]], [[Euler's Formula]], [[Alternating Current]], [[Capacitor]], [[Inductance]], [[Phase Shift]], [[Ohm's Law]], [[LC Circuit]]

## Sources

- M. Ambrožič, I. Drevenšek Olenik, M. Vilfan, *Fizika* (FRI, 2015), 17.1 *Izmenična napetost, tok in električna moč*: [[Sources/physics/FRI_Fizika.pdf#page=169|p. 169]]; 17.2 *Impedanca pri izmeničnem (sinusnem) toku* (complex notation, $Z_C = 1/i\omega C$, series RLC): [[Sources/physics/FRI_Fizika.pdf#page=171|p. 171–175]]
