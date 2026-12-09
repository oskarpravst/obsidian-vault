---
type: "[[Lectures]]"
course: "[[Physics]]"
date: 2026-12-08
week: "10"
---

# 2026-12-08 - Force Between Wires, Magnetic Materials and Induction

## Main Idea

The lecture finishes the magnetic force and moves on to matter and [[Electromagnetic Induction|induction]]. Two parallel wires act on each other with the force $F = \mu_0\frac{I_1 I_2}{2\pi d}L$ (attractive for currents in the same direction); with $I_1 = I_2 = 1$ A, $d = L = 1$ m it is $2\cdot10^{-7}$ N, which serves to define the **ampere**. On a current loop in a homogeneous field the forces cancel, but the torque does not: $M_m = ISB\sin\varphi$, i.e. $\vec{M}_m = \vec{p}_m\times\vec{B}$ with the [[Magnetic Dipole|magnetic dipole moment]] $\vec{p}_m = IS\vec{n}$ (for a coil $N I S\vec{n}$), the same quantity as for a compass. Electrons circling in atoms and the spin of particles give atoms a magnetic moment, and together they decide the magnetic properties of matter, described by the **permeability** $\mu$ in $\vec{B} = \mu_0\mu\vec{H}$: diamagnetic ($\mu < 1$), paramagnetic ($\mu > 1$) and ferromagnetic ($\mu \gg 1$, domains, hysteresis loop, permanent magnets). Finally, **induction of electric voltage**: the [[Magnetic Flux|magnetic flux]] $\Phi_m = \vec{B}\cdot\vec{S}$ [V s] and [[Faraday's Law|Faraday's law]] $U_i = -\frac{d\Phi_m}{dt}$, where the minus sign is [[Lenz's Law|Lenz's rule]]: the induced current opposes the change of the flux. Example: a bar sliding on rails, $U_i = -BLv$, where we must do mechanical work to keep it moving.

## Notes

### Lorentz force (*Lorentzova sila*), recap

The magnetic force on a moving charge and on a current-carrying conductor (*sila na tokovni vodnik*) from [[2026-12-01 - Magnetic Field, Ampère's Law and Lorentz Force - 9|lecture 9]]:

$$\vec{F} = e\,\vec{v}\times\vec{B} \qquad\qquad \vec{F} = I\,\vec{L}\times\vec{B}$$

![[Physics 9 Lorentz force.svg]]

![[Physics 9 force on a wire.svg]]

### Force between two conductors (*sila med dvema vodnikoma*)

Two parallel wires with length $L$ at distance $d$, with currents $I_1$ and $I_2$. This is the equivalent of the force between two charges or two masses (*ekvivalent sili med dvema nabojema ali dvema masama*).

![[Physics 10 two parallel wires.svg]]

$F_{1\to2} = ?$ In the sense of fields (*v smislu polj*): $I_1$ is the source of the magnetic field (*izvor mag. polja*), and at the second wire

$$|\vec{B}_1| = \frac{\mu_0 I_1}{2\pi d}$$

Direction: $\vec{B}_1 \perp \vec{L}$ (the direction of $I_2$), so $\theta = \frac{\pi}{2}$.

$$\vec{F}_{1\to2} = I_2\,\vec{L}\times\vec{B}_1$$

Magnitude (*velikost*):

$$F_{1\to2} = I_2 L B_1 \underbrace{\sin\tfrac{\pi}{2}}_{1} = I_2 L B_1$$

Direction (*smer*): $\vec{F}_{1\to2}$ points towards $I_1$ (attractive — *privlačna*).

$$F_{1\to2} = L\mu_0\frac{I_1 I_2}{2\pi d}$$

Here we see that the force is symmetric (*tukaj vidimo, da je sila simetrična*):

$$-\vec{F}_{2\to1} = \vec{F}_{1\to2}$$

**Result** (*rezultat*): this experiment serves to define the unit ampere (*ta eksperiment služi definiciji enote amper*). With $d = 1$ m, $L = 1$ m, $I_1 = I_2 = 1$ A:

$$F_{1\to2} = 4\pi\cdot10^{-7}\,\frac{\mathrm{V\,s}}{\mathrm{A\,m}}\cdot 1\,\mathrm{m}\cdot\frac{1\,\mathrm{A}\cdot 1\,\mathrm{A}}{2\pi\cdot 1\,\mathrm{m}} = 2\cdot10^{-7}\ \mathrm{N} \qquad \left[\frac{\mathrm{V\,A\,s}}{\mathrm{m}} = \frac{\mathrm{J}}{\mathrm{m}} = \mathrm{N}\right]$$

Definition of the ampere (*def. ampera*): what will the force be between two conductors of equal length (*kakšna bo sila med dvema enako dolgima vodnikoma*)? Experiment (*eksperiment*): $\mathrm{A} \to \mathrm{A\,s} \to \mathrm{V}$.

### Forces and torques on a loop (*sile in navori na zanko*)

A rectangular loop with sides $a$ and $b$ and current $I$ in a homogeneous (constant) field $\vec{B}$:

![[Physics 10 torque on a loop.svg]]

- The forces on the sides $b$ stretch the loop (*sile na straneh raztegujejo*),
- the forces on the sides $a$ rotate it (*te pa vrtijo*): they turn the bar about the axis (*vrti prečko*).

On a side $a$:

$$\vec{F}_m = I\vec{L}\times\vec{B}, \qquad |\vec{L}| = a, \qquad \vec{L}\perp\vec{B}$$

The sum of the magnetic forces is zero (*vsota mag. sil $= 0$*):

$$\vec{F}_m - \vec{F}_m + \vec{F}_m' - \vec{F}_m' = 0$$

The sum of the torques (*vsota navorov*), where the forces on the sides $b$ add $0$:

$$\vec{M}_m = \vec{r}\times\vec{F}_m + (-\vec{r})\times(-\vec{F}_m) + 0 = 2\,\vec{r}\times\vec{F}_m, \qquad |\vec{r}| = \frac{b}{2}$$

Magnitude together (*velikost skupaj*):

$$M_m = 2r F_m\sin\varphi = 2\,\frac{b}{2}\cdot IaB\sin\varphi = IabB\sin\varphi$$

$$\boxed{M_m = ISB\sin\varphi}$$

where $S = ab$ is the area (*ploščina*) and $\vec{n}$ the normal to the surface $S$ (*normala na ploskev S*). In vector form:

$$\vec{M}_m = \underbrace{IS\vec{n}}_{\vec{p}_m}\times\vec{B} = \vec{p}_m\times\vec{B}$$

$\vec{p}_m$ is the dipole / magnetic moment (*dipolni / magnetni moment*) of the loop through which the current flows (*zanka, po kateri teče tok*). **The same quantity as for a compass** (*enaka količina kot pri kompasu*). In general (*splošno*):

$$\vec{p}_m = IS\,\vec{n}$$

### Magnetic dipole moment of a coil

What is the magnetic dipole moment of a pile of loops (*kakšen je magnetni dipolni moment kupa zank*), i.e. $\vec{p}_m$ for a coil (*za tuljavo*)? Topological trick (*topološki trik*), as with Ampère's law for a coil:

![[Physics 10 coil dipole moment.svg]]

$$\vec{p}_m = N I S\,\vec{n}$$

A magnet can be made from a coil (*iz tuljave narejen magnet*) or from ore (*iz rude*). The magnitude of the Earth's magnetic field (*velikost zemeljskega mag. polja*) is also mentioned.

### Magnetic moment of atoms

Atomic physics (*atomska fizika*): take an atom where the electrons circle around along a closed loop (*el. krožijo okoli po zaprti zanki*). Can we compute the current? And the area too? → the hydrogen atom (*vodikov atom*) has a magnetic dipole moment.

![[Physics 10 electron orbit.svg]]

$$I = \frac{-e_0}{t_0}, \qquad S = \pi r^2, \qquad p_m = I\cdot S \quad \text{(this works — \textit{to deluje})}$$

$$\vec{p}_m \sim \vec{\Gamma}, \qquad \vec{\Gamma} \sim \vec{r}\times m\vec{v}$$

→ the dipole / magnetic moment of atoms (*dipolni/magnetni moment atomov*):

$$\vec{p}_m = I\cdot S\cdot\vec{n}$$

**Atomic picture** (*atomska slika*): individual (basic) particles also have a magnetic dipole moment, because they have **spin** (they rotate around their own axis — *vrtijo se okoli lastne osi*). Neutral particles can also have a dipole moment (*tudi nevtralni delci imajo lahko dipolni moment*).

Different orbits → different magnetic properties (*različni tiri → različne magnetne lastnosti*). The dipole moments of the building blocks ($e$, $p$, $n$, …) together define the magnetic properties of matter (*vse skupaj definirajo magnetne lastnosti snovi*).

### Magnetic permeability (*magnetna permeabilnost*)

Similar to the electric field (*podobno kot za el. polje*: dielectric constant $\varepsilon$). It is tied to different categories of matter that behave differently (*vezana na različne kategorije snovi, ki se različno obnašajo*):

1. diamagnetic (*diamagnetne*), $\mu < 1$
2. paramagnetic (*paramagnetne*)
3. ferromagnetic (*feromagnetne*)

$$\vec{B} = \mu_0\mu\vec{H}$$

where $\vec{B}$ is the magnetic flux density (*gostota mag. polja*) and $\vec{H}$ the magnetic field strength (*jakost mag. polja*).

Example (*primer*): the magnetic field of a wire (*mag. polje žice*), field lines are circles around $I$:

- vacuum (*vakuum*): $B = \mu_0\underbrace{\frac{I}{2\pi r}}_{H}$
- in matter (*v snovi*): $B = \mu_0\frac{I}{2\pi r}\cdot\mu$

#### 1. Diamagnetic matter

The external field → currents → create and weaken the field (*zunanje polje → tokovi → ustvarijo in oslabijo polje*). In matter the field is weaker (the material pushes the field lines out — *material izrine silnice ven*).

#### 2. Paramagnetic matter

The opposite effect ($\mu > 1$): the field inside is strengthened (*polje v notranjosti ojačamo*). The matter pulls the field lines into itself (*pritegnila vase silnice snov*).

![[Physics 10 dia and paramagnetic.svg]]

In the notebook the dipoles $\vec{p}_m$ turn along the field lines of $\vec{B}$ ($\vec{B}_d$ is the field of a dipole). In an external field the dipoles are ordered, and then they scatter again (*zun. polje — dipoli urejeni → potem se razsujejo*): this is the trick used in **magnetic resonance imaging** (*trik pri slikanju z jedrsko mag. resonanco*). The magnet is calibrated to water molecules (*magnet kalibriran na mol. vode*), and the 3D image is corrected with machine learning (*korekcija 3D slike z machine learning*).

#### 3. Ferromagnetic matter

$\mu \gg 1$: steel, iron, cobalt (*jeklo, železo, kobalt*). When the dipoles get ordered, the system corrects itself and they stay ordered for longer (*ko se dipoli uredijo, se sistem samokorigira, urejene ostanejo dlje*).

**Domains** (*domene*): regions with their own orientation of $\vec{p}_m$. In a disordered system the moments cancel, so together $\sum\vec{p}_m \approx 0$ (*skupaj $\approx 0$, če je neurejeno*). In an external field $\vec{B}$ they align, and they stay ordered for a long time: this is how we get a **permanent magnet** (*dolgo časa bo urejeno — tako dobimo trajni magnet*).

![[Physics 10 magnetic domains.svg]]

The notebook also sketches a graph of the induced magnetisation (*induciran magnetizem*) and the permeability (*permeabilnost*); its axes are not labelled.

#### Hysteresis loop (*histerezna zanka*)

![[Physics 10 hysteresis loop.svg]]

- **Saturated** magnetic field (*saturirano mag. polje*, saturation — *zasičenje*, the maximal response — *max odziv*).
- **Remanent magnetic density** (*remanentna mag. gostota*) $B_r$: the density that remains when the field strength is switched off ($H = 0$). Because of it the magnet stays magnetised.
- **Coercive field strength** (*koercitivna jakost*) $H_c$: the opposite field strength with which we force (*prisilimo*) the density down to $B = 0$. This is how we demagnetise the magnet (*magnet razmagnetimo tako*).

(Script, p. 162, Fig. 15.1.)

Over time magnets demagnetise (*s časoma se magneti razmagnetijo*).

**Superconductors** (*superprevodniki*):

- conduct current without resistance,
- push out the whole magnetic field (*izrinejo vso mag. polje*), the Meissner effect (*Meissnerjev efekt*).

### Induction of electric voltage (*indukcija el. napetosti*)

Mechanical work → electrical work (*mehansko delo → električno*). What does this voltage depend on (*od česa je odvisna ta napetost*)?

- the external magnetic field (*zunanje mag. polje*),
- we change the magnetic field (the rate of change — *hitrost spreminjanja*) in the coil (*v tuljavo*).

Example: a loop $S$ rotating about an axis in the Earth's field $\vec{B}_z$ (*zemeljsko*). What changes (*spreminja se*) is the number of field lines through the loop / surface (*št. silnic skozi zanko/ploskev*).

![[Physics 10 magnetic flux.svg]]

$$\Phi_m = S\,\vec{n}\cdot\vec{B} = S\cdot B\cdot\cos\varphi \qquad (\vec{S} = \vec{n}\cdot S)$$

- $\varphi = 0$: the flux is maximal (*pretok maksimalen*), $\vec{n} \parallel \vec{B}$ (view from above — *pogled od zgoraj*),
- $\varphi = \frac{\pi}{2}$ $\Rightarrow$ $\Phi = 0$.

$$\Phi_m = \vec{B}\cdot\vec{S} \qquad \left(\Phi_m = \int_S \vec{B}\cdot d\vec{S}\right)$$

BTW, the trick (*trik*) for a non-homogeneous field: we split the surface into small pieces $d\vec{S}$ (*magnetno polje razdelimo na ploskvice*).

What about $\Phi_m$ through a coil (*kaj pa $\Phi_m$ skozi tuljavo*) with $N$ turns?

$$\Phi_m = \vec{B}\cdot\vec{S}\cdot N$$

The **magnetic flux** (*magnetni pretok*) has the unit

$$[\mathrm{V\,s} = \mathrm{T\cdot m^2}], \qquad \mathrm{T} = \frac{\mathrm{V\,s}}{\mathrm{m^2}}$$

#### Faraday's law of induction (*indukcijski oz. Faradayev zakon*)

$$\boxed{U_i = -\dot{\Phi}_m = -\frac{d\Phi_m}{dt}}$$

In which direction does the current flow (*v katero smer teče tok*)? The minus sign gives the direction of the current: **[[Lenz's Law|Lenz's rule]]** (*Lenzovo pravilo*). In words (*z besedami*): the direction of the induced current is such that the system opposes the change of $\Phi_m$ (*smer induciranega toka je taka, da se sistem upira spremembi*).

#### Example: square loop with a sliding bar (*kvadratna zanka, premična prečka*)

$\vec{B}$ homogeneous; we pull the sliding bar (*vlečemo*) with constant velocity $\vec{v}$. At $t = 0$ the loop has the side $a$, the bar has the length $L$. Constant $\vec{v}$ $\Leftrightarrow$ constant $\vec{F}_z$ because of the induction (*zaradi pojava indukcije*).

![[Physics 10 sliding bar.svg]]

$$\Phi_m = \underbrace{\vec{B}\cdot\vec{n}}_{B}\cdot S(t) = B\cdot L(a + vt)$$

Faraday:

$$U_i = -\dot{\Phi}_m = -B\cdot L\cdot v$$

In which direction does the current flow (*v kateri smeri steče tok*)? On the bar the magnetic force on a conductor acts (*na prečko deluje mag. sila na vodnik*):

$$\vec{F}_m = I\cdot\vec{L}\times\vec{B}$$

The force opposes the motion (*sila se upira premikanju*): $\vec{F}_m \sim (-\vec{v})$. So for uniform straight motion (*premo enakomerno gibanje*) we need

$$\vec{F}_z = -\vec{F}_m$$

This is Lenz's rule: we supply mechanical work (*to je Lenzovo pravilo — dovajamo mehansko delo*).

The opposite situation (*obratna situacija*) would be a system that accelerates itself, and we would get energy from nothing (*sistem, ki samega sebe pospešuje, energijo dobimo iz ničesar*).

$$I = \frac{U_i}{R}$$

$U_i$ creates the currents (*ustvarja $U_i$ in tokovi*). What happens to $\Phi_m$? $S(t)$ and $\Phi_m$ increase (*narašča*). The induced magnetic field $\vec{B}_i$ points in the direction opposite to the external one (*inducirano mag. polje kaže v nasprotni smeri zunanjega*): $\vec{B}_i$ decreases $\dot{\Phi}_m$ (*zmanjšuje*).

#### Practical uses (*praktično uporabno*)

- Recording on cassettes (*zapisovanje na kasete*) and on a hard disk platter (*ploščica na disku*): dipoles that we flip (*te dipole obračamo*).
  - writing (*pisanje*): magnetising and demagnetising (*magnetenje, razmagnetenje*),
  - reading (*branje*): induction (*indukcija*).
- Reading a bank card is also done by induction (*branje bančne kartice tudi induciranje*).

## Questions

- [ ] How exactly does the external field create currents in a diamagnet that weaken the field inside it?
- [ ] What does the graph of the induced magnetisation and the permeability in the notebook show (what is on the axes)?
- [ ] How do we get the direction of the induced current in the sliding-bar example directly from $U_i = -\frac{d\Phi_m}{dt}$, without the force on the bar?

## Connections

- Course: [[Physics]]
- Previous lecture: [[2026-12-01 - Magnetic Field, Ampère's Law and Lorentz Force - 9]]: magnetic dipole, $\vec{M}_m = \vec{p}_m\times\vec{B}$ for a compass, $B = \frac{\mu_0 I}{2\pi r}$ for a straight wire, the "topological trick" for a coil, the force on a wire $\vec{F}_m = I\vec{L}\times\vec{B}$
- Exercises: [[Sources/physics/photoNotes/vaje/vaje 10.pdf|vaje 10]]: electric circuits (*električna vezja*), Kirchhoff's laws: $\sum I_\text{in} = \sum I_\text{out}$ at a node and $\sum U = 0$ around a loop, capacitor voltage $U = \frac{e}{C}$, Ohm's law $U = RI$ with $[\frac{V}{A} = \Omega]$; resistors in parallel $\frac{1}{R_N} = \frac{1}{R_1} + \frac{1}{R_2}$ and in series $R_N = R_1 + R_2$ (*vzporedna, zaporedna vezava*), power on a resistor $P = UI = RI^2 = \frac{U^2}{R}$; circuit with $U_0 = 12$ V and $I_3 = 0{,}25$ A, giving $I_4 = 0{,}25$ A, $R_2 = 20\ \Omega$, $P_4 = 2{,}5$ W, $P_0 = 6$ W (task 10.1); signs in Kirchhoff's 2nd law ($+RI$ along the current, $-RI$ against it, $\mp U_0$ for the battery); two-loop circuit, $I_1 = -0{,}33$ A (negative, so the current flows the other way, *tok teče v drugo smer*), $P_{R_2} = 0{,}22$ W, $U_{ab} = \frac{10}{3}$ V (task 10.2); capacitors in series $\frac{1}{C_N} = \frac{1}{C_1} + \frac{1}{C_2}$ and in parallel $C_N = C_1 + C_2$ (*vezava kondenzatorjev*); capacitor network with $U = 7$ V reduced step by step, $C_N = \frac{4}{7}\ \mu$F, $C_{12} = \frac{2}{3}\ \mu$F, charge on $C_3$ from the loop $U = \frac{e_{12}}{C_{12}} + \frac{e_3}{C_3}$ (task 10.3, unfinished)
- [[2026-11-17 - Electric Field, Gauss's Law and Capacitors - 7]]: dielectric constant $\varepsilon$ and polarisation, the electric counterpart of $\mu$ and magnetisation; flux through a surface
- [[2026-11-24 - Capacitor Energy, Electric Current and Semiconductors - 8]]: electric current and Ohm's law ($I = \frac{U_i}{R}$)
- [[2026-11-03 - Angular Momentum, Kepler's Laws, Precession and Oscillations - 5]]: angular momentum $\vec{\Gamma} = \vec{r}\times m\vec{v}$, which the magnetic moment of an orbiting electron is proportional to
- [[Electromagnetic Induction]], [[Faraday's Law]], [[Lenz's Law]], [[Magnetic Flux]], [[Magnetic Dipole]], [[Ampere]], [[Magnetic Permeability]], [[Diamagnetism]], [[Paramagnetism]], [[Ferromagnetism]], [[Hysteresis]], [[Superconductivity]], [[Spin]], [[Magnetic Resonance Imaging]]
- [[Torque]], [[Cross Product]], [[Dot Product]]

## Sources

- Handwritten notes: [[Sources/physics/photoNotes/lectures/lecture 10.pdf|lecture 10]]
- M. Ambrožič, I. Drevenšek Olenik, M. Vilfan, *Fizika* (FRI, 2015): 14.4 (force on a wire, force between parallel wires $F = \mu_0 I_1 I_2 L/2\pi r$, attractive for equal directions, $2\cdot10^{-7}$ N and the definition of the ampere, p. 153–154), 14.5 (torque on a rectangular loop $M = ISB\sin\varphi$, $\vec{p}_m = IS\vec{n}$, $\vec{M} = \vec{p}_m\times\vec{B}$, p. 154–157), 15.2 (magnetisation, $\vec{B} = \mu\mu_0\vec{H}$, para- $\mu > 1$ and diamagnetic $\mu < 1$, p. 160–161), 15.3 (ferromagnets, hysteresis loop, $B_r$ and $H_c$, Curie temperature, p. 161–162), 16.1 (magnetic flux $\Phi_m = \vec{B}\cdot\vec{S}$ in V s = Wb, p. 163), 16.2 (induction, Lenz's rule, $U_i = -d\Phi_m/dt$, sliding bar $U_i = Bbv$, p. 164–165)
