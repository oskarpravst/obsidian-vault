---
type: "[[Lectures]]"
course: "[[Calculus]]"
date: 2026-12-09
week: "10"
---

# 2026-12-09 - Stationary Points, Hessian Matrix and Constrained Extrema

## Main Idea

The lecture covers **applications of derivatives of functions of several variables** (*uporaba odvodov funkcij več spremenljivk*).

1. **[[Stationary Point|Stationary points]] and [[Local Extremum|local extrema]]** (*stacionarne točke in lokalni ekstremi*). As for $f: \mathbb{R} \to \mathbb{R}$, we look for points where the derivative is zero: here the [[Gradient|gradient]] $\nabla f(a) = \vec{0}$, so the tangent plane is horizontal. Types: minimum, maximum, saddle (*sedlo*).
2. **Second derivatives and the [[Hessian Matrix|Hessian matrix]]** (*Hessejeva matrika*). Mixed derivatives are equal ($f_{xy} = f_{yx}$), so for $n = 2$ there are only 3 second derivatives. The sign of the determinant $D = f_{xx} f_{yy} - f_{xy}^2$ and of $f_{xx}$ decides between minimum, maximum and saddle.
3. **[[Constrained Extremum|Constrained extrema]]** (*vezani ekstremi*): extrema of $f$ restricted to $\{g = 0\}$. Necessary condition: $\nabla f \parallel \nabla g$. The official formulation uses the [[Lagrange Multipliers|Lagrange function]] $L = f - \lambda g$. Example: the highest and lowest point of the intersection of a plane and a paraboloid.

## Notes

### OMA 10 — Applications of derivatives of functions of several variables (*uporaba odvodov funkcij več spremenljivk*)

### 1. Stationary points and local extrema (*stacionarne točke & lokalni ekstremi*)

Recall $f: \mathbb{R} \to \mathbb{R}$: we look for the minimum (*iščemo min*) at the stationary points, $f' = 0$. Analysis at a stationary point (*analiza na stac. tč.*): the sign of $f''$ (*predznak $f''$*).

Now let $f = f(x_1, \dots, x_n)$ be differentiable (*diferenciabilna*).

**Definition** (*def*): $a \in D_f$ is a **stationary point** (*stacionarna točka*) if

$$\nabla f(a) = \vec{0}$$

or, equivalently (*ekvivalentno*),

$$f_{x_i}(a) = 0 \quad \forall i$$

or

$$f_{\vec{v}}(a) = \nabla f \cdot \vec{v} = 0 \quad \forall \vec{v} \in \mathbb{R}^n.$$

For $n = 2$ (*za $n = 2$*): the tangent plane (*tangentna ravnina*) to the graph of $f$ at $a$ is horizontal (*je vodoravna*): $z = f(a)$.

#### Example: $f(x, y) = x^2 + y^2 - 2x - 6y + 14$ (*primer*)

Find the stationary points (*poišči stac. tč.*):

$$f_x = 2x - 2, \qquad f_y = 2y - 6$$

$$f_x = 0 \Rightarrow x = 1, \qquad f_y = 0 \Rightarrow y = 3$$

$$T(1, 3)$$

#### Example: $g(x, y) = x^2 - y^2$

Find the stationary points:

$$g_x = 2x, \quad g_y = -2y; \qquad g_x = 0,\ g_y = 0 \Rightarrow x = 0,\ y = 0$$

$$T(0, 0)$$

#### Types of stationary points (*tipi stacionarnih točk*)

One variable (*1. spr.*): minimum, maximum, or neither (the graph flattens and keeps going). Two variables (*2. spr.*): a bowl (minimum), a dome (maximum), a wavy surface, and a saddle (*sedlo*).

![[Calculus 10 types of stationary points.svg]]

**Definition** (*def*): $a \in D_f$ is a **local minimum** (*lokalni minimum*) of $f$ if $\exists \varepsilon > 0$:

$$\|x - a\| < \varepsilon \Rightarrow f(x) \geq f(a)$$

i.e. on some neighbourhood of $a$ (*na neki okolici a*).

$a \in D_f$ is a **local maximum** (*lokalni maksimum*) of $f$ if $\exists \varepsilon > 0$:

$$\|x - a\| < \varepsilon \Rightarrow f(x) \leq f(a)$$

(Corrected after *Analiza II*, Def. 18: the notebook writes $\forall \varepsilon > 0$.)

> [!theorem] Claim (*trditev*)
> Every local extremum in the interior of $D_f$ (*v notranjosti $D_f$*) is a stationary point.

> [!theorem] Claim (*trditev*)
> If $f_{xy}$ and $f_{yx}$ are continuous and defined (*zvezni in definirani*), then
> $$f_{xy} = f_{yx}$$
> So (for $n = 2$) $f$ has only 3 second derivatives (*sepravi ima samo 3 druge odvode*).

### 2. The Hessian matrix (*Hessejeva matrika*)

(Side remark in the notebook: *time capsules*.)

We arrange the second derivatives in the **Hessian matrix** (*druge odvode sestavimo v Hessejevo matriko*):

$$H_f = \begin{bmatrix} f_{xx} & f_{xy} \\ f_{yx} & f_{yy} \end{bmatrix}$$

- a $2 \times 2$ matrix that depends on the point $a$ (*odvisna od tč. a*);
- with $n$ variables (*pri n spremenljivkah*): an $n \times n$ matrix.

Aside: matrices are tables (*tabele*) with $+, -, \cdot, :$; higher-dimensional (*višjedimenzionalno*): a **tensor** (*tenzor*, multidimensional, *večdimenzionalen*).

- If $H_f(a)$ is **positive definite** (*pozitivno definitna*): the second derivatives in every direction are positive (*drugi odvodi v vsako smer pozitivni*), then the stationary point $a$ is a local minimum.
- If $H_f(a)$ is **negative definite** (*negativno definitna*), then the stationary point $a$ is a local maximum.

(Corrected after *Analiza II*, Izrek 18: the notebook writes $\Leftrightarrow$, but only this direction holds. $x^4 + y^4$ has a minimum at $(0, 0)$, although $H_f(0, 0) = 0$.)

> [!theorem] Claim (*trditev*)
> Let $(x_0, y_0)$ be a stationary point of $f: \mathbb{R}^2 \to \mathbb{R}$. The determinant of $H_f$ (*determinanta $H_f$*):
> $$D = f_{xx} f_{yy} - f_{xy}^2$$
> depends on the point (*odvisna od točke*).
>
> - a) If $D(x_0, y_0) > 0$, $(x_0, y_0)$ is a local extremum (*lokalni ekstrem*):
>   - i) $f_{xx}(x_0, y_0) > 0 \Rightarrow$ local minimum;
>   - ii) $f_{xx}(x_0, y_0) < 0 \Rightarrow$ local maximum.
> - b) If $D(x_0, y_0) < 0$, $(x_0, y_0)$ is a saddle (*sedlo*).
> - c) If $D(x_0, y_0) = 0$ $\Rightarrow$ ?

#### Examples

From before (*od prej*), $g(x, y) = x^2 - y^2$:

$$g_{xx} = 2, \quad g_{yy} = -2, \quad g_{xy} = 0, \qquad H_f = \begin{bmatrix} 2 & 0 \\ 0 & -2 \end{bmatrix}$$

$$D = 2 \cdot (-2) - 0^2 = -4 \Rightarrow \text{saddle } (0, 0)$$

Mixed derivatives in both orders, $h(x, y) = x^3 y + y e^x$:

$$h_x = 3x^2 y + y e^x, \qquad h_{xx} = 6xy + y e^x$$

$$h_{yx} = h_{xy} = 3x^2 + e^x$$

Back to $f(x, y) = x^2 + y^2 - 2x - 6y + 14$:

$$f_{xx} = 2, \quad f_{yy} = 2, \quad f_{xy} = 0, \qquad H_f = \begin{bmatrix} 2 & 0 \\ 0 & 2 \end{bmatrix}$$

$$D = 2 \cdot 2 - 0^2 = 4 > 0, \qquad f_{xx} > 0$$

so $(1, 3)$ is a local minimum (*je lok min*).

### 3. Constrained extrema (*vezani ekstremi*)

**Definition** (*def*): let $f, g: D \to \mathbb{R}$, $D \subseteq \mathbb{R}^n$. A **constrained extremum** of $f$ at $g = 0$ (*vezani ekstrem f pri g = 0*) is an extremum of the function $f$ restricted to $\{g = 0\}$ (*ekstrem funkcije f zožene na $\{g = 0\}$*).

![[Calculus 10 constrained extremum.svg]]

#### Necessary condition for a local extremum of $f$ at $\{g = 0\}$ (*potreben pogoj*)

Walk along the curve $\{g = 0\}$ and watch the height (*višina*) of $f$. At a hilltop (*vrh hriba*), the directional derivative along the tangent $\vec{v}$ (*smerni odvod vzdolž tangente*) must be $0$:

$$f_{\vec{v}} = \nabla f \cdot \vec{v} = 0$$

![[Calculus 10 height along the path.svg]]

- $\nabla f \perp$ level curve (*nivojnica*);
- $\nabla g \perp \{g = 0\}$;
- so at a constrained extremum $\nabla f \parallel \nabla g$.

![[Calculus 10 level curves and constraint.svg]]

#### Official formulation (*uradna formulacija*, for finding a constrained extremum)

**Lagrange function** (*Lagrange-va funkcija*):

$$L(x_1, \dots, x_n, \lambda) = f(x_1, \dots, x_n) - \lambda\, g(x_1, \dots, x_n)$$

> [!theorem] Claim (*trditev*)
> The constrained extrema of $f$ at $\{g = 0\}$ are stationary points of $L$.

(The sign in front of $\lambda$ can also be $+$, *lahko tudi +*.)

If $f, g: \mathbb{R}^2 \to \mathbb{R}$, then $L(x, y, \lambda) = f(x, y) - \lambda g(x, y)$ and

$$\left.\begin{aligned} L_x &= f_x - \lambda g_x = 0 \\ L_y &= f_y - \lambda g_y = 0 \end{aligned}\right\} \quad \underbrace{(f_x, f_y)}_{\nabla f} = \lambda \cdot \underbrace{(g_x, g_y)}_{\nabla g}$$

$$L_\lambda = -g = 0 \quad \} \ \{g = 0\}$$

#### Example: highest and lowest point of a plane–paraboloid intersection (*primer*)

Find the highest and lowest point of the intersection (*najvišjo in najnižjo točko preseka*) of the plane $\pi: x + y + z = 12$ and the paraboloid $P: z = x^2 + y^2$.

![[Calculus 10 plane and paraboloid.svg]]

$P \cap \pi$:

$$z = 12 - x - y, \qquad z = x^2 + y^2 \quad\Rightarrow\quad 0 = \underbrace{x^2 + y^2 + x + y - 12}_{g(x, y)}$$

We look for the extrema of $f(x, y) = 12 - x - y$ along $g = 0$ (*iščemo ekstreme vzdolž g = 0*):

$$L = f - \lambda g = 12 - x - y - \lambda (x^2 + y^2 + x + y - 12)$$

$$L_x = -1 - \lambda (2x + 1) = 0$$
$$L_y = -1 - \lambda (2y + 1) = 0$$
$$L_\lambda = -(x^2 + y^2 + x + y - 12) = 0$$

If $\lambda = 0$, then $L_x = -1 \neq 0$ (not ok, *ni ok*), so $\lambda \neq 0$. From the first two equations:

$$-1 = \lambda (2x + 1) = \lambda (2y + 1) \quad /: \lambda$$

$$2x + 1 = 2y + 1 \Rightarrow x = y$$

Into $L_\lambda = 0$:

$$x^2 + x^2 + x + x = 12 \Rightarrow 2x^2 + 2x = 12 \Rightarrow x^2 + x - 6 = 0 \Rightarrow (x + 3)(x - 2) = 0$$

Candidates (*kandidata*): $A(-3, -3)$ and $B(2, 2)$; these are the max and the min (*to sta max in min*).

$$f(-3, -3) = 18 \ (\max), \qquad f(2, 2) = 8 \ (\min)$$

- $(2, 2, 8)$ is the lowest point (*najnižja točka*), at height 8.
- $(-3, -3, 18)$ is the highest point (*najvišja točka*), at height 18.

## Questions

- [ ] What can we say about a stationary point when $D(x_0, y_0) = 0$? (The notebook only has "?".)
- [ ] What did *time capsules* refer to at the start of the Hessian part?

## Connections

- Course: [[Calculus]]
- Previous lecture: [[2026-12-02 - Taylor Series, Extrema and Convexity - 9]]: stationary points, extrema and saddles in one variable, the sign of $f''$
- [[2026-11-25 - Partial Derivatives, Directional Derivative, Gradient and Gradient Descent - 8]]: partial and directional derivatives, the gradient, $\nabla f \perp$ level curves
- [[2026-11-18 - Functions of Several Variables, Derivatives and L'Hôpital's Rule - 7]]: functions of several variables, level curves, the paraboloid
- [[Gradient]], [[Partial Derivative]], [[Directional Derivative]], [[Level Set]], [[Stationary Point]], [[Local Extremum]], [[Hessian Matrix]], [[Constrained Extremum]], [[Lagrange Multipliers]], [[Function of Several Variables]]

## Sources

- Handwritten notes: [[Sources/calculus/photoNotes/lectures/lecture 10.pdf|lecture 10]]
- *Analiza II* (skriptaII):
  - equality of mixed derivatives (Izrek 10) [[Sources/calculus/skriptaII.pdf#page=33|p. 27]];
  - 1.11 local extrema (Definicija 18), extremum in an interior point ⇒ all partial derivatives are 0 (Izrek 17) [[Sources/calculus/skriptaII.pdf#page=71|p. 65]]; stationary points (Definicija 19) [[Sources/calculus/skriptaII.pdf#page=72|p. 66]];
  - positive/negative definite form ⇒ local min/max (Izrek 18) [[Sources/calculus/skriptaII.pdf#page=73|p. 67]]; Hessian matrix (Definicija 20) and the example $x^4 + y^4$ [[Sources/calculus/skriptaII.pdf#page=74|p. 68]]; the test with $f_{xx} f_{yy} - f_{xy}^2$ (Posledica 4) [[Sources/calculus/skriptaII.pdf#page=75|p. 69]];
  - 1.12 constrained extrema [[Sources/calculus/skriptaII.pdf#page=76|pp. 70–72]], Lagrange's theorem (Izrek 19) [[Sources/calculus/skriptaII.pdf#page=78|p. 72]].
- *OMA gradiva*, C.4.3 stationary points of functions of several variables [[Sources/calculus/oma-gradiva.pdf#page=3|pp. 3–4]]
