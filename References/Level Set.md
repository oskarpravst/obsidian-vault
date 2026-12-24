---
type: "[[Concepts]]"
status: developed
aliases:
  - Nivojnica
  - Nivojnice
  - Level curve
  - Nivojska ploskev
  - Contour line
---

# Level Set

## Definition

The **level curve** (*nivojnica*) of a [[Function of Several Variables|function]] $f$ at the value $c \in \mathbb{R}$ is the set of points where $f$ has the value $c$:

$$\{(x_1, \dots, x_n) \in D_f:\ f(x_1, \dots, x_n) = c\} = \{f = c\}$$

For $n = 2$ it is usually a curve, for $n = 3$ a surface (*nivojska ploskev*).

## Explanation

- Level curves show a function of two variables in the plane, like **contour lines on a hiking map** (*izohipse*). They are useful because graphs of functions of several variables are hard to draw.
- **The [[Gradient|gradient]] is perpendicular to the level curves.** Parametrise a level curve as $(x(t), y(t))$; then $f(x(t), y(t)) = c$, and the chain rule gives $\nabla f \cdot (x', y') = 0$, where $(x', y')$ is the tangent to the curve.
- So moving along a level curve does not change $f$; the steepest increase is perpendicular to it, in the direction of $\nabla f$.
- **Constrained extrema:** at an extremum of $f$ on the curve $\{g = 0\}$, the level curve of $f$ touches $\{g = 0\}$, so $\nabla f \parallel \nabla g$ (Lagrange).
- The same idea in physics: equipotential surfaces are level sets of the potential, and the field $\vec{E} = -\nabla V$ is perpendicular to them ([[Voltage]]).

## Examples

**Paraboloid** (Calculus, lecture 7): $f(x, y) = x^2 + y^2$; $\{f = 1\}$, $\{f = 2\}$, $\{f = 3\}$ are circles around the origin.

**Triglav** (lecture 7): around each of the three peaks there are closed level curves, which merge further down the mountain.

**Plane and paraboloid** (lecture 10): the highest and lowest point of their intersection are where a level curve of $f$ touches the constraint, $\nabla f \parallel \nabla g$.

## Connections

- [[2026-11-18 - Functions of Several Variables, Derivatives and L'Hôpital's Rule - 7]] — definition, paraboloid, Triglav (Calculus)
- [[2026-11-25 - Partial Derivatives, Directional Derivative, Gradient and Gradient Descent - 8]] — $\nabla f$ is perpendicular to level curves (Calculus)
- [[2026-12-09 - Stationary Points, Hessian Matrix and Constrained Extrema - 10]] — level curves and constrained extrema (Calculus)
- [[2026-11-17 - Electric Field, Gauss's Law and Capacitors - 7]] — equipotential surfaces as level sets of the potential (Physics)
- [[Function of Several Variables]], [[Gradient]], [[Directional Derivative]], [[Constrained Extremum]], [[Voltage]]

## Sources

- *Analiza II* (skriptaII): 5.1.2 *Nivojske ploskve skalarnega polja* [[Sources/calculus/skriptaII.pdf#page=178|p. 172]], gradient perpendicular to the level surface [[Sources/calculus/skriptaII.pdf#page=180|p. 174]]
