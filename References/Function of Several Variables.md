---
type: "[[Concepts]]"
status: developed
aliases:
  - Funkcija več spremenljivk
  - Funkcije več spremenljivk
  - Multivariable function
---

# Function of Several Variables

## Definition

Let $n \in \{1, 2, \dots\}$. A **function of $n$ variables** (*funkcija $n$ spremenljivk*) is a rule

$$f: D_f \to \mathbb{R}, \qquad (x_1, x_2, \dots, x_n) \longmapsto f(x_1, x_2, \dots, x_n)$$

where $D_f \subseteq \mathbb{R}^n$ is the domain (*definicijsko območje*).

## Explanation

- **Graph:** $\Gamma_f = \{(x_1, \dots, x_n, f(x_1, \dots, x_n));\ (x_1, \dots, x_n) \in D_f\} \subseteq \mathbb{R}^{n+1}$. For $n = 2$ it is a surface over the plane; for more variables it is very hard to visualise, so we use [[Level Set|level curves]].
- **Domain:** read from the formula (roots, logarithms, fractions). Careful with rewriting: $\ln(xy)$ is defined in the I and III quadrant, but $\ln x + \ln y$ only in the I.
- **[[Limit of a Function|Limit]]:** the same $\varepsilon$–$\delta$ definition as for one variable, with the distance (norm) in $\mathbb{R}^n$. At $(0, 0)$ we use polar coordinates; the result must not depend on $\varphi$.
- **Derivatives:** [[Partial Derivative|partial derivatives]], the [[Directional Derivative|directional derivative]] and the [[Gradient|gradient]] $\nabla f$; differentiability means a good approximation by the tangent plane.
- **Applications:** [[Stationary Point|stationary points]] and extrema with the [[Hessian Matrix|Hessian matrix]], constrained extrema, the Taylor polynomial in two variables, and [[Gradient Descent|gradient descent]] (how [[Neural Network|neural networks]] learn).

## Examples

**Domains** (Calculus, lecture 7):

- $f_1(x, y) = \sin x + y\cos y$: $D = \mathbb{R}^2$.
- $f_3(x, y) = \sqrt{1 - x^2 - y^2}$: $D = \{x^2 + y^2 \le 1\}$, the unit disk.
- $f_4(x, y) = \ln(xy)$: the open I and III quadrant.

**Limits at $(0, 0)$** (lecture 7): $\frac{x}{y}$ gives $\cot\varphi$, so no limit; $\frac{2x^2y}{x^2 + y^2} = 2r\cos^2\varphi\sin\varphi \to 0$.

**Paraboloid** (lectures 7, 10): $f(x, y) = x^2 + y^2$; its level curves are circles around the origin.

## Connections

- [[2026-11-18 - Functions of Several Variables, Derivatives and L'Hôpital's Rule - 7]] — definition, domains, graph, level curves, limits (Calculus)
- [[2026-11-25 - Partial Derivatives, Directional Derivative, Gradient and Gradient Descent - 8]] — derivatives of functions of several variables (Calculus)
- [[2026-12-09 - Stationary Points, Hessian Matrix and Constrained Extrema - 10]] — extrema and constrained extrema (Calculus)
- [[2026-12-16 - Taylor Polynomial in Two Variables and Indefinite Integral - 11]] — Taylor polynomial of $f(x, y)$ (Calculus)
- [[Level Set]], [[Partial Derivative]], [[Gradient]], [[Limit of a Function]], [[Polar Coordinates]], [[Hessian Matrix]], [[Gradient Descent]]

## Sources

- *Analiza II* (skriptaII): ch. 1, $f: D \subset \mathbb{R}^n \to \mathbb{R}$ and continuity [[Sources/calculus/skriptaII.pdf#page=11|p. 5]]; graph of a function [[Sources/calculus/skriptaII.pdf#page=27|p. 21]]
