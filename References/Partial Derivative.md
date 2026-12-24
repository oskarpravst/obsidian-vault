---
type: "[[Concepts]]"
status: developed
aliases:
  - Parcialni odvod
  - Parcialni odvodi
  - Mixed derivative
---

# Partial Derivative

## Definition

The **partial derivative** (*parcialni odvod*) of $f(x, y)$ with respect to $x$ at $(a, b)$:

$$\frac{\partial f}{\partial x}(a, b) = f_x(a, b) = \lim_{h \to 0} \frac{f(a + h, b) - f(a, b)}{h}$$

and with respect to $y$: $f_y(a, b) = \lim_{h \to 0} \frac{f(a, b + h) - f(a, b)}{h}$. For $n$ variables only the $i$-th variable moves.

## Explanation

- **How to compute:** differentiate with respect to one variable and treat the others as constants: $x^2y^3 \to 2xy^3$ (by $x$), $x^2 \cdot 3y^2$ (by $y$).
- $\partial$ is not a delta ($\delta$); it is its own sign, "partial".
- **Meaning of $f_x(a, b)$:**
  1. the [[Derivative|derivative]] of $t \mapsto f(a + t, b)$ at $t = 0$,
  2. the slope of the section of the graph with the plane $\{y = b\}$,
  3. the slope of the graph in the $x$ direction,
  4. the slope of the best linear approximation: $f(a + t, b) \doteq f(a, b) + t\,f_x(a, b)$.
- Together they form the [[Gradient|gradient]] $\nabla f = (f_x, f_y)$, and the [[Directional Derivative|directional derivative]] is $f_v = \nabla f \cdot v$.
- Continuous partial derivatives are enough for differentiability.
- **Second derivatives:** $f_{xx}$, $f_{xy}$, $f_{yx}$, $f_{yy}$. If the mixed ones are continuous, $f_{xy} = f_{yx}$, so for $n = 2$ there are only 3 different second derivatives. They form the [[Hessian Matrix|Hessian matrix]].

## Examples

**First derivatives** (Calculus, lecture 8): $f(x, y) = xy^2 + xe^y$:

$$f_x = y^2 + e^y, \qquad f_y = 2xy + xe^y, \qquad f_x(1, 0) = 1, \quad f_y(1, 0) = 1$$

**Mixed derivatives** (lecture 10): $h(x, y) = x^3y + ye^x$:

$$h_x = 3x^2y + ye^x, \qquad h_{xx} = 6xy + ye^x, \qquad h_{xy} = h_{yx} = 3x^2 + e^x$$

**Stationary point** (lecture 10): $\nabla f(a) = \vec{0}$, i.e. all partial derivatives are $0$; then $D = f_{xx}f_{yy} - f_{xy}^2$ decides the type.

**Taylor polynomial** (lecture 11): $T_2$ has the coefficients $\frac{1}{2}f_{xx}$, $f_{xy}$ and $\frac{1}{2}f_{yy}$ at $(x_0, y_0)$.

## Connections

- [[2026-11-25 - Partial Derivatives, Directional Derivative, Gradient and Gradient Descent - 8]] — definition, four meanings, gradient (Calculus)
- [[2026-12-09 - Stationary Points, Hessian Matrix and Constrained Extrema - 10]] — second and mixed derivatives, Hessian matrix (Calculus)
- [[2026-12-16 - Taylor Polynomial in Two Variables and Indefinite Integral - 11]] — coefficients of the Taylor polynomial (Calculus)
- [[Function of Several Variables]], [[Derivative]], [[Gradient]], [[Directional Derivative]], [[Hessian Matrix]], [[Stationary Point]], [[Taylor Polynomial]]

## Sources

- *Analiza II* (skriptaII): 1.5 partial derivatives [[Sources/calculus/skriptaII.pdf#page=20|pp. 14–16]], slope in the $x$ and $y$ directions [[Sources/calculus/skriptaII.pdf#page=27|p. 21]], continuous partial derivatives ⇒ differentiable (Izrek 9) [[Sources/calculus/skriptaII.pdf#page=29|p. 23]], equality of mixed derivatives (Izrek 10) [[Sources/calculus/skriptaII.pdf#page=33|p. 27]]
