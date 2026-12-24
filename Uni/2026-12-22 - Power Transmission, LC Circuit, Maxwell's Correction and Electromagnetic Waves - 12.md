---
type: "[[Lectures]]"
course: "[[Physics]]"
date: 2026-12-22
week: "12"
---

# 2026-12-22 - Power Transmission, LC Circuit, Maxwell's Correction and Electromagnetic Waves

## Main Idea

The lecture opens with an experiment whose description can come up on the exam: the three-phase generator. It then returns to the [[Transformer|transformer]] ($\frac{U_1}{N_1} = \frac{U_2}{N_2}$, $I_1N_1 = I_2N_2$) and uses it to show why alternating current won (Tesla): a transformer raises the voltage by $n = \frac{N_2}{N_1} \gg 1$, so the current in the line drops by $n$ and the losses in the wires by $n^2$. Next comes the [[LC Circuit|electric oscillating circuit]] (*električni nihajni krog*): a charged capacitor connected to a coil gives $\ddot{q} + \frac{1}{LC}q = 0$, the equation of [[Harmonic Oscillation|harmonic oscillation]] with $\omega = \frac{1}{\sqrt{LC}}$, and the energy swings between the electric and the magnetic form. Maxwell's correction of [[Ampère's Law|Ampère's law]] (1861–1862) adds the term $\varepsilon_0\int\frac{d\vec{E}}{dt}\cdot d\vec{S}$: a changing electric field also makes a magnetic field (the "current" in the capacitor). Together with [[Faraday's Law|Faraday's law]] this gives a self-sustaining system; opened up, the oscillating circuit becomes an [[Antenna|antenna]] whose field lines close on themselves and spread into space as an [[Electromagnetic Wave|electromagnetic wave]]. In the wave $\vec{E}$ and $\vec{B}$ are perpendicular, in phase, $\vec{E} = \vec{B}\times\vec{c}$, and the [[Wave Equation|wave equation]] gives the speed of light $c_0 = \frac{1}{\sqrt{\mu_0\varepsilon_0}}$ (in matter $c = \frac{c_0}{n}$). The wave carries energy with density $\bar{w} = \frac{1}{2}\varepsilon\varepsilon_0E_0^2$ and energy flux density $\vec{j}_{em} = w\,\vec{c}$. The lecture ends with the EM spectrum, eavesdropping on electromagnetic emissions (Van Eck phreaking), and the question whether light is an electromagnetic wave (Young, Arago).

## Notes

### Exam experiment: three-phase electric generator (*opis eksperimenta na izpitu: trifazni el. generator*)

The description of this experiment can be asked on the exam (*opis eksperimenta na izpitu*). Three coils of the generator, each connected to its own display:

![[Physics 12 three-phase generator experiment.svg]]

### Transformer (*transformator*)

![[Physics 11 transformer.svg]]

$$\frac{U_1}{N_1} = \frac{U_2}{N_2}$$

$$P_1 = P_2 \quad\Rightarrow\quad I_1U_1 = I_2U_2 \quad\Rightarrow\quad I_1\cdot N_1 = I_2\cdot N_2$$

With it we can make a welding device (*s pomočjo lahko naredimo varilno napravo*).

### Example: transmitting power (*zgled*)

A consumer (*porabnik*) uses power $P$ (*troši moč $P$*):

![[Physics 12 power line.svg]]

The current in the circuit (*tok po krogu*), the ideal case (*idealen primer*):

$$I_1 = \frac{P}{U_1}$$

$R_ž$ is the resistance of the wires (*upor žic*). The losses (*izgube*):

$$P_\text{wires} = I_1^2\cdot R_ž$$

→ With alternating current (*izmenični tok*) we can use a transformer:

$$U_2 = nU_1 \;(*), \qquad n = \frac{N_2}{N_1}, \qquad n \gg 1$$

![[Physics 12 power line with transformers.svg]]

The power must be conserved (*moč se mora ohranjat*):

$$P = U_2\cdot I_2' \quad\Rightarrow\quad I_2' = \frac{P}{U_2} \overset{(*)}{\Longrightarrow} I_2' = \frac{I_1}{n}$$

$$P_\text{wires}' = R_ž\cdot I_2'^2 = R_ž\cdot\frac{I_1^2}{n^2}$$

Much smaller losses (*mnogo manjše izgube*): that is why Tesla won (*zato je Tesla zmagal*).

Direct current (*enosmerni tok*) is used in batteries and computers (*baterije, računalniki*).

### Electric oscillating circuit (*električni nihajni krog*)

Towards electromagnetic waves (*elektromagnetno valovanje*): at $t = 0$ the capacitor carries the charge (*naboj*) $q_0$.

![[Physics 12 LC circuit.svg]]

$$U_C = \frac{q}{C}, \qquad U_L = -L\frac{dI}{dt}$$

If we connect them together, we get an electric circuit (*če povežemo skupaj, dobimo el. krog*). The coil opposes changes (*tuljava nasprotuje spremembam*). If there are no energy losses, the energy must move back and forth symmetrically (*če ni energ. izgub, se mora simetrično prestavljat*):

$$W_e = \frac{1}{2}\frac{q^2}{C} = \frac{1}{2}CU_C^2, \qquad W_k = \frac{1}{2}LI^2 = \frac{1}{2}\frac{\Phi_m^2}{L}$$

The energy is conserved (*energija se ohranja*). Ideally (*idealno*) $R = 0$ ⇒ $W$ is conserved:

$$W = W_e + W_m$$

The equation of motion:

$$U_C = U_L \quad\Rightarrow\quad \frac{q}{C} = -L\frac{dI}{dt} \quad \Big/ : L$$

Conservation of charge (*ohranitev naboja*):

$$I = \dot{q} \quad\Big/\ \frac{d}{dt} \quad\Rightarrow\quad \dot{I} = \ddot{q}$$

$$\ddot{q} + \frac{1}{LC}q = 0$$

This has the form $\ddot{x} + \omega^2x = 0$, whose solution is an oscillation (*rešitev je nihanje*):

$$\omega = \frac{1}{\sqrt{LC}}, \qquad q(t) = q_0\sin(\omega t + \delta)$$

The same with impedances (*uporabimo impedance*), for sinusoidal alternating current (*sinusen izmenični tok*):

$$U_C = Z_C\cdot I, \quad U_L = -Z_L\cdot I \quad\Rightarrow\quad (Z_L + Z_C)\,I = 0 \quad\Rightarrow\quad Z_L + Z_C = 0$$

$$\frac{1}{i\omega C} + i\omega L = 0, \qquad \omega^2 = \frac{1}{LC}$$

### Maxwell's correction of Ampère's law (*popravek Ampèrovega zakona*)

James Clerk Maxwell, 1861–1862:

$$\frac{1}{\mu_0}\oint_{\partial S}\vec{B}\cdot d\vec{s} = I = \int_S\vec{j}_e\cdot d\vec{S} + \underbrace{\varepsilon_0\int_S\frac{d\vec{E}}{dt}\cdot d\vec{S}}_{\text{he added this term (\textit{dodal ta člen})}}$$

The loop $\partial S$ is a walk along a field line (*sprehod po silnici*):

![[Physics 12 Ampere loop.svg]]

⇒ Applied to the oscillating circuit: between the capacitor plates there is no current of charges, only a changing $\vec{E}$.

![[Physics 12 displacement current.svg]]

$$q = \Phi_e = \varepsilon_0\,\vec{S}\cdot\vec{E}, \qquad \vec{S} = S\,\vec{n}$$

If this holds, there is a magnetic field there too (*če to velja, je tudi tam mag. polje*). In the capacitor there is a "current" (*v kondenzatorju "tok"*):

$$\dot{q} = I = \dot{\Phi}_e = \varepsilon_0 S\dot{E}$$

**Ampère–Maxwell** (with $I = 0$):

$$\oint_{\partial S}\vec{B}\cdot d\vec{s} = \mu_0\varepsilon_0\int_S\frac{d\vec{E}}{dt}\cdot d\vec{S} = \mu_0\,\dot{\Phi}_e$$

**Faraday:**

$$U_i = -\dot{\Phi}_m \quad\Rightarrow\quad \oint_{\partial S}\vec{E}\cdot d\vec{s} = -\int_S\frac{d\vec{B}}{dt}\cdot d\vec{S}, \qquad \dot{\vec{B}} \sim \dot{\Phi}_m$$

![[Physics 12 Ampere-Maxwell and Faraday.svg]]

A system that sustains itself (*sistem, ki sam sebe vzdržuje*): the idealised electric oscillating circuit.

Energies (*energije*):

$$w_E + w_M = \frac{1}{2}\varepsilon\varepsilon_0E^2 + \frac{1}{2}\frac{B^2}{\mu\mu_0}, \qquad \varepsilon = 1,\ \mu = 1 \text{ (vacuum)}$$

### Open oscillating circuit: the antenna (*odprt el. nihajni krog*)

![[Physics 12 open oscillating circuit.svg]]

This is an antenna (*to je antena*): the electromagnetic field turns around with time (*el. mag. polje se s časom obrača*), and so do the field lines (*silnice*). New field lines "push off" the old ones (*nove silnice "odrivajo" stare*): spreading into space (*širjenje v prostor*). The field lines close on themselves (*se zaprejo same vase*), and then they spread, because they are no longer attached to anything (*ker niso več na nič pripete*).

⇒ **All field lines of $\vec{E}$ and $\vec{B}$ become closed loops** (*vse silnice $\vec{E}$ in $\vec{B}$ postanejo zaključene zanke*)!

![[Physics 12 dipole antenna.svg]]

This is the dipole antenna (*dipolna antena*). It spreads into space → **electromagnetic wave** (*širi se v prostor → el. mag. valovanje*). An antenna can be a transmitter or a receiver (*oddajnik ali sprejemnik*). Modern transmitters do not emit as a dipole but in several planes (*ne oddajajo dipolno, ampak v več ravninah*).

### Plane wave and the wave equation (*ravni val, valovna enačba*)

Remember (*spomni se*) the plane wave (*ravni val*):

$$y = A\sin(kz - \omega t + \delta)$$

![[Physics 12 plane wave.svg]]

is the solution of the [[Wave Equation|wave equation]] (*rešitev valovne enačbe*), $y = y(z, t)$:

$$\frac{\partial^2y}{\partial z^2} = \frac{1}{c^2}\frac{\partial^2y}{\partial t^2}$$

$$-k^2y(z, t) = -\frac{\omega^2}{c^2}y(z, t) \quad\Rightarrow\quad k^2 = \frac{\omega^2}{c^2}$$

$$\Rightarrow\quad c = \frac{\omega}{k} = \frac{2\pi\nu\lambda}{2\pi} = \lambda\cdot\nu$$

### Electromagnetic wave (*elektromagnetno valovanje*)

$$x:\ \vec{E} = \vec{E}_0\sin(kz - \omega t + \delta), \qquad y:\ \vec{B} = \vec{B}_0\sin(kz - \omega t + \delta)$$

The two waves are in phase (*valovanji sta v fazi*): in the plane wave there is no delay (*pri ravnem valu ni zakasnitve*).

![[Physics 12 EM wave.svg]]

\* Polarisation of the EM wave (*polarizacija em. valovanja*).

#### Energy in the wave (*energija v valovanju*)

$$w = \frac{1}{2}\varepsilon\varepsilon_0E^2 + \frac{1}{2}\frac{B^2}{\mu\mu_0} \quad\to\quad \text{spreads into space (\textit{širi se v prostor})}$$

Energy flux density (*gostota energijskega toka*):

$$\vec{j}_{em} = w\cdot\vec{c} \quad\Rightarrow\quad P = \vec{j}_{em}\cdot\vec{S}, \qquad [\mathrm{W/m^2}]$$

$P$ is the power (*moč*), just as with the current before (*kot je bil prej tok*).

![[Physics 12 energy flux.svg]]

#### a) Relation between $\vec{E}$, $\vec{B}$ and $\vec{c}$ (*zveza med $\vec{E}$, $\vec{B}$ in $\vec{c}$*)

A metal loop (*kovinska zanka*) of width $a$; the wavefront (*valovno čelo*) moves along it, ahead of it $\vec{E} = 0$, $\vec{B} = 0$:

![[Physics 12 wavefront loop.svg]]

$$\Phi_m = B_y\,a\,(c\cdot t), \qquad \oint_{\partial S}\vec{E}\cdot d\vec{s} = -E_x\cdot a$$

Faraday:

$$-\dot{\Phi}_m = -B_y\,a\,c = -E_x\cdot a \quad\Rightarrow\quad B_y\cdot c = E_x \quad (c \text{ in the direction of the } z \text{ axis — \textit{v smeri osi z}})$$

$$\boxed{\vec{E} = \vec{B}\times\vec{c}}$$

#### b) Expression for the speed of light (*izraz za hitrost svetlobe, hitrost em. valovanja*)

With Stokes' theorem (*Stokesov izrek*, more advanced — *naprednejše*), from Ampère's and Faraday's law ($I = 0$) we get (*dobimo*):

$$\frac{\partial^2\vec{E}}{\partial z^2} = \mu_0\varepsilon_0\frac{\partial^2\vec{E}}{\partial t^2}$$

which has the form of the wave equation (*oblika valovne enačbe*), or in matter (*ali v snovi*) with $\mu_0\mu\,\varepsilon\varepsilon_0$. So

$$c_0^2 = \frac{1}{\mu_0\varepsilon_0} \quad\Rightarrow\quad c_0 = \frac{1}{\sqrt{\mu_0\varepsilon_0}} \quad \text{... speed of light in vacuum (\textit{svetlobna hitrost v vakuumu})}$$

In matter (*v snovi*):

$$c = \frac{1}{\sqrt{\mu_0\mu\,\varepsilon_0\varepsilon}} = \frac{c_0}{\sqrt{\mu\varepsilon}} = \frac{c_0}{n}, \qquad n \ge 1$$

where $n$ is the [[Refractive Index|refractive index]] (*lomni količnik*).

Energy density again:

$$w = \frac{1}{2}\varepsilon\varepsilon_0E^2 + \frac{1}{2}\frac{B^2}{\mu\mu_0}, \qquad E = B\cdot c, \quad E^2 = B^2c^2 = B^2\frac{1}{\mu\mu_0\varepsilon\varepsilon_0}$$

$$w = 2\cdot\frac{1}{2}\frac{B^2}{\mu\mu_0} = 2\cdot\frac{1}{2}E^2\varepsilon\varepsilon_0$$

$B^2 \sim \sin^2(kz - \omega t)$, the average (*povprečje*) is $\overline{B^2} = \frac{1}{2}B_0^2$:

$$\boxed{\bar{w} = \frac{1}{2}B_0^2\frac{1}{\mu\mu_0} = \frac{1}{2}\varepsilon\varepsilon_0E_0^2}$$

### Spectrum of EM waves (*spekter EM valovanja*)

From the Sun (*od sonca*): strong sunlight on Earth has $j \approx 1\ \mathrm{kW/m^2}$.

Lightning (*strele*) is measured with an antenna (the dipole emits long wavelengths — *dipolna oddaja dolge val. dolžine*): we get a pulse (*dobimo pulz*), and if we connect it to a stopwatch (*štoparica*), we can decode the coordinates of the lightning (*lahko dekodiramo koordinato te strele*).

Pulse (*pulz*): graphics cards walk over the bits with the refresh frequency (*grafične kartice se sprehajajo po bitih s frekvenco osveževanja*); with good sensors we can measure / see the change of the bits (*če imamo dobre senzorje, lahko merimo / vidimo spremembo bitov*). This is **Van Eck phreaking**. Books: Neal Stephenson, *Cryptonomicon*, *Snow Crash*.

### Is light an electromagnetic wave? (*svetloba elektromagnetno valovanje?*)

Thomas Young: interference and diffraction (*interferenca, uklon*), … → the interference experiment (*interferenčni poskus*).

**Arago's experiment** (*Aragojev eksperiment*): a coin is put in front of the beam so that it covers it (*pred žarek kovanec, da ga zakrije*) → the **Arago spot** (*Aragojeva točka*).

## Questions

- [ ] What exactly must the exam description of the three-phase generator experiment contain (setup, what the three displays show, the 120° phase shift)?
- [ ] Why is $U_L = -L\frac{dI}{dt}$ here, but $U_L = L\dot{I}$ in lecture 11 — which sign convention for the voltages around the loop gives $U_C = U_L$?
- [ ] How do Ampère's and Faraday's law with Stokes' theorem lead to the wave equation $\frac{\partial^2\vec{E}}{\partial z^2} = \mu_0\varepsilon_0\frac{\partial^2\vec{E}}{\partial t^2}$?
- [ ] What is the polarisation of an EM wave, and how does a receiving antenna detect it?
- [ ] Why does a coin in front of the beam give a bright spot in the middle of its shadow (Arago spot), and why did this support the wave nature of light?

## Connections

- Course: [[Physics]]
- Previous lecture: [[2026-12-15 - Inductance, Alternating Current, Impedance and Transformer - 11]]: three-phase generator, [[Transformer]], [[Impedance|impedances]] $Z_L = i\omega L$, $Z_C = \frac{1}{i\omega C}$, coil energy $W_m = \frac{1}{2}LI^2$, Tesla vs. Edison
- Exercises: [[Sources/physics/photoNotes/vaje/vaje 12.pdf|vaje 12]]: magnetic moment of a loop or coil (*magnetni moment zanke / tuljave*) $\vec{p}_m = IN\vec{S}$ in $[\mathrm{m^2A}]$, field in a coil $B = \frac{\mu_0NI}{L}$, torque $\vec{M} = \vec{p}_m\times\vec{B}$ and energy $W_{pm} = -\vec{p}_m\cdot\vec{B}$; coil ($r = 5$ cm, $N = 30$, $I = 0{,}1$ A) in $B = 0{,}1$ T turned by $5°$ from equilibrium, where the energy is smallest: $p_m = IN\pi r^2 = 0{,}024\ \mathrm{m^2A}$, $\Delta W = p_mB(1 - \cos 5°) = 9\cdot10^{-6}$ J; small oscillations $-p_mB\sin\varphi = J\ddot\varphi$, $\sin\varphi \approx \varphi$, $\omega = \sqrt{\frac{p_mB}{J}} = 0{,}28\ \mathrm{s^{-1}}$ with $J = 0{,}03\ \mathrm{kg\,m^2}$, $\nu = \frac{\omega}{2\pi}$ in the solutions (task V12.1, maybe on the colloquium — *mogoče na kolokviju*); induction: flux $\Phi_m = \vec{B}\cdot\vec{S}$, $U_i = -\frac{d\Phi_m}{dt}$, Lenz's rule (the induced current opposes the change of the magnetic field — *induciran tok se upira spremembi magnetnega polja*), $\frac{d(BS\cos\varphi)}{dt} = \frac{dB}{dt}S\cos\varphi + \frac{dS}{dt}B\cos\varphi + \frac{d\cos\varphi}{dt}BS$ with the last term $-(-\sin\varphi)\frac{d\varphi}{dt}BS$, and a loop moving into a field ($B = 0$ → $B = 1$ T, area $\Delta S$ inside); copper loop $a = 20$ cm, $b = 30$ cm, wire cross-section $A = 1\ \mathrm{mm^2}$, $\zeta = 0{,}017\ \Omega\,\mathrm{mm^2/m}$ in $B = 0{,}4$ T, field switched off in $\Delta t = 10$ s ($\Delta B = -0{,}4$ T, $B_\text{konec} = 0$); solution from the board (*na tabli*, missing in the notebook): $\Delta\Phi_m = \Delta B\cdot S$, $U_i = -\frac{\Delta\Phi_m}{\Delta t} = -\frac{\Delta B\cdot S}{\Delta t} = \frac{(0{,}4\ \mathrm{T})(0{,}2\ \mathrm{m})(0{,}3\ \mathrm{m})}{10\ \mathrm{s}} = 2{,}4$ mV, $R = \frac{\zeta l}{A}$ with $l = 2\cdot0{,}2\ \mathrm{m} + 2\cdot0{,}3\ \mathrm{m} = 1$ m, $I = \frac{U}{R} = \frac{AU}{\zeta l} = \frac{1\ \mathrm{mm^2}\cdot2{,}4\ \mathrm{mV}}{0{,}017\ \Omega\frac{\mathrm{mm^2}}{\mathrm{m}}\cdot1\ \mathrm{m}} = 0{,}14$ A (task V13.1); rod ($m = 100$ g, $l = 1$ m) sliding down rails inclined at $10°$ in a vertical field $B = 1$ T, circuit $R = 1\ \Omega$: $S = l\,x(t)$, $U_i = -B\cos\varphi\,l\,v$ (*dokaj univerzalno*), $I = \frac{Bl v\cos\varphi}{R}$, $F_m = IlB = \frac{B^2l^2v\cos\varphi}{R}$, its component along the rails $F_m\cos\varphi = mg\sin\varphi$ gives the terminal speed $v = \frac{mgR\sin\varphi}{B^2l^2\cos^2\varphi} = 0{,}176$ m/s (task V13.2); right-angled triangular loop ($a = 0{,}5$ m, $R = 0{,}2\ \Omega$) moving into $B = 0{,}3$ T at constant $v = 0{,}1$ m/s: area in the field $S = \frac{x^2}{2}$, $x = vt$, $U_i = -B\frac{d}{dt}\left(\frac{v^2t^2}{2}\right) = -Bv^2t$, $I(t = 3\ \mathrm{s}) = \frac{Bv^2t}{R} = 45$ mA (task V13.3)
- [[2026-12-08 - Force Between Wires, Magnetic Materials and Induction - 10]]: [[Faraday's Law]], [[Magnetic Flux|magnetic flux]]
- [[2026-12-01 - Magnetic Field, Ampère's Law and Lorentz Force - 9]]: [[Ampère's Law]] without Maxwell's term
- [[2026-11-24 - Capacitor Energy, Electric Current and Semiconductors - 8]]: capacitor energy $W_e = \frac{1}{2}\frac{q^2}{C}$, electric power $P = I^2R$
- [[2026-11-17 - Electric Field, Gauss's Law and Capacitors - 7]]: electric flux and [[Gauss's Law]] ($q = \varepsilon_0\Phi$)
- [[2026-11-10 - Physical Pendulum, Waves and Electrostatics - 6]]: [[Wave|waves]], $c = \lambda\nu$, energy flux density of a wave
- [[2026-11-03 - Angular Momentum, Kepler's Laws, Precession and Oscillations - 5]]: [[Harmonic Oscillation|harmonic oscillation]] $\ddot{x} + \omega^2x = 0$
- [[Cross Product]], [[Complex Number]], [[Differential Equation]]
- [[LC Circuit]], [[Displacement Current]], [[Maxwell's Equations]], [[Antenna]], [[Electromagnetic Wave]], [[Wave Equation]], [[Speed of Light]], [[Refractive Index]], [[Polarisation]], [[Electromagnetic Spectrum]], [[Interference]], [[Diffraction]], [[Arago Spot]]

## Sources

- Handwritten notes: [[Sources/physics/photoNotes/lectures/lecture 12.pdf|lecture 12]]
- M. Ambrožič, I. Drevenšek Olenik, M. Vilfan, *Fizika* (FRI, 2015): 17.4 (transformer, $I_{20}/I_{10} = N_1/N_2$, Poskus 17.4.1 heating with a transformer, p. 178–180), 17.5 (electric oscillating circuit, $\omega = 1/\sqrt{LC}$, $W_m + W_e$ conserved, p. 181–182), 18.1 (spreading of EM waves, $c_0 = 1/\sqrt{\varepsilon_0\mu_0}$, p. 183), 18.2 (wave equation, $\vec{E} = \vec{B}\times\vec{c}$, p. 184–185), 18.3 (energy of EM waves, $\langle w\rangle = \frac{1}{2}\varepsilon_0E_0^2$, $j = \langle w\rangle c$, p. 186), Poskus 18.3.1 and 18.4 (dipole antenna, EM spectrum, p. 187–188), 19.1–19.2 (light as an EM wave, Young's experiment, p. 189–190), 27.3–27.4 (Faraday's law and the Ampère–Maxwell law, p. 240)
