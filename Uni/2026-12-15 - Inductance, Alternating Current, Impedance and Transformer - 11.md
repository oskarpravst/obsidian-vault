---
type: "[[Lectures]]"
course: "[[Physics]]"
date: 2026-12-15
week: "11"
---

# 2026-12-15 - Inductance, Alternating Current, Impedance and Transformer

## Main Idea

The lecture applies [[Faraday's Law|Faraday's law]] to a coil. The flux through a coil is proportional to the current through it, $\Phi_m = LI$, where $L = \mu\mu_0\frac{N^2 S_1}{l}$ is the [[Inductance|inductance]] (*induktivnost*) of the coil, measured in henry (H). A changing current induces the voltage $U_L = L\dot{I}$ on the coil, and the work needed to build up the current is stored as magnetic energy $W_m = \frac{1}{2}LI^2$, with energy density $w_m = \frac{1}{2}\frac{B^2}{\mu\mu_0}$. A magnet rotating uniformly under a coil changes the flux as $\cos(\omega t)$ and so induces an [[Alternating Current|alternating voltage]] (*izmenična napetost*) $U_i = U_0\sin(\omega t)$: this is a generator (mechanical → electrical energy). Modern generators use three coils at $120°$ (three-phase current). With a phase shift $\delta$ between voltage and current the average power is $\bar{P} = \frac{1}{2}U_0I_0\cos\delta$, which leads to the effective voltage $U_\text{eff} = U_0/\sqrt{2}$. [[Impedance]] (*impedanca*) extends the idea of resistance: $Z_R = R$ ($\delta = 0$), $Z_L = i\omega L$ ($\delta = \frac{\pi}{2}$) and $Z_C = \frac{1}{i\omega C}$ ($\delta = -\frac{\pi}{2}$), most easily computed with [[Complex Number|complex notation]]. Coils and capacitors use no average power. Finally, the [[Transformer|transformer]]: two coils on an iron core share the same flux, so $U_2 = \frac{N_2}{N_1}U_1$ and $I_2 = \frac{N_1}{N_2}I_1$.

## Notes

### Coil: inductance and energy (*tuljava: induktivnost in energija*)

Induction in a coil (*indukcija v tuljavi*), Faraday:

$$U_i = -\dot{\Phi}_m$$

What is $\Phi_m$ in a coil (*$\Phi_m$ v tuljavi?*)? $S_1$ is the cross-section of one loop (*presek 1 zanke*), the coil has length $l$ and $N$ turns.

![[Physics 11 coil flux.svg]]

Through one loop (*skozi 1 zanko*):

$$\Phi_1 = B\cdot S_1$$

$$\Phi_m = N\cdot\Phi_1 = N\cdot B\cdot S_1$$

This is the topological trick (*topološki trik*): "an $N$ times larger area" (*$N$ krat večja ploščina*).

The magnetic field coming out of the coil (*mag. polje izhaja iz tuljave*):

$$|\vec{B}| = B = \mu\mu_0\frac{NI}{l}$$

So

$$\Phi_m = N\cdot\mu\mu_0\frac{NI}{l}\cdot S_1 = \underbrace{\mu\mu_0\frac{N^2 S_1}{l}}_{L}\cdot I$$

$$\boxed{\Phi_m = L\cdot I}, \qquad L = \mu\mu_0\frac{N^2 S_1}{l} \quad \text{... inductance of the coil (\textit{induktivnost tuljave})}$$

with the unit $\left[\frac{\mathrm{V\,s}}{\mathrm{A}}\right] = \mathrm{H}$, henry.

We get (*dobimo*):

$$U_i = U_L = \dot{\Phi}_m$$

$$U_L = L\cdot\dot{I}$$

$U_L$ is the voltage on the coil (*napetost na tuljavi*): because the current through the coil changes, a voltage appears (*zaradi spreminjanja toka skozi tuljavo se pojavi napetost*). It is there because of induction, not because of Ohm's law (*zaradi indukcije, ne zaradi Ohmovega zakona*). If the current is constant, the voltage is 0 (*če je tok konstanten, je napetost 0*).

**Power is used on the coil** (*na tuljavi se porablja moč*):

$$P = U_L\cdot I = L\cdot\dot{I}\,I \qquad \Leftarrow I(t)$$

similar to the derivation of the kinetic energy (*podobno kot izpeljava za kinetično energijo*). In the time $t$ the coil "uses" (*porabi*) $P\cdot t = A_m$ (magnetic work / energy — *mag. delo / energija*):

$$A_m = \int_0^t P\,dt = \int_0^t L\,\dot{I}\,I\,dt$$

Since

$$\frac{d}{dt}\left(\frac{1}{2}I^2(t)\right) = \frac{2}{2}I(t)\cdot\dot{I}(t),$$

we reverse the operation (*obrnemo operacijo*):

$$\int_0^t I(t)\,\dot{I}(t)\,dt = \frac{1}{2}I^2(t)$$

$$A_m = \frac{1}{2}LI^2 - 0$$

Was this used up (for heating) or stored (*ali se je to porabilo (za gretje) ali se je shranilo?*)? The energy does not go into heating (*energija se ne shrani v gretje*): the coil acts as a store of energy (*tuljava kot energija*), it goes into the magnetic internal energy (*to gre v magnetno notranjo energijo*):

$$\boxed{W_m = \frac{1}{2}LI^2}$$

$W_m$ can be got back (*$W_m$ lahko dobimo nazaj*): by Lenz's rule we get the current back (*po Lenzevem pravilu dobimo tok nazaj*).

![[Physics 11 coil energy.svg]]

Written with the flux:

$$W_m = \frac{1}{2}LI^2 = \frac{1}{2}\frac{\Phi_m^2}{L}$$

$$W_m = \frac{1}{2}\frac{B^2N^2S_1^2}{\mu\mu_0\frac{N^2S_1}{l}} = \frac{1}{2}\frac{B^2}{\mu\mu_0}\underbrace{(S_1\cdot l)}_{V_\text{coil}}$$

The same trick (*isti trik*): we introduce the **density of the magnetic energy** (*vpeljemo gostoto mag. energije*), the energy of the magnetic field (*energija mag. polja*):

$$w_m = \frac{W_m}{V} = \frac{1}{2}\frac{B^2}{\mu\mu_0}$$

Now we have both electric and magnetic energy (*zdaj imamo el. in mag. energijo*).

### Generating alternating voltage (*generiranje izmenične napetosti*)

A magnet rotates (*vrti se*) about an axis (*os*) under a coil $(l, S_1, N)$, so the angle $\varphi$ between the field and the normal of the loops changes (*torej se $\varphi$ spreminja*):

![[Physics 11 rotating magnet generator.svg]]

$$\Phi_m = N\cdot S_1\cdot B\cdot\cos\varphi$$

Say the magnet rotates uniformly (*recimo: magnet se vrti enakomerno*), $\varphi(t) = \omega t$:

$$\Phi_m = N S_1 B\cos(\omega t)$$

$$U_i = -\dot{\Phi}_m = -N S_1 B\omega\,(-\sin(\omega t)) = N S_1 B\omega\sin(\omega t)$$

$$U_i = U_0\sin(\omega t)$$

![[Physics 11 alternating voltage.svg]]

It oscillates → **alternating voltage** (*niha → izmenična napetost*). Generating alternating voltage: mechanical energy → electrical energy (*mehanska en. → el. en.*).

#### Modern generators: three-phase current (*moderni generatorji, trifazni tok*)

In practice a generator (e.g. Krško) is more complicated; one trick (*v praksi generator (Krško je bolj komplicirana), en trik*): three coils (historically — *zgodovinsko*) with iron cores (*železna jedra*) around the rotating magnet, at $\varphi = 120° = \frac{2\pi}{3}$:

![[Physics 11 three-phase generator.svg]]

3 phases (*3 faze, trifazni tok*), $3\varphi = 2\pi$:

$$U_1 = U_0\sin(\omega t), \qquad U_2 = U_0\sin(\omega t + \varphi), \qquad U_3 = U_0\sin(\omega t + 2\varphi)$$

From the generator there are 4 wires (*iz generatorja 4 žice*): 3 phases and 1 null (*3 faze, 1 nula*).

$$I_1 = I_0\sin(\omega t), \qquad I_1 = \frac{U_1}{R}$$

$$\boxed{I_1 + I_2 + I_3 = 0}$$

The currents almost cancel (*tokovi skoraj odštejejo*) → a thinner wire is enough (*manjša žica*).

The process can be reversed (*proces lahko obrnemo*) → **electric motor** (*elektromotor*): electrical work → mechanical work (*el. delo → mehansko*).

EU: $\nu = \frac{\omega}{2\pi} = 50\ \mathrm{s^{-1}}$.

### Power in alternating current (*poraba moči pri izmeničnem toku*)

![[Physics 11 AC element.svg]]

$$U(t) = U_0\sin(\omega t), \qquad I(t) = I_0\sin(\omega t + \delta)$$

The voltage and current are not necessarily in phase (*nista nujno v fazi*): the **phase shift** (*fazni zamik*) is $\delta$.

$$P = U(t)I(t) = U_0I_0\sin(\omega t)\sin(\omega t + \delta) = U_0I_0\sin(\omega t)\left[\sin(\omega t)\cos\delta + \cos(\omega t)\sin\delta\right]$$

$$P = U_0I_0\sin^2(\omega t)\cos\delta + \frac{1}{2}U_0I_0\sin(2\omega t)\sin\delta$$

**Average power** (*povprečna moč*):

$$\bar{P} = U_0I_0\frac{1}{2}\cos\delta + 0$$

$$\boxed{\bar{P} = \frac{1}{2}U_0I_0\cos\delta}$$

EU standard: $\nu = \frac{\omega}{2\pi} = 50\ \mathrm{s^{-1}}$ (60 Hz in the USA).

Power used on a resistor $R$ (*moč, poraba na uporu $R$*), with Ohm's law (*Ohmov zakon*):

$$U(t) = RI(t), \qquad U_0 = R\cdot I_0, \qquad \delta = 0$$

$$\bar{P} = \frac{1}{2}U_0I_0\cos\delta = \frac{1}{2}\frac{U_0^2}{R}$$

For direct current (*enosmerni tok*):

$$P = \frac{U^2}{R} = \text{const}$$

The difference is a factor of one half (*razlika za polovico*). So we introduce the **effective voltage** (*efektivna napetost*):

$$U_\text{eff} = \frac{U_0}{\sqrt{2}} \quad\Rightarrow\quad \bar{P} = \frac{U_\text{eff}^2}{R}$$

In the EU, $U_\text{eff} = 230$ V.

#### Alternating current: Tesla and Edison (*izmenični tok: Tesla – Edison*)

How to electrify New York (*kako elektrificirati New York*): Edison favoured direct voltage (*enosmerno napetost*), Tesla alternating voltage (*izmenično napetost*), which has advantages (*prednosti ima*).

Electric current: the higher the frequency (*frekvenca višja*), the stronger the **skin effect**: at high frequency the current flows along the skin (*visoka frekvenca → tok teče po koži*).

### Impedance (*impedanca*)

An extended notion of resistance (*razširjen pojem upora*). Source (*izvor*):

$$U_g = U_0\sin(\omega t)$$

the driving voltage (*gonilna napetost*, electromotive force). We look at simple electric circuits (*preprosti električni krog*).

#### a) Ohmic resistor (*ohmski upor*)

![[Physics 11 AC resistor circuit.svg]]

$$U = R\cdot I \quad\Leftrightarrow\quad U_g(t) = \underbrace{R\cdot I(t)}_{U_R}$$

$$U_0\sin(\omega t) = R\cdot I_0\sin(\omega t) \quad\Rightarrow\quad U_0 = R\cdot I_0, \quad \delta = 0$$

$$\bar{P} = \frac{1}{2}U_0I_0\cos\delta = \frac{1}{2}\frac{U_0^2}{R}$$

Ohmic impedance (*ohmska impedanca*):

$$Z_R = R, \qquad U(t) = Z_R\,I(t)$$

#### b) Coil (*tuljava*)

![[Physics 11 AC coil circuit.svg]]

$$U_g = U_L, \qquad U_g = L\frac{dI}{dt}$$

$$I(t) = \int\frac{U_g(t)}{L}\,dt = \frac{U_0}{L}\int\sin(\omega t)\,dt = \frac{U_0}{L\omega}(-\cos(\omega t))$$

$$I(t) = \underbrace{\frac{U_0}{L\omega}}_{I_0}\sin\left(\omega t - \frac{\pi}{2}\right)$$

Convention (*dogovor*), as in some books (*v kakšnih knjigah*):

$$I(t) = I_0\sin(\omega t - \delta) \quad\Rightarrow\quad \delta = \frac{\pi}{2}$$

Graphically this is a **phase lag** (*grafično: fazna zakasnitev*):

![[Physics 11 coil phase lag.svg]]

(See phasor diagrams — *kazalčni diagrami, poglej*.) Result (*rezultat*):

$$Z_L = \frac{U_0}{I_0} = \omega L, \qquad \delta = \frac{\pi}{2}$$

This is not easy to compute, because we have to remember the addition theorems (*to računsko ni lahko, ker si moramo zapomniti adicijske izreke*). Computational trick: **complex notation** (*računski trik: kompleksni zapis*), with [[Euler's Formula|Euler's formula]]:

$$e^{ia} = e^{i(\omega t + \delta)} = \cos(\omega t + \delta) + i\sin(\omega t + \delta)$$

The complex voltage (*kompleksna napetost*) and current:

$$U_L^c = U_0e^{i\omega t}, \qquad I_L^c = I_0e^{i(\omega t - \delta)} \quad\Rightarrow\quad U_L = \mathrm{Im}(U_L^c), \quad I_L = \mathrm{Im}(I_L^c)$$

$$U_g^c = U_L^c, \qquad U_L^c = L\frac{dI_L^c}{dt}$$

$$U_0e^{i\omega t} = L\cdot i\omega I_0e^{i(\omega t - \delta)}$$

$$\boxed{Z_L^c = \frac{U_L^c}{I_L^c} = i\omega L}, \qquad i = e^{i\frac{\pi}{2}} \;\Rightarrow\; \delta = \frac{\pi}{2}$$

$$\frac{U_0}{I_0}e^{i\delta} = i\omega L$$

#### c) Capacitor (*kondenzator*)

![[Physics 11 AC capacitor circuit.svg]]

$$U_g = U_C, \qquad U_C = \frac{e}{C} \quad\Rightarrow\quad U_g(t) = \frac{e(t)}{C} \quad \Big/\ \frac{d}{dt}$$

$$\dot{U}_g(t) = \frac{I_C(t)}{C}$$

$$U_0\omega\cos(\omega t) = \frac{I_C(t)}{C}$$

$$I_C(t) = U_0(\omega C)\sin\Big(\omega t \underbrace{+ \tfrac{\pi}{2}}_{-\delta}\Big)$$

$$Z_C = \frac{1}{\omega C}, \qquad \delta = -\frac{\pi}{2} \quad \text{(the current leads — \textit{prehiteva tok})}$$

In complex notation (*kompleksni zapis*):

$$e^{i\delta} = e^{-i\frac{\pi}{2}} = \frac{1}{i} = -i \quad\Rightarrow\quad \boxed{Z_C^c = \frac{1}{i\omega C}} \quad \text{(with complex numbers — \textit{s kompleksnimi števili})}$$

#### Power on a capacitor and a coil (*moč na kondenzatorju*)

$$\bar{P}_C = \frac{U_0I_0}{2}\cos\delta = 0, \qquad \bar{P}_L = 0$$

**Filters** (*filtri*): capacitor + coil, with them we filter frequencies (*filtriramo frekvence*; the resistance is larger for high frequencies — *upor večji za visoke frekvence*).

### Transformer (*transformator*)

Experiment (*eksperiment*): ferromagnets catch the field lines and turn them around (*feromagneti ujamejo silnice, obrnejo*). Inductive coupling of two coils (*indukcijska sklopitev dveh tuljav*): the transformer.

![[Physics 11 transformer.svg]]

The current does not flow through the iron (*tok ne teče po železu*). The fluxes (*pretoki*):

$$\Phi_{t1} = N_1\underbrace{B_1S_1}_{\Phi_1}, \qquad \Phi_{t2} = N_2\underbrace{B_2S_2}_{\Phi_1}$$

$B_1S_1$ and $B_2S_2$ are the number of field lines of $\vec{B}$ (*število silnic*), and they are equal (*enako*). So

$$\frac{\Phi_{t1}}{N_1} = \frac{\Phi_{t2}}{N_2} \quad \Big/\ \frac{d}{dt} + \text{Faraday}$$

$$\frac{U_{t1}}{N_1} = \frac{U_{t2}}{N_2} \quad\Rightarrow\quad \boxed{U_{t2} = \frac{N_2}{N_1}U_{t1}}$$

Conservation of power (*ohranitev moči*):

$$P_{t1} = P_{t2} \quad\Rightarrow\quad U_{t2}\cdot I_{t2} = U_{t1}\cdot I_{t1} \quad\Rightarrow\quad \boxed{I_{t2} = \frac{N_1}{N_2}I_{t1}}$$

## Questions

- [ ] Why does the coil voltage appear "because of induction, not because of Ohm's law", and how do the signs in $U_i = -\dot{\Phi}_m$ and $U_L = L\dot{I}$ fit together?
- [ ] Why are three phases better than one, and why do $I_1 + I_2 + I_3 = 0$ only for equal loads on all three phases?
- [ ] How does a phasor diagram (*kazalčni diagram*) show the phase shift between voltage and current?
- [ ] How exactly does a capacitor + coil filter select frequencies, given that $Z_L = \omega L$ grows and $Z_C = \frac{1}{\omega C}$ falls with frequency?

## Connections

- Course: [[Physics]]
- Previous lecture: [[2026-12-08 - Force Between Wires, Magnetic Materials and Induction - 10]]: [[Magnetic Flux|magnetic flux]] $\Phi_m = \vec{B}\cdot\vec{S}$ and $\Phi_m = NBS$ through a coil, [[Faraday's Law]] $U_i = -\dot{\Phi}_m$, [[Lenz's Law]], [[Magnetic Permeability|permeability]] $\mu$, ferromagnetic cores
- Exercises: [[Sources/physics/photoNotes/vaje/vaje 11.pdf|vaje 11]] and [[Sources/physics/photoNotes/vaje/vaje 11 na tabli.pdf|vaje 11 na tabli]]: dates — vaje on 23. 12., no vaje on 30. 12., vaje on 6. 1. and the colloquium that evening (*kolokvij zvečer*); today's material is still on the colloquium, next week's is not (*to danes še na kolokviju, to naslednji teden pa ne*); 13. 1. unclear (???); recap of electrostatics $\vec{F} = e\vec{E}$ (electric field strength — *jakost el. polja*), $A = eU$ ($U$ = change of potential); magnetism: the basic building block is the dipole $\vec{p}_m$ $[\mathrm{Am^2}]$, monopoles do not exist (*monopoli ne obstajajo*), $\vec{B}$ the magnetic flux density (*gostota mag. polja*, quite similar to $\vec{E}$), T (tesla) $= \frac{\mathrm{V}}{\mathrm{m^2}}$ (as written in the notes); Lorentz force (EM force on a charged particle) $\vec{F} = e\vec{E} + e\vec{v}\times\vec{B}$; $\mathrm{Si^{4+}}$ ions accelerated by $U = 10$ kV in $B = 1$ T, $m_{Si} = 28{,}09\,m_u$, $m_u = 1{,}66\cdot10^{-27}$ kg (only the data in the notebook; solution from the board): $e = 4e_0$, $W_k = eU = 4e_0U = \frac{m_{Si}v_i^2}{2}$, $v_i = \sqrt{\frac{8e_0U}{m_{Si}}}$, $\vec{F}_c = e\vec{v}\times\vec{B}$, $\frac{mv_i^2}{r} = ev_iB$, $r = \frac{mv_i}{eB} = \sqrt{\frac{m_{Si}U}{2e_0B^2}} = \sqrt{\frac{28{,}09\cdot1{,}66\cdot10^{-27}\ \mathrm{kg}\cdot10\cdot10^3\ \mathrm{V}}{2\cdot1{,}6\cdot10^{-19}\ \mathrm{As}\cdot(1\ \mathrm{T})^2}} = 0{,}038$ m $= 3{,}8$ cm (task V11.1); from before $\vec{M} = \vec{p}_m\times\vec{B}$, $W_{pm} = -\vec{p}_m\cdot\vec{B}$; magnetic field of a wire (*magnetno polje žice*) $B = \frac{\mu_0I}{2\pi r}$, the larger the distance, the smaller the field; dipole $p_m = 15\ \mathrm{Am^2}$ next to a wire with $I = 8$ A moved from $r_1 = 5$ cm to $r_2 = 10$ cm and turned by $180°$: $W_p = -p_m\frac{\mu_0I}{2\pi r}\cos\varphi$ (smallest energy when $\vec{p}_m \parallel \vec{B}$, largest when antiparallel), $A = W_{p1} - W_{p2} = -p_m\frac{\mu_0I}{2\pi}\left(\frac{1}{r_1} + \frac{1}{r_2}\right) = -7{,}2\cdot10^{-4}$ J (minus because $W_{p1} - W_{p2}$ and not $W_{p2} - W_{p1}$), $\mu_0 = 4\pi\cdot10^{-7}\ \frac{\mathrm{Vs}}{\mathrm{Am}}$ (permeability of vacuum), torque at the end $M = p_mB\sin180° = 0$ (task V11.2); magnetic force on a conductor (*mag. sila na vodnik*) $\vec{F} = I\vec{l}\times\vec{B}$, force between conductors $\frac{F}{l} = \frac{I_1I_2\mu_0}{2\pi r}$ (force per unit length); two wires on threads $L = 50$ cm with opposite currents $I = 20$ A and linear density $\rho = 0{,}3$ g/m: $\tan\varphi = \frac{F_i/l}{F_g/l}$, $\frac{F_i}{l} = \frac{I^2\mu_0}{2\pi r}$, $r = 2L\sin\varphi$, $\frac{F_g}{l} = \rho g$, $\frac{\sin^2\varphi}{\cos\varphi} = \frac{I^2\mu_0}{4\pi L\rho g} = b = 0{,}0266$, quadratic equation $\cos^2\varphi + b\cos\varphi - 1 = 0$, $t_1 = 0{,}98678$ ($t_2 = -1{,}0338$ is impossible), $\varphi = \arccos t_1 = 9{,}326°$ (task V11.3); coil/loop (*tuljava / zanka*): field inside a long coil $B = \frac{\mu_0NI}{L}$, magnetic moment $\vec{p}_m = NI\vec{S}$ (direction = normal to the surface); for exercise 4 (*za vajo 4. nalogo*)
- [[2026-12-01 - Magnetic Field, Ampère's Law and Lorentz Force - 9]]: $B = \mu_0\frac{NI}{l}$ inside a coil (the "topological trick")
- [[2026-11-24 - Capacitor Energy, Electric Current and Semiconductors - 8]]: electric power $P = UI$, Ohm's law, capacitor energy (the electric counterpart of $W_m = \frac{1}{2}LI^2$)
- [[2026-11-17 - Electric Field, Gauss's Law and Capacitors - 7]]: capacitor $U = \frac{e}{C}$
- [[2026-11-03 - Angular Momentum, Kepler's Laws, Precession and Oscillations - 5]]: harmonic oscillations, amplitude and phase
- [[2026-10-14 - Polar Form of Complex Numbers - 2]] (Calculus): complex numbers in polar form, $i = e^{i\pi/2}$
- [[Inductance]], [[Magnetic Energy]], [[Electric Generator]], [[Alternating Current]], [[Three-phase Electric Power]], [[Effective Value]], [[Phase Shift]], [[Impedance]], [[Phasor]], [[Skin Effect]], [[Electric Motor]], [[Transformer]]
- [[Complex Number]], [[Euler's Formula]], [[Electromagnetic Induction]]

## Sources

- Handwritten notes: [[Sources/physics/photoNotes/lectures/lecture 11.pdf|lecture 11]]
- M. Ambrožič, I. Drevenšek Olenik, M. Vilfan, *Fizika* (FRI, 2015): 15.1 (coil, $L = \mu_0N^2S/l$ in H, $W_m = \frac{1}{2}LI^2$, $w_m = B^2/2\mu_0$, p. 159–160), 16.2 ($\Phi_m = N\Phi_1 = LI$, $U_i = -L\,dI/dt$, p. 165; rotating coil $U_i = NBS\omega\sin(\omega t)$, Računski zgled 16.2.3, p. 167), 17.1 (alternating voltage, Edison vs. Westinghouse and Tesla, $\langle P\rangle = \frac{1}{2}U_0I_0\cos\delta$, $U_\text{ef} = U_0/\sqrt{2}$, 230 V and 50 Hz, p. 169–170), 17.2 (complex notation, $Z_R = R$, $Z_C = 1/i\omega C$, $Z_L = i\omega L$, p. 171–175), 17.4 (transformer, $U_{20}/U_{10} = N_2/N_1$, $I_{20}/I_{10} = N_1/N_2$, p. 178–179)
