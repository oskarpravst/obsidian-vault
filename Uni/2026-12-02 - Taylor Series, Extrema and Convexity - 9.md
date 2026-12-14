---
type: "[[Lectures]]"
course: "[[Calculus]]"
date: 2026-12-02
week: "9"
---

# 2026-12-02 - Taylor Series, Extrema and Convexity

## Main Idea

The lecture covers **applications of the [[Derivative|derivative]]** (*uporaba odvoda*).

1. **Approximation of functions** (*aproksimacija funkcij*). Real numbers are approximated by their decimal digits, and functions are approximated by [[Power Series|power series]] (*potenčne vrste*). We approximate $f$ around $x_0$ with a constant ($T_0$), with the tangent ($T_1$), with a polynomial of degree 2 ($T_2$) and finally with a polynomial of degree $n$: the **Taylor polynomial** (*Taylorjev polinom*) $T_n$. The error of the approximation is the **remainder** (*ostanek*) $R_n$.
2. **[[Taylor Series|Taylor series]]** (*Taylorjeva vrsta*). If $R_n \to 0$, the series equals $f$. Examples: $e^x$, $\sin x$, $\cos x$ and $e^{ix} = \cos x + i \sin x$ ([[Euler's Formula|Euler's formula]]).
3. **Geometric meaning of $f'$** (*geometrijski pomen $f'$*):
   - strictly increasing and decreasing at a point, local maximum and minimum;
   - the sign of $f'$ and [[Stationary Point|stationary points]] (*stacionarne točke*): minimum, maximum or saddle (*sedlo*);
   - where on $[a, b]$ the extrema can be;
   - [[Convex Function|convexity]] (*konveksnost*), concavity (*konkavnost*) and the sign of $f''$;
   - [[Inflection Point|inflection points]] (*prevoj*).

## Notes

### OMA 9 — Applications of the derivative (*uporaba odvoda*)

Topics: approximation of functions (*aproksimacija funkcij*), Taylor series (*Taylorjeva vrsta*).

#### Approximation of numbers and functions

Numbers (*števila*): $\mathbb{N}$, $\mathbb{Z}$, $\mathbb{Q}$, roots (*koreni*), $\mathbb{R}$.

- For $\mathbb{N}$: tally marks III, 卌 $\rightsquigarrow$ Roman numerals (*rimska št.*) VI, $\sqrt{\text{IX}} = \text{III}$.
- A real number is its integer part (*celo št.*) followed by decimal digits (*dec. števke*) $a_1 a_2 a_3 \dots$:
  $$\text{integer part} \,.\, a_1 a_2 a_3 \ldots = \text{integer part} + \sum_{i=1}^{\infty} a_i \left(\frac{1}{10}\right)^i$$

Functions (*funkcije*):

- linear, quadratic, polynomials (*linearna, kvadratna, polinomi*);
- $\ln$, $\sin$, $\cos$, $\tan$, $\arcsin$: the elementary functions (*elem. funkcije*);
- power series (*potenčne vrste*):
  $$\sum_{i=0}^{\infty} a_i \,(x - x_0)^i$$

Let $f: (a, b) \to \mathbb{R}$ be continuous and differentiable (*zvezna, odvedljiva*), $x_0 \in (a, b)$.

**Approximation with a constant** (*aproksimacija s konstanto*):

$$T_0(x) = f(x_0)$$

**Approximation with a polynomial of degree 1** (*s polinomom 1. st.*, linear). Example: $t$ = time in hours (*čas v urah*), $f(3) = 200$ km (the distance after 3 hours; the notebook writes $t(3)$, overwritten from $100$), and

$$f'(3) = 100 \quad (\approx 100\ \text{km/h})$$

$$f(5) \doteq f(3) + (5 - 3) \cdot f'(3) = 400$$

$$T_1(x) = \underbrace{f(x_0) + f'(x_0)(x - x_0)}_{\text{tangent to } f \text{ at } x_0 \ (\textit{tangenta na f v } x_0)}$$

$$T_1(x_0) = f(x_0), \qquad T_1'(x_0) = f'(x_0)$$

**Approximation with a polynomial of degree 2** (*s polinomom 2. stopnje*):

$$T_2(x) = a + b(x - x_0) + c(x - x_0)^2$$

![[Calculus 9 Taylor approximations.svg]]

We want $T_2$ to match $f$ at $x_0$ in the value and in the first two derivatives:

$$T_2(x_0) = f(x_0), \qquad T_2'(x_0) = f'(x_0), \qquad T_2''(x_0) = f''(x_0)$$

- $T_2(x_0) = a = f(x_0)$
- $T_2'(x) = b + 2c(x - x_0)$, so $T_2'(x_0) = b = f'(x_0)$
- $T_2'' = 2c$, so $T_2''(x_0) = 2c = f''(x_0)$, i.e. $c = \dfrac{f''(x_0)}{2}$

$$T_2(x) = f(x_0) + f'(x_0)(x - x_0) + \frac{f''(x_0)}{2}(x - x_0)^2$$

**Approximation with a polynomial of degree $n$** (*s polinomom st. n*): the **Taylor polynomial** (*Taylorjev polinom*)

$$T_n(x) = f(x_0) + f'(x_0)(x - x_0) + \frac{f''(x_0)}{2}(x - x_0)^2 + \dots + \frac{f^{(n)}(x_0)}{n!}(x - x_0)^n = \sum_{i=0}^{n} \frac{f^{(i)}(x_0)}{i!}(x - x_0)^i$$

It holds (*velja*): $T_n^{(i)}(x_0) = f^{(i)}(x_0)$ for $i = 0, \dots, n$.

**Remainder** (*ostanek*):

$$R_n(x) = f(x) - T_n(x)$$

> [!theorem] Theorem (*izrek*)
> $$R_n(x) = \frac{f^{(n+1)}(c)}{(n+1)!}(x - x_0)^{n+1}$$
> for some $c$ between $x_0$ and $x$ (*za nek c med $x_0$ in x*).

### Taylor series of $f$ around $x_0$ (*Taylorjeva vrsta f okoli $x_0$*)

$$T(x) = \sum_{i=0}^{\infty} \frac{f^{(i)}(x_0)}{i!}(x - x_0)^i$$

If (*če*) $R_n(x) \xrightarrow{\,n \to \infty\,} 0$, then $T(x) = f(x)$.

**Bonus:** in the interior of the region of convergence (*v notranjosti območja konvergence*) we may differentiate and integrate $T(x)$ term by term (*po členih odvajamo in integriramo*).

#### Example: $f(x) = e^x$, $x_0 = 0$ (*primer*)

$f^{(i)} = e^x$, so $f^{(i)}(0) = 1$ and

$$e^x = 1 + x + \frac{x^2}{2} + \frac{x^3}{3!} + \dots = \sum_{i=0}^{\infty} \frac{x^i}{i!}$$

This is the practical definition of the exponential function (*praktična def. eksp.*).

We justify (*utemeljimo*) that $T(x) = f(x)$:

$$R_n(x) = \frac{f^{(n+1)}(c)}{(n+1)!}(x - 0)^{n+1} = e^c \cdot \frac{x^{n+1}}{(n+1)!} \xrightarrow{\,n \to \infty\,} 0$$

The notebook continues this arrow on the next page: from the previous page (*prejšnja stran*), $\xrightarrow{n \to \infty} 0$ is what we are proving (*dokazujemo*) ✓.

#### $\sin x$ and $\cos x$

$g(x) = \sin x$, with the same argument (*z enakim argumentom*):

$$\sin x = 0 + 1x + \frac{0}{2}x^2 + \frac{-1}{3!}x^3 + \dots = \sum_{n=0}^{\infty} \frac{(-1)^n x^{2n+1}}{(2n+1)!}$$

$$\cos x = 1 + 0 \cdot x + \frac{-1}{2}x^2 + \frac{0}{3!}x^3 + \dots = \sum_{n=0}^{\infty} \frac{(-1)^n x^{2n}}{(2n)!}$$

#### $e^{ix}$

$$e^{ix} = \sum_{n=0}^{\infty} \frac{(ix)^n}{n!} = 1 + ix - \frac{x^2}{2} - i\frac{x^3}{3!} + \frac{x^4}{4!} + i\frac{x^5}{5!} + \dots = \cos x + i \sin x$$

The real terms give the series of $\cos x$. The terms with $i$ (underlined in the notebook) give $i$ times the series of $\sin x$.

**Homework** (*doma*): approximate $\sin 1$ ($\approx \sin 1$).

### 3. Geometric meaning of $f'$ (*geometrijski pomen $f'$*)

Let $f: D_f \to \mathbb{R}$, $x \in D_f$. If $\exists \varepsilon > 0$ such that $\forall a, b \in (x - \varepsilon, x + \varepsilon)$:

1. $a < b \Rightarrow f(a) < f(b)$: $f$ is **strictly increasing** at $x$ (*strogo naraščajoča*);
2. $a < b \Rightarrow f(a) > f(b)$: $f$ is **strictly decreasing** at $x$ (*strogo padajoča*);
3. $f(a) \leq f(x)$: $x$ is a **local maximum** (*lokalni maksimum*), not necessarily the global max (*ni nujno globalni max*);
4. $f(a) \geq f(x)$: $x$ is a **local minimum** (*lokalni minimum*).

(Points 2 and 4 are corrected after *Analiza I*, Def. 69–70. The notebook writes $a > b \Rightarrow f(a) > f(b)$, which describes increasing, and $f(a) \leq f(x)$ for the minimum.)

Points 3 and 4 are the two [[Local Extremum|local extrema]] (*lokalna ekstrema*).

Let $f$ be differentiable (*naj bo f odvedljiva*). Then (*tedaj*):

1. $f'(x) > 0 \Rightarrow f$ is strictly increasing at $x$;
2. $f'(x) < 0 \Rightarrow f$ is strictly decreasing at $x$;
3. if $f'(x) = 0$, we say that $x$ is a **stationary point** (*stacionarna točka*):
   - a) if the sign of $f'$ changes at $x$ from $-$ to $+$, $x$ is a local minimum;
   - b) if the sign of $f'$ changes at $x$ from $+$ to $-$, $x$ is a local maximum;
   - c) if the sign does not change, $x$ is a **saddle** (*sedlo*). The notebook first wrote *prevoj* (inflection) and crossed it out.

![[Calculus 9 monotonicity and stationary points.svg]]

A saddle is an inflection point, but not every inflection point is a saddle (*sedlo je prevoj, ni pa vsak prevoj sedlo*).

> [!theorem] Theorem (*izrek*)
> Let $f: [a, b] \to \mathbb{R}$ be continuous and differentiable. Local extrema can only occur at the stationary points and at $a$ and $b$, the ends of the interval (*na robu intervala*).

![[Calculus 9 extrema on an interval.svg]]

#### Convexity and concavity

5. In a neighbourhood of $x$ (*v okolici x*), the tangent to the graph at $x$ lies below / above the graph of the function (*tangenta na graf v x leži pod/nad grafom funkcije*).

   Equivalently (*ekvivalentno*): for $a < b$, the segment between $(a, f(a))$ and $(b, f(b))$ lies above / below the graph (*daljica … leži nad/pod grafom funkcije*).

   Then $f$ is **convex** / **concave** at $x$ (*f je v x konveksna/konkavna*).

![[Calculus 9 convex and concave.svg]]

Side note: convex optimization (*konveksna optimizacija*).

Additionally (*dodatno*), let $f$ be twice differentiable (*dvakrat odvedljiva*):

4. $f''(x) > 0 \Rightarrow f$ is convex at $x$ (*konveksna*);
5. $f''(x) < 0 \Rightarrow f$ is concave at $x$ (*konkavna*).

**Definition** (*def*): if $f''(x) = 0$ and the sign of $f''$ changes at $x$, then $x$ is an **inflection point** (*prevoj*).

![[Calculus 9 second derivative and inflection.svg]]

$f''(x) = 0$ alone is not enough. For $x^4$ and $-x^{12}$ the second derivative is $0$ at $0$, but its sign does not change there, so $0$ is not an inflection point. $x^4$ stays convex and $-x^{12}$ stays concave.

## Questions

- [ ] Approximate $\sin 1$ with a Taylor polynomial (homework, *doma*): how many terms are needed for a given accuracy?

## Connections

- Course: [[Calculus]]
- Previous lecture: [[2026-11-25 - Partial Derivatives, Directional Derivative, Gradient and Gradient Descent - 8]]: best linear approximation $f(a + t, b) \doteq f(a, b) + t f_x(a, b)$, the tangent plane
- [[2026-11-18 - Functions of Several Variables, Derivatives and L'Hôpital's Rule - 7]]: the derivative and the tangent
- [[2026-11-04 - Series and Convergence Tests - 5]]: [[Power Series|power series]], term-by-term differentiation and integration, $e^x = \sum \frac{x^n}{n!}$
- [[2026-11-11 - Limits of Functions, Continuity and Zeros of Continuous Functions - 6]]: a continuous function on $[a, b]$ attains its minimum and maximum
- [[2026-10-14 - Polar Form of Complex Numbers - 2]]: [[Euler's Formula|Euler's formula]] $e^{i\varphi} = \cos\varphi + i \sin\varphi$, here derived from the series
- [[Derivative]], [[Taylor Series]], [[Power Series]], [[Euler's Formula]], [[Local Extremum]], [[Stationary Point]], [[Convex Function]], [[Inflection Point]]
- Exercises: [[Sources/calculus/photoNotes/vaje/vaje 9.pdf|vaje 9]]

## Sources

- Handwritten notes: [[Sources/calculus/photoNotes/lectures/lecture 9.pdf|lecture 9]]
- J. Globevnik, M. Brojan, *Analiza I* (skripta):
  - monotonicity from the sign of $f'$ (Posledica 20) [[Sources/calculus/skripta.pdf#page=127|p. 117]];
  - extrema and stationary points (Def. 69–71, Trditev 25), finding extrema on $[a, b]$ [[Sources/calculus/skripta.pdf#page=128|pp. 118–119]];
  - minimum, maximum and saddle from the sign of $f'$ (Trditev 26) [[Sources/calculus/skripta.pdf#page=130|p. 120]];
  - convexity with the chord and the tangent (Def. 72–73, Trditev 29) [[Sources/calculus/skripta.pdf#page=133|pp. 123–124]];
  - $f''$ and convexity (Posledica 23), inflection point (Def. 74, Posledica 24) [[Sources/calculus/skripta.pdf#page=136|p. 126]];
  - Taylor polynomial (Def. 101) [[Sources/calculus/skripta.pdf#page=262|p. 252]];
  - Taylor's formula with the remainder (Posledica 37) [[Sources/calculus/skripta.pdf#page=264|p. 254]];
  - series of $\sin$ and $\cos$ [[Sources/calculus/skripta.pdf#page=269|p. 259]].
