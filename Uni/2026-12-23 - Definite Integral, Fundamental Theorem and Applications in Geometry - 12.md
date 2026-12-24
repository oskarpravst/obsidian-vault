---
type: "[[Lectures]]"
course: "[[Calculus]]"
date: 2026-12-23
week: "12"
---

# 2026-12-23 - Definite Integral, Fundamental Theorem and Applications in Geometry

## Main Idea

After the indefinite integral, the lecture introduces the **[[Definite Integral|definite integral]]** (*določeni integral*). The plan from the notebook: 1. signed area, 2. Newton–Leibniz, 3. examples.

1. **[[Riemann Sum|Riemann sum]]** (*Riemannova vsota*). Divide $[a, b]$ into $n$ pieces of width $\Delta x = \frac{b - a}{n}$ and add up $f(\xi_i)\,\Delta x$ with $\xi_i \in [x_{i-1}, x_i]$. This approximates the area under the graph. The definite integral is the limit for $n \to \infty$. If it exists independently of the choice of the $\xi_i$, $f$ is integrable, and every continuous function is integrable. Example: $\int_0^1 x^2\,dx = \frac{1}{3}$ straight from the definition.
2. **Geometric meaning**: signed area (*predznačena ploščina*). Area above the axis counts positive and area below negative. The area between two graphs is $\int(\text{upper} - \text{lower})$.
3. **Properties** (*lastnosti*):
   - linearity, swapping the bounds and additivity over intervals;
   - $\left|\int f\right| \le \int|f|$, monotonicity and estimates with $m$ and $M$;
   - odd and even functions on $[-a, a]$;
   - the average value $\mu$, and the mean value theorem $f(z) = \mu$ for continuous $f$.
4. **[[Fundamental Theorem of Calculus|Fundamental theorem of calculus]]** (*osnovni izrek integralskega računa*). For continuous $f$, $F(x) = \int_a^x f(t)\,dt$ is differentiable with $F' = f$. This gives the **Newton–Leibniz formula** $\int_a^b f(x)\,dx = G(b) - G(a)$ for any antiderivative $G$. Example: the distance driven is the integral of the speed. With substitution, the bounds change too.
5. **Applications in geometry**:
   - [[Solid of Revolution|volume of a solid of revolution]] $V = \pi\int_a^b f(x)^2\,dx$ and the area of its surface;
   - the volume of a pyramid $\frac{a^2v}{3}$ from slices;
   - the **[[Arc Length|length of a curve]]** (*dolžina krivulje*) $\ell(\gamma) = \int_a^b\sqrt{x'(t)^2 + y'(t)^2}\,dt$, with the circumference of a circle $2\pi r$ as the example.

## Notes

### OMA 12: Definite integral (*določeni integral*)

1. signed area (*predznačena ploščina*)
2. Newton–Leibniz
3. examples (*primeri*)

### Riemann sum (*Riemannova vsota*)

$f: [a, b] \to \mathbb{R}$. Divide $[a, b]$ into $n \in \mathbb{N}$ pieces:

$$\Delta x = \frac{b - a}{n}$$

![[Calculus 12 Riemann sum.svg]]

The Riemann sum is an approximation of the area under the graph of $f$ on $[a, b]$ (*približek ploščine pod grafom $f$ na $[a, b]$*):

$$I_n = f(\xi_1)\,\Delta x + f(\xi_2)\,\Delta x + \dots + f(\xi_n)\,\Delta x = \sum_{i=1}^{n} f(\xi_i)\,\Delta x, \qquad \xi_i \in [x_{i-1}, x_i]$$

For greater accuracy (*za večjo natančnost*) $n \to \infty$.

The **definite integral** of $f$ on $[a, b]$ (*določeni integral $f$ na $[a, b]$*):

$$\int_a^b f(x)\,dx = \lim_{n \to \infty} I_n$$

If the definite integral exists (*če določeni integral obstaja*) independently of the choice of the $x_i$ (*neodvisno od izbir $x_i$*), $f$ is **integrable** (*integrabilna*).

→ Every continuous function is integrable (*vsaka zvezna funkcija je integrabilna*).

#### Example: $\int_0^1 x^2\,dx$

Take $\Delta x = \frac{1}{n}$ and $\xi_k = \frac{k}{n}$:

$$I_n = \sum_{k=1}^{n}\left(\frac{k}{n}\right)^2\cdot\frac{1}{n} = \sum_{k=1}^{n}\frac{k^2}{n^3}$$

![[Calculus 12 x squared Riemann sum.svg]]

The sum of squares we computed before (*to smo izračunali prej*):

$$= \frac{1}{n^3}\sum k^2 = \frac{\frac{n(n+1)(2n+1)}{6}}{n^3} \xrightarrow{n \to \infty} \frac{1}{3}$$

### Geometric meaning of $\int_a^b f(x)\,dx$ (*geometrijski pomen*)

**Signed area** (*predznačena ploščina*): the area above the axis is counted with $+$, the area below with $-$.

![[Calculus 12 signed area.svg]]

$$\int_a^b g(x)\,dx = B - A - C$$

Area between two graphs: upper minus lower (*zgornja − spodnja*):

![[Calculus 12 area between graphs.svg]]

$$\int_a^b\big(f(x) - g(x)\big)\,dx$$

### Properties (*lastnosti*)

**a) Linearity** (*linearnost*):

$$\int_a^b\big(f(x) + \alpha\,g(x)\big)\,dx = \int_a^b f(x)\,dx + \alpha\int_a^b g(x)\,dx, \qquad \forall\alpha \in \mathbb{R}$$

**b)** Swapping the bounds:

$$\int_a^b f(x)\,dx = -\int_b^a f(x)\,dx$$

**c)**

$$\int_a^b|f(x)|\,dx \ \ge\ \left|\int_a^b f(x)\,dx\right|$$

The left side is $A + B$, the right side $|A - B|$:

![[Calculus 12 absolute value and additivity.svg]]

**d)** Additivity (right in the sketch above):

$$\int_a^b f(x)\,dx = \int_a^c f(x)\,dx + \int_c^b f(x)\,dx, \qquad \forall c \in [a, b]$$

**e)**

$$f(x) \ge 0\ \ \forall x \in [a, b] \;\Rightarrow\; \int_a^b f(x)\,dx \ge 0$$

**f)**

$$f(x) \le g(x),\ \forall x \in [a, b] \;\Rightarrow\; \int_a^b f(x)\,dx \le \int_a^b g(x)\,dx$$

**g)** Odd and even functions:

$$f \text{ odd (\textit{liha})} \;\Rightarrow\; \int_{-a}^{a} f(x)\,dx = 0 \qquad\qquad f \text{ even (\textit{soda})} \;\Rightarrow\; \int_{-a}^{a} f(x)\,dx = 2\int_0^a f(x)\,dx$$

![[Calculus 12 odd and even.svg]]

**h)** With $m = \min\limits_{x \in [a, b]} f(x)$ and $M = \max\limits_{x \in [a, b]} f(x)$:

$$m(b - a) \le \int_a^b f(x)\,dx \le M(b - a)$$

**i) Average value** of $f$ on $[a, b]$ (*povprečna vrednost*):

$$\mu = \frac{1}{b - a}\int_a^b f(x)\,dx$$

If $f$ is continuous, there is a $z \in [a, b]$ with $f(z) = \mu$ (*če je $f$ zvezna, $\exists z \in [a, b]$*):

![[Calculus 12 average value.svg]]

### Fundamental theorem of calculus (*osnovni izrek integralskega računa*)

If $f: [a, b] \to \mathbb{R}$ is continuous (*zvezna*), then

$$F(x) = \int_a^x f(t)\,dt$$

is a differentiable function (*odvedljiva funkcija*) and its derivative is $F'(x) = f(x)$. So $F(x) = \int f(x)\,dx$ with a suitable constant (*z ustrezno konst.*).

**Newton–Leibniz formula** (*Newton-Leibnizova formula*): let $G = \int f(x)\,dx$. Then

$$\int_{a'}^{b'} f(x)\,dx = G(b') - G(a')$$

The constants cancel (*konstanti se odštejeta*), so this holds for every indefinite integral $G$ (the $+C$ is subtracted away).

Proof (with the fundamental theorem — *dokaz z osnovnim izrekom*):

$$\int_{a'}^{b'} f(x)\,dx = \int_a^{b'} f(x)\,dx - \int_a^{a'} f(x)\,dx = F(b') - F(a')$$

#### Example: driving for one hour (*zgled: vozim se 1 uro*)

How far do I drive in one hour (*kolikšno razdaljo prevozim v 1 uri*)? With $v(0) = 60$ km/h, the first guess is $60\ \text{km/h}\cdot 1\ \text{h}$. Better and better estimates:

$$v(0) = 60\ \text{km/h},\quad v\left(\tfrac{1}{2}\right) = 70\ \text{km/h}: \qquad 60\cdot\tfrac{1}{2} + 70\cdot\tfrac{1}{2}$$

$$v\left(\tfrac{1}{4}\right) = 55,\quad v\left(\tfrac{3}{4}\right) = 80: \qquad 60\cdot\tfrac{1}{4} + 55\cdot\tfrac{1}{4} + 70\cdot\tfrac{1}{4} + 80\cdot\tfrac{1}{4}$$

$$v\left(\tfrac{1}{8}\right) = 58,\quad v\left(\tfrac{3}{8}\right) = 65,\quad v\left(\tfrac{5}{8}\right) = 75,\quad v\left(\tfrac{7}{8}\right) = 79: \qquad 60\cdot\tfrac{1}{8} + 58\cdot\tfrac{1}{8} + 55\cdot\tfrac{1}{8} + 65\cdot\tfrac{1}{8} + \dots + 79\cdot\tfrac{1}{8}$$

Each term is $f'(x)\cdot\Delta x$, and the sum is

$$= f(1\ \text{h}) - f(0\ \text{h}), \qquad s = \int_a^b v(t)\,dt$$

#### Examples (*primeri*)

$$\int_0^1 x^2\,dx = \frac{x^3}{3}\Big|_0^1 = \frac{1^3}{3} - \frac{0^3}{3} = \frac{1}{3}$$

$\frac{x^3}{3}$ is one of (*eden izmed*) $\int x^2\,dx$.

$$\int_1^2(3x^2 + 2x + 1)\,dx = \left(\frac{3x^3}{3} + \frac{2x^2}{2} + x\right)\Big|_1^2 = 2^3 + 2^2 + 2 - (1^3 + 1^2 + 1)$$

With substitution, $t = 1 + x$, $dt = dx$. The bounds change (*spremenijo se meje*): $x = 0 \to t = 1$, $x = e - 1 \to t = e$:

$$\int_0^{e-1}\frac{1}{1 + x}\,dx = \int_1^e\frac{1}{t}\,dt = \ln|t|\,\Big|_1^e = \ln e - \ln 1 = 1$$

Or (safer — *ali pa (bolj varno)*) first the indefinite integral, then the original bounds:

$$\int\frac{1}{1 + x}\,dx = \int\frac{1}{t}\,dt = \ln|t| + C = \ln|x + 1| + C$$

$$\int_0^{e-1}\frac{1}{1 + x}\,dx = \ln|1 + x|\,\Big|_0^{e-1} = \ln|e| - \ln 1 = 1$$

### Volume of a solid of revolution (*prostornina vrtenine*)

$f: [a, b] \to [0, \infty)$. Rotate the graph around the $x$ axis. A thin slice at $z$ of width $dx$ is a disc of radius $f(z)$:

![[Calculus 12 solid of revolution.svg]]

$$\mathrm{Vol}(\text{slice}) = \pi\big(f(z)\big)^2\,dx$$

$$V = \pi\int_a^b\big(f(z)\big)^2\,dx$$

**Area of the surface of a solid of revolution** (*površina plašča vrtenine*):

$$P = 2\pi\int_a^b f(x)\sqrt{1 + \big(f'(x)\big)^2}\,dx$$

![[Calculus 12 surface of revolution.svg]]

#### Example: volume of the solid of revolution of $\sqrt{x}$ on $[1, 2]$

![[Calculus 12 sqrt x revolution.svg]]

$$V = \pi\int_1^2 x\,dx = \pi\cdot\frac{x^2}{2}\Big|_1^2 = 2\pi - \frac{\pi}{2} = \frac{3\pi}{2}$$

#### Volume of a pyramid (*prostornina piramide*)

A square pyramid with base side $a$ and height $v$. A horizontal slice at height $z$ with thickness $\Delta z$ is a square with side $r(z)$:

![[Calculus 12 pyramid.svg]]

$$V = \int_0^v\big(r(z)\big)^2\,dz$$

What is $r(z)$ (*kaj je $r(z)$*)? A line from $a$ at $z = 0$ to $0$ at $z = v$:

$$r(z) = a - \frac{a}{v}z, \qquad r(v) = a - \frac{a}{v}v = 0$$

$$V = \int_0^v\left(a - \frac{a}{v}z\right)^2 dz = \int_0^v\left(a^2 - \frac{2a^2}{v}z + \frac{a^2}{v^2}z^2\right)dz = \left(a^2z - 2\frac{a^2}{v}\frac{z^2}{2} + \frac{a^2}{v^2}\frac{z^3}{3}\right)\Big|_0^v$$

$$= a^2v - \frac{a^2}{v}v^2 + \frac{a^2v^3}{v^2\cdot 3} = \frac{a^2v}{3}$$

$a^2$ is the area of the base (*osn. pl.*).

### Length of a curve (*dolžina krivulje*)

Approximating with horizontal and vertical steps is not ok (*ni ok*): the sum of the lengths of the segments (*vsota dolžin segmentov*) is always $(c - a) + (d - b)$, however small the steps.

![[Calculus 12 arc length.svg]]

Instead we follow the tangents (*tangente*) $\gamma'(t_0) = (x'(t_0), y'(t_0))$. The finer the polygon, the larger the length, and the more precisely we measure (*vedno večja bo dolžina, bolj natančno kot merimo*).

$\gamma: [a, b] \to \mathbb{R}^2$ differentiable in $t$ (*odvedljiva po $t$*), $t \mapsto (x(t), y(t))$:

$$\text{tangent: } \gamma'(t) = (x'(t), y'(t)), \qquad \|\gamma'\| = \sqrt{(x')^2 + (y')^2}$$

$$\ell(\gamma) = \int_a^b\sqrt{\big(x'(t)\big)^2 + \big(y'(t)\big)^2}\,dt$$

If $\gamma$ is the graph of a function $f$ (*v primeru, da je $\gamma$ graf funkcije $f$*), $\gamma(t) = (t, f(t))$:

$$\ell(\gamma) = \int_a^b\sqrt{1 + \big(f'(x)\big)^2}\,dx$$

**Example: the circumference of a circle** (*dolžina krožnice*):

$$\gamma(t) = (r\cos t,\ r\sin t), \qquad \gamma' = (-r\sin t,\ r\cos t), \qquad \|\gamma'\| = r$$

$$\ell = \int_0^{2\pi} r\,dl = r\cdot 2\pi$$

## Questions

- [ ] Why does the staircase approximation of a curve not converge to its length, while the polygon along the curve does?
- [ ] Where does the factor $\sqrt{1 + f'(x)^2}$ in the surface area of a solid of revolution come from (the slanted band of a frustum)?
- [ ] Why does the mean value theorem $f(z) = \mu$ need $f$ to be continuous?

## Connections

- Course: [[Calculus]]
- Previous lecture: [[2026-12-16 - Taylor Polynomial in Two Variables and Indefinite Integral - 11]]: [[Indefinite Integral|indefinite integral]], antiderivative, [[Integration by Substitution|substitution]], the table of basic integrals
- [[2026-11-11 - Limits of Functions, Continuity and Zeros of Continuous Functions - 6]]: continuous functions, the intermediate value property behind $f(z) = \mu$
- [[2026-11-04 - Series and Convergence Tests - 5]]: sums and limits of sums ($\sum k^2$)
- [[2026-11-25 - Partial Derivatives, Directional Derivative, Gradient and Gradient Descent - 8]]: paths and tangent vectors
- [[Definite Integral]], [[Riemann Sum]], [[Fundamental Theorem of Calculus]], [[Integral|integral]], [[Solid of Revolution]], [[Arc Length]], [[Derivative]]

## Sources

- Handwritten notes: [[Sources/calculus/photoNotes/lectures/lecture 12.pdf|lecture 12]]
- *Analiza I* (skripta), chapter 5 *Integral*:
  - 5.2 definite integral, Riemann sum (Definicija 79–81) [[Sources/calculus/skripta.pdf#page=167|pp. 157–158]];
  - 5.4 properties of the definite integral (Trditev 33, Posledica 27, Izrek 57) [[Sources/calculus/skripta.pdf#page=181|pp. 171–173]];
  - 5.5–5.6 the integral as a function of its upper bound, the fundamental theorem and the Leibniz formula (Posledica 28, Izrek 59) [[Sources/calculus/skripta.pdf#page=188|pp. 178–179]];
  - 5.7 the average of a function (Definicija 85, Trditev 34) [[Sources/calculus/skripta.pdf#page=191|p. 181]];
  - 5.8 substitution in the definite integral [[Sources/calculus/skripta.pdf#page=192|p. 182]];
  - 5.11.1 length of a path (Izrek 70) [[Sources/calculus/skripta.pdf#page=210|pp. 200–201]];
  - 5.12 areas between graphs [[Sources/calculus/skripta.pdf#page=220|p. 210]].
