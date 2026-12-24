---
type: "[[Lectures]]"
course: "[[Physics]]"
date: 2026-12-01
week: "9"
---

# 2026-12-01 - Magnetic Field, Ampère's Law and Lorentz Force

## Main Idea

The lecture starts **magnetism** (*magnetno polje*). The sources of a [[Magnetic Field|magnetic field]] are permanent magnets and electric currents (moving charges), and the magnetic force acts only between moving charges and currents. A permanent magnet is a [[Magnetic Dipole|magnetic dipole]] with the dipole moment $\vec{p}_m$ [A m²]: cutting it always gives new dipoles, because **magnetic monopoles do not exist**. The field is described by the magnetic flux density $\vec{B}$ [T = V s/m²], whose field lines are always **closed loops** (inside the magnet from S to N). A dipole in a homogeneous field feels the torque $\vec{M}_m = \vec{p}_m \times \vec{B}$ and has the energy $W_m = -\vec{p}_m \cdot \vec{B}$, but no net force, which is how a compass works. The Earth has a magnetic field that deflects the solar wind towards the poles (aurora). The field of currents can be computed with the Biot–Savart law or, when there is symmetry, with [[Ampère's Law|Ampère's law]] $\oint \vec{B}\cdot d\vec{s} = \mu_0 I$: a straight wire gives $B = \frac{\mu_0 I}{2\pi r}$, inside a thick conductor $B \propto r$, a solenoid $B = \frac{\mu_0 N I}{L}$ and a toroid $B = \frac{\mu_0 N I}{2\pi r}$. The magnetic part of the [[Lorentz Force|Lorentz force]], $\vec{F}_m = e\vec{v}\times\vec{B}$, is perpendicular to the velocity, so a charge in a homogeneous field moves in a circle ($mv = erB$, with a relativistic correction in accelerators), and a wire with current feels $\vec{F}_m = I\vec{L}\times\vec{B}$.

## Notes

### Magnetic field (*magnetno polje*): history and sources

- Ancient Greece, Magnesia (*Antična Grčija, Magnezija*): the first descriptions of magnetic fields come from Aristotle (*izhajajo od Aristotla*), who describes Thales of Miletus (*Tales iz Mileta*, the one from Thales's theorem).
- 1600: the modern description of magnetism (*moderni opis magnetizma*).
- Magnets were used for navigation systems (*sistemi navigacije*): the Earth has its own magnetic field (*Zemlja ima svoje mag. polje*), so magnets turn into a particular direction.

**Sources** (*izvori*):

- permanent magnets (*trajni magneti*),
- electric currents can also be sources of the magnetic field (*električni tokovi so lahko izvori mag. polja*), i.e. a moving charge (*gibajoči naboj*).

The field acts with forces and torques (*vpliva s silami in navori*) on other magnets and on moving charges. **The magnetic force acts only between moving charges / currents** (*magnetna sila deluje samo med gibajočimi naboji / tokovi*).

### Magnetic dipole (*magnetni dipol*)

Depending on their orientation, two magnets can attract or repel each other (*glede na orientacijo lahko privlačita ali odbijata*). This resembles the [[Electric Dipole|electric dipole]], and the dipole is the basic (physical) description of a magnet (*osnovni opis magneta — fizikalni opis*): permanent magnets are magnetic dipoles (*trajni magneti so magnetni dipoli*). Example: a compass (*kompas*).

![[Physics 9 magnets attract and repel.svg]]

$\vec{p}_m$ … the **magnetic dipole** (moment), unit $[\mathrm{A\,m^2}]$.

**Trick** (*trik*): if we cut an electric dipole, we get a $+$ and a $-$ charge. If we cut a magnet, we again get a dipole (*razrežemo in spet dobimo dipol*), and so on down to the atomic structure (*do atomske strukture*).

![[Physics 9 cutting a magnet.svg]]

**Magnetic monopoles do not exist!** (*ne obstajajo magnetni monopoli!*) There are theories of the origin of the universe that say magnetic monopoles exist and fly through the universe (sub-atomic size): "dots that fly through the sky and glow" (*pikice, ki letijo skozi nebo in se svetijo*), the Polyakov monopole (*Poljakov monopol*).

Quarks and electrons have a magnetic dipole moment, i.e. they have magnetic properties (*imajo mag. lastnosti*).

### Magnetic field of a dipole: field lines

![[Physics 9 dipole field lines.svg]]

- $\vec{B}$ … the **magnetic flux density** (*gostota magnetnega polja*), unit $\left[\frac{\mathrm{V\,s}}{\mathrm{m}^2}\right] = [\mathrm{T}]$, tesla.
- $|\vec{B}| \propto$ number of field lines per m² (*št. silnic / m²*).
- Inside the magnet (*znotraj magneta*) the lines go $S \to N$, outside (*zunaj*) $N \to S$.

This is connected with the fact that there are no monopoles: the field lines are **always closed loops** (*vedno so zaključene zanke*), the most common mistake at the oral exam (*najpogostejša napaka na ustnem izpitu!*).

### Dipole in a homogeneous field

Recycled from the electric field (*recikliramo*): an electric dipole in a homogeneous electric field:

$$\vec{M}_e = \vec{p}_e \times \vec{E}, \qquad W_e = -\vec{p}_e \cdot \vec{E}, \qquad \vec{F}_e = 0 \text{ on the dipole}$$

The same for the magnetic field, with the **magnetic dipole moment** (*magnetni dipolni moment*):

$$\vec{M}_m = \vec{p}_m \times \vec{B}, \qquad W_m = -\vec{p}_m \cdot \vec{B}, \qquad \vec{F}_m = 0$$

This is the behaviour of a compass (*to je vedenje kompasa*): the compass aligns with the direction of the field lines (*se bo uredil v smeri silnic*).

![[Physics 9 dipoles in homogeneous field.svg]]

### The Earth's magnetic field (*Zemlja*)

- The Earth has a magnetic field; its dipole is upside down (*dipol je obrnjen na glavo*).
- The Coriolis force causes the magnet (*Coriolisova sila povzroča magnet*). In nature this happened by chance and it can change: through history the Earth has already swapped its poles (*je Zemlja že zamenjala pol*). When magma cools, we can see how the field was oriented through time (*pri ohlajanju magme se vidi, kako je orientiran skozi čas*).

**Aurora** (*severni sij*): in the Sun, nuclear reactions bubble violently (*brbotanje burnih reakcij*); as a consequence, uneven energy is released and we can get smaller explosions (a bubble explodes on the Sun — *mehurček eksplodira na soncu*). Elementary particles / light nuclei and huge energy erupt and spread towards the Earth (**solar wind**). The Earth has a strong magnetic field that redirects it (*ga preusmerja*): the field deflects the moving particles (*polje gibajoče delce uklanja*), some of them get through, mostly at the poles. When these particles enter the atmosphere they start to glow, the aurora (they excite the air — *vzbujajo zrak*). Flares (larger particles) give an aurora also in Slovenia.

- On a transoceanic flight (about 12 km) particles pass through us, so we are irradiated a lot (*zelo sevamo*); pilots get a lot of radiation.
- The problem are particles with lower (medium) energy, which stop in our organs (*se ustavijo v naših organih*).
- Boeing put in lead (*svinec*), which would go through the pilot and created new particles with lower, more dangerous energy.
- The ISS has thin walls (*tanke stene*).

### Field of a dipole, induction constant

Description of the magnetic field that a dipole creates (we do not need to know it — *ne rabimo znati*):

$$\vec{B}(\vec{r}) = \frac{\mu_0}{4\pi}\left(\frac{3(\vec{p}_m\cdot\vec{r})\,\vec{r}}{r^5} - \frac{\vec{p}_m}{r^3}\right)$$

The force between two (magnetic) dipoles is a very strange formula (*zelo čudna formula*).

**Induction constant** (*indukcijska konstanta*):

$$\mu_0 = 4\pi\cdot 10^{-7}\ \frac{\mathrm{V\,s}}{\mathrm{A\,m}} \qquad (4\pi \text{ by convention — } \textit{po dogovoru})$$

### Two ways to compute the magnetic field around electric currents

1. **Biot–Savart law** (*Biot-Savartov zakon*, we do not need to know it): the current travels along the current line (*po tokovnici*), and the magnetic field is
   $$\vec{B} = \frac{\mu_0 I}{4\pi}\oint\frac{d\vec{s}\times\vec{r}}{r^3}$$
   The hard way, but numerically stable (*numerično stabilen*).
2. The easier way (*lažji način*): **[[Ampère's Law|Ampère's law]]** (*Amperov zakon*), the magnetic field around electric currents:

$$\mu_0 I = \oint_{\partial S}\vec{B}\cdot d\vec{s}$$

where $\partial S$ is the boundary of the surface $S$ (*rob ploskve*) and $I$ the current through $S$.

![[Physics 9 Ampere loop.svg]]

#### Example: straight conductor (*ravni vodnik, žica*), $\vec{B} = ?$

The current goes through the surface $S$ (*tok skozi ploskev S*). From the front (front view — *sprednji pogled*) $\partial S$ is a circle with radius $r$. The direction is a matter of convention (*smer je stvar dogovora*); positive convention (*pozitivni dogovor*): right-handed around the current.

![[Physics 9 straight wire.svg]]

$\vec{B} \parallel d\vec{s}$, so

$$\oint_{\partial S}\vec{B}\cdot d\vec{s} = \oint_{\partial S}B\,ds = B\cdot s = B\cdot 2\pi r$$

where $s$ is the circumference (*obseg*). So $\mu_0 I = B\cdot 2\pi r$:

$$\boxed{B = \frac{\mu_0 I}{2\pi r}}$$

#### Example: the field inside a conductor with radius $R$ (*znotraj vodnika*)

For $r < R$ only part of the current, $I_S$, goes through the surface $S$:

![[Physics 9 thick conductor.svg]]

$$I_S = \frac{I}{\pi R^2}\cdot\underbrace{\pi r^2}_{S}, \qquad I_S = j_e\cdot S, \qquad I_S = \vec{j}_e\cdot\vec{n}\,S = \vec{j}_e\cdot\vec{S}$$

with $j_e$ the electric current density (*gostota el. toka*). Then

$$\mu_0\cdot\frac{I}{\pi R^2}\cdot\pi r^2 = B\cdot 2\pi r \implies B = \mu_0\cdot\frac{I}{2\pi R^2}\cdot r \implies B \propto r$$

(Similar to the shell theorem — *shells theorem podobno*.) Inside $B \propto r$, outside $B \propto \frac{1}{r}$, with the maximum at $r = R$.

We look for symmetries, so we guessed the result (*rezultat smo ugnali*). For the general case without symmetry, Biot–Savart is better.

### Ampère's law for a coil (*Amperov zakon za tuljavo*)

The field inside a coil: (1) coil, (2) solenoid. The individual fields add up (*posamezna polja se seštevajo*): the field inside is approximately homogeneous, and the field outside is negligible (the difference is that the coil leaks a little — *tuljava malo pušča*). Approximation: $\vec{B}_\text{outside} \approx 0$.

A coil with $N$ turns (the notebook writes *naboji*) and length $L$ (solenoid), a straight coil (*ravna tuljava*):

![[Physics 9 solenoid.svg]]

$$\oint_{\partial S}\vec{B}\cdot d\vec{s} = B\cdot L, \qquad I_S = I\cdot N$$

because $N$ turns are inside the loop (*N navojev znotraj*). Topological trick (*topološki trik*): the current is $N\times$ larger.

$$\mu_0 I_S = B\cdot L \implies |\vec{B}| = B = \frac{\mu_0 N I}{L}, \qquad B \propto \frac{N}{L}$$

#### Toroidal coil (*toroidalna tuljava*)

The magnetic field of a coil that is toroidal, with $N$ loops (*N zank*): $\vec{B}$ inside $\neq 0$, $\vec{B}$ outside $\approx 0$.

![[Physics 9 toroid.svg]]

$$\mu_0 N I = B\cdot 2\pi r \implies B = \frac{\mu_0 N I}{2\pi r}$$

### Lorentz force (*Lorentzova sila*)

The force on a moving charge in a magnetic field (*sila na gibajoč se naboj v mag. polju*):

$$\vec{F}_m = e\,\vec{v}\times\vec{B}$$

Strictly, this is the **magnetic force**; the Lorentz force is the total force when an electric field acts as well (script, eq. 14.14 and 14.16, p. 151):

$$\vec{F} = e\vec{E} + e\,\vec{v}\times\vec{B}$$

![[Physics 9 Lorentz force.svg]]

$\vec{F}_m \perp \vec{v}$, so in a homogeneous field ($\vec{B} = $ const) the motion is **circular** (*bo gibanje: kroženje*). Let's say $\vec{v}\perp\vec{B}$. The magnetic force is the [[Centripetal Force|centripetal force]] (condition for circular motion — *pogoj za kroženje*):

$$F_m = evB = \frac{mv^2}{r} = (m\,a_r) \implies erB = \underbrace{mv}_{G}$$

- Particles in a detector leave a track, and from it we find out which particle it is (that is why detectors have coils — *zato imajo detektorji tuljave*). The same in accelerators (*pospeševalnik*).
- LHC: dipole magnets bend the protons that circle in it (*dipolni magneti, ki ukrivljajo protone*); the path must be a circle (*tir mora biti krožnica*).
- $G$ with relativity (*relativnosti*):
  $$G = m v\gamma = \frac{mv}{\sqrt{1 - \frac{v^2}{c^2}}}$$
  with a small accelerator (*majhen pospeševalnik*).

### Force on a current-carrying conductor (*sila na tokovni vodnik*)

![[Physics 9 force on a wire.svg]]

A piece of conductor with length $L$ and cross-section $S$. On one charge $\vec{F}_1 = e\vec{v}\times\vec{B}$, on all $N$ charges

$$\vec{F}_N = Ne\,\vec{v}\times\vec{B}$$

The current density, with $\frac{N}{V} = n$ the density of charge carriers (*gostota nosilcev*):

$$\vec{j}_e = e\cdot\left(\frac{N}{V}\right)\cdot\vec{v} \quad / \cdot V$$

$$V\cdot\vec{j}_e = eN\vec{v}, \qquad S\cdot L\cdot\vec{j}_e = eN\vec{v}$$

$$\underbrace{\vec{j}_e\cdot S}_{I\cdot\vec{n}}\cdot L = I\cdot\vec{n}\cdot L = I\cdot\vec{L}$$

where $\vec{n}$ is the direction of the current (*smer toka*). The "ugly hack" (*grd hack*): $\vec{L} = L\cdot\vec{n}$, the length of the conductor (*dolžina vodnika*) in the direction of the electric current (*smer el. toka*). So

$$\boxed{\vec{F}_m = \vec{F}_N = I\,\vec{L}\times\vec{B}}$$

## Questions

- [ ] What does "the Coriolis force causes the magnet" mean for the Earth's field? How does the Earth's rotation take part in creating the field (geodynamo)?
- [ ] Why did the lead shielding (Boeing) create particles that are more dangerous to the pilot?
- [ ] How does Ampère's law $\mu_0 I = \oint \vec{B}\cdot d\vec{s}$ show that $B_\text{outside} \approx 0$ for a long solenoid?
- [ ] How do we get the torque $\vec{M}_m = \vec{p}_m\times\vec{B}$ on a current loop from $\vec{F}_m = I\vec{L}\times\vec{B}$?

## Connections

- Course: [[Physics]]
- Previous lecture: [[2026-11-24 - Capacitor Energy, Electric Current and Semiconductors - 8]]: electric current, current density $\vec{j}_e = e_1 n_e\vec{v}_d$ and the density of charge carriers, used for the force on a wire
- Exercises: [[Sources/physics/photoNotes/vaje/vaje 9.pdf|vaje 9]]: electrostatics, Coulomb's law and the influence constant $\varepsilon_0 = 8{,}85\cdot10^{-12}$ As/Vm, electrostatic energy $W_{el} = \frac{e_1e_2}{4\pi\varepsilon_0 r}$, potential of a point charge $V(r) = \frac{e}{4\pi\varepsilon_0 r}$, voltage as a difference of potentials, field of a point charge; four charged balls at the corners of a square, largest speed from energy conservation $4W_1 + 2W_2 = 4W_{kin}$, $v = 0{,}21$ m/s (task 9.1 b); work to move a charge along a charged rod, $A = \Delta W$ with $\ln\frac{a+L}{a}$, $A = 5{,}8\cdot10^{-5}$ J (task 9.2), derivation from the board ([[Sources/physics/photoNotes/vaje/vaja 9 na tabli.pdf|vaja 9 na tabli]]): rod of length $L = 1$ m with charge $e_p = 3$ pAs (*p … piko*, $10^{-12}$), point charge $e_k$ moved from $a_1 = 20$ cm to $a_2 = 40$ cm from the end of the rod, linear charge density $\lambda = \frac{e_p}{L} = \frac{\Delta e_p}{\Delta x}$, so a piece $\Delta x$ carries $\Delta e_p = \frac{e_p\,\Delta x}{L}$ and has energy $\Delta W_{el} = \frac{\Delta e_p\,e_k}{4\pi\varepsilon_0(a_1 + x)} = \frac{e_p\,\Delta x\,e_k}{4\pi\varepsilon_0L(a_1 + x)}$, summed $W_{el} = \int_0^L\frac{e_pe_k}{4\pi\varepsilon_0L(a_1 + x)}\,dx$, with $u = a_1 + x$, $du = dx$: $W_{el} = \frac{e_pe_k}{4\pi\varepsilon_0L}\left[\ln(a_1 + L) - \ln a_1\right] = \frac{e_pe_k}{4\pi\varepsilon_0L}\ln\frac{a_1 + L}{a_1}$; $A = e_1 U$, $U = \int\vec{E}\cdot d\vec{r}$, capacitor $E = \frac{U}{d}$, $C = \frac{e}{U}$, plate capacitor $C = \varepsilon\varepsilon_0\frac{A}{d}$; ball on a string between charged plates, $E = \frac{\sigma}{\varepsilon_0}$, $F_e = F_g = 9{,}81$ N, $\varphi = 45°$, $F_v = 13{,}87$ N, after cutting the string $t = 0{,}36$ s and $v = 5$ m/s (task 9.3, from the 2020 exam); Ohm's law, circuits and Kirchhoff's laws: $\sum I_\text{in} = \sum I_\text{out}$ (charge is conserved) and $\sum U = 0$ around a closed loop
- [[2026-11-17 - Electric Field, Gauss's Law and Capacitors - 7]]: electric dipole in a homogeneous field ($\vec{M}_e = \vec{p}_e\times\vec{E}$, $W_e = -\vec{p}_e\cdot\vec{E}$), field lines, and [[Gauss's Law|Gauss's law]], which plays the same role for $\vec{E}$ as Ampère's law for $\vec{B}$
- [[2026-10-20 - Forces, Work, Energy and Momentum - 3]]: the [[Shell Theorem|shell theorem]], which the notebook compares with $B \propto r$ inside a conductor
- [[2026-10-13 - Circular Motion and Newton's Laws - 2]]: [[Circular Motion|circular motion]] and the [[Centripetal Force|centripetal force]] $\frac{mv^2}{r}$
- [[Magnetic Field]], [[Magnetic Dipole]], [[Ampère's Law]], [[Biot–Savart Law]], [[Lorentz Force]], [[Solenoid]], [[Toroid]], [[Magnetic Monopole]], [[Aurora]]
- [[Cross Product]]: $\vec{v}\times\vec{B}$, $\vec{L}\times\vec{B}$, $\vec{p}_m\times\vec{B}$; [[Torque]]; [[Dot Product]]: $W_m = -\vec{p}_m\cdot\vec{B}$
- [[Electric Current]], [[Electric Dipole]], [[Special Relativity]] ($\gamma$ in accelerators)

## Sources

- Handwritten notes: [[Sources/physics/photoNotes/lectures/lecture 9.pdf|lecture 9]]
- M. Ambrožič, I. Drevenšek Olenik, M. Vilfan, *Fizika* (FRI, 2015): 14.1 (magnetic dipoles, $\vec{p}_m$ in A m² from S to N, no monopoles, $\mu_0 = 4\pi\cdot10^{-7}$ V s/A m fixed exactly, p. 143–144), 14.2 (magnetic field $\vec{B}$ in T = V s/m², field of a dipole, p. 145–146), 14.3 (sources: straight wire $B = \mu_0I/2\pi r$, solenoid $B = \mu_0NI/l$, Biot–Savart law, p. 146–150), 14.4 (magnetic force $\vec{F}_m = e\vec{v}\times\vec{B}$, circular motion $mv = eRB$, relativistic $m\gamma v = eRB$, force on a wire $\vec{F} = I\vec{L}\times\vec{B}$, p. 151–154), 14.5 (torque and potential energy of a dipole, p. 154–157)
