---
type: "[[Lectures]]"
course: "[[Calculus]]"
date: 2026-12-16
week: "11"
---

# 2026-12-16 - Taylor Polynomial in Two Variables and Indefinite Integral

## Main Idea

The lecture finishes functions of several variables and starts integration.

1. **[[Taylor Polynomial|Taylor polynomial]] of $f(x, y)$** (*Taylorjev polinom*). $T_1$ is the parametrisation of the tangent plane, $T_2$ adds the quadratic terms, with coefficients $\frac{1}{2}f_{xx}$, $f_{xy}$ and $\frac{1}{2}f_{yy}$ at $(x_0, y_0)$.
2. **[[Indefinite Integral|Indefinite integral]]** (*nedoločeni integral*). $F$ is an antiderivative (*primitivna funkcija*) of $f$ if $F' = f$. On an interval it is unique only up to a constant. The lecture gives a table of basic integrals, including $\int\frac{dx}{x} = \ln|x| + C$ and why a separate constant on each side of $0$ is more correct.
3. **Rules and methods** (*pravila za računanje*):
   - linearity;
   - [[Integration by Substitution|substitution]] (*uvedba nove spremenljivke*), the "method of the sharp eye" (*metoda ostrega očesa*);
   - [[Integration by Parts|integration by parts]] (*per partes*), $\int u\,dv = uv - \int v\,du$;
   - [[Partial Fraction Decomposition|partial fractions]] (*parcialni ulomki*).
4. **Integrating [[Taylor Series|Taylor series]] term by term** (*členoma*) inside the region of convergence. For $\int e^{-x^2}dx$ this is the only way to write the result, because it is not an elementary function. This is the density of the [[Normal Distribution|normal distribution]] (*normalna porazdelitev*) and the [[Central Limit Theorem|central limit theorem]].

## Notes

### OMA 11

Desmos: *Gradient Vector Field* / *Contour Map* (for visualising the gradient and the level curves).

### Taylor polynomial of $f(x, y)$ (*Taylorjev polinom*)

$f$ is twice continuously differentiable (*2× odvedljiva zvezno*), so $f_{xy} = f_{yx}$.

$T_1(x, y)$ around (*okoli*) $(x_0, y_0)$:

$$T_1(x, y) = f(x_0, y_0) + (x - x_0)\,f_x(x_0, y_0) + (y - y_0)\,f_y(x_0, y_0)$$

This is the parametrisation of the tangent plane (*parametrizacija tangentne ravnine*). Compare with the differential:

$$df = f_x\,dx + f_y\,dy$$

$T_1$ has the same first partial derivatives as $f$ at the point:

$$\frac{\partial T_1}{\partial x}(x_0, y_0) = \frac{\partial f}{\partial x}(x_0, y_0) \quad\text{and}\quad \frac{\partial T_1}{\partial y}(x_0, y_0) = \frac{\partial f}{\partial y}(x_0, y_0)$$

$T_2(x, y)$:

$$T_2(x, y) = T_1(x, y) + A(x - x_0)^2 + B(x - x_0)(y - y_0) + C(y - y_0)^2$$

We require the second derivatives at $(x_0, y_0)$ to agree (*v $(x_0, y_0)$*):

$$(T_2)_{xx} = f_{xx}, \qquad (T_2)_{yy} = f_{yy}, \qquad (T_2)_{xy} = f_{xy}$$

$$\Rightarrow\quad A = \frac{1}{2}f_{xx}(x_0, y_0), \qquad C = \frac{1}{2}f_{yy}(x_0, y_0), \qquad B = f_{xy}(x_0, y_0)$$

### Indefinite integral (*nedoločeni integral*)

**Definition** (*def*): a function $F: D \to \mathbb{R}$ is an **indefinite integral** of the function $f: D \to \mathbb{R}$ if

$$F'(x) = f(x) \quad \forall x \in D.$$

Notation (*oznaka*):

$$F(x) = \int f(x)\,dx$$

$F$ is also called a **primitive function** (*primitivna funkcija*), i.e. an antiderivative.

Example (*zgled*):

$$\int x\,dx \in \left\{\frac{1}{2}x^2,\ \frac{1}{2}x^2 + 5,\ \frac{1}{2}x^2 + \pi^{e^{16}} + \sqrt{2},\ \dots\right\}$$

They differ only by a constant (*razlikujejo se samo za konstanto*): $\frac{1}{2}x^2 + C$, $C \in \mathbb{R}$.

**Uniqueness** (*enoličnost*): on every interval the indefinite integral is determined only up to a constant (*nedoločeni integral je na vsakem intervalu določen le do konstante natančno*).

Reason (*razlog*):

$$F'(x) = f(x) \;\Rightarrow\; (F(x) + C)' = f(x)$$

#### Basic integrals

$$\int x^\alpha\,dx = \begin{cases}\dfrac{1}{\alpha + 1}x^{\alpha + 1} + C, & \alpha \neq -1\\[2mm] \ln|x| + C, & \alpha = -1\end{cases}$$

$$\int a^x\,dx = \frac{a^x}{\ln a} + C$$

$$\int\cos x\,dx = \sin x + C \qquad\qquad \int\sin x\,dx = -\cos x + C$$

$$\int\frac{dx}{\cos^2 x} = \tan x + C$$

$$\int\frac{dx}{\sqrt{1 - x^2}} = \arcsin x + C \qquad\qquad \int\frac{dx}{1 + x^2} = \arctan x + C$$

In every row $C \in \mathbb{R}$. The notebook notes that writing $2C$ instead of $C$ gives the same condition (*pogoj isti*: $C \in \mathbb{R} \Leftrightarrow 2C \in \mathbb{R}$).

$\int\frac{dx}{x}$ more precisely (*to je bolj pravilno*):

$$\int\frac{dx}{x} = \begin{cases}\ln x + C, & x > 0\\ \ln(-x) + D, & x < 0\end{cases} \qquad C, D \in \mathbb{R}$$

The derivative will still be the same (*odvod bo še vedno isti*), because $\frac{1}{x}$ is not defined at $0$. So the two branches can be moved up and down independently.

![[Calculus 11 ln abs x.svg]]

### Rules for computing (*pravila za računanje*)

#### 1. Linearity (*linearnost*)

$$\int\big(\alpha f(x) + \beta g(x)\big)\,dx = \alpha\int f(x)\,dx + \beta\int g(x)\,dx, \qquad \alpha, \beta \in \mathbb{R}$$

Example (*primer*):

$$\int(3x + 2)\,dx = 3\int x\,dx + 2\int 1\,dx = 3\frac{x^2}{2} + 2x + C, \qquad C \in \mathbb{R}$$

#### 2. Substitution (*uvedba nove spremenljivke*)

$$\int\frac{x}{x^2 + 1}\,dx$$

Replace every $x$ with $t$ (*zamenjaj vse $x$ z $t$*, $x \rightsquigarrow t$). The "method of the sharp eye" (*metoda ostrega očesa*): spot that the numerator is (almost) the derivative of the denominator.

$$t = x^2 + 1$$

Derivative with respect to $x$ (*odvod po $x$*):

$$dt = 2x\,dx \quad\Rightarrow\quad dx = \frac{dt}{2x}$$

Here we treat the derivative as a fraction (*kot ulomek*): $f' = \frac{df}{dx}$, so $f'\,dx = df$.

$$\int\frac{x}{t}\,\frac{dt}{2x} = \frac{1}{2}\int\frac{1}{t}\,dt = \frac{1}{2}\ln|t| + C \;\overset{t \rightsquigarrow x}{=}\; \frac{1}{2}\ln|x^2 + 1| + C, \qquad C \in \mathbb{R}$$

**Example:** $\int\frac{1}{2x}\,dx$ in two ways.

Directly, by linearity:

$$\int\frac{1}{2x}\,dx = \frac{1}{2}\int\frac{1}{x}\,dx = \frac{1}{2}\ln|x| + C$$

With the substitution (*substitucija*) $t = 2x$, $dt = 2\,dx$, $dx = \frac{dt}{2}$:

$$\int\frac{1}{t}\,\frac{dt}{2} = \frac{1}{2}\int\frac{1}{t}\,dt = \frac{1}{2}\ln|t| + C' = \frac{1}{2}\ln|2x| + C'$$

$$= \frac{1}{2}\ln|2| + \frac{1}{2}\ln|x| + C', \qquad C' \in \mathbb{R}$$

At first it looks like this is not the same (*ni isto*, crossed out in the notebook). But both results agree with

$$C = C' + \frac{1}{2}\ln|2|.$$

#### 3. Integration by parts (*per partes*, "po delih")

Trick 1 (*trik 1*): integrals have no product or chain rules (*integrali nimajo produktnih in verižnih pravil*). Example: $\int x\sin x\,dx$.

Recipe (*recept*):

$$\boxed{\int u\,dv = uv - \int v\,du}$$

We choose (*izberemo*) $u$ and $dv$. Then we compute (*izračunamo*) $du$ by differentiating (*odv.*) $u$, and $v$ by integrating (*int.*) $dv$.

It works for integrals that we can split into two parts (*za per partes, ko razdelimo lahko na dva dela*), e.g.

$$\int x^5e^x\,dx, \qquad \int x^3\cos x\,dx \quad (dv = \cos x\,dx,\ v = \sin x;\ u = x^3 \Rightarrow du = 3x^2\,dx)$$

For $\int x\sin x\,dx$:

$$u = x, \qquad \frac{du}{dx} = u', \qquad du = u'\,dx = dx$$

$$\int dv = \int\sin x\,dx, \qquad v = -\cos x$$

We do not add the $C$ here; it comes at the end (*ne damo $C$, bomo na koncu*).

$$\int x\sin x\,dx = x\cdot(-\cos x) - \int(-\cos x)\,dx = -x\cos x + \sin x + C, \qquad C \in \mathbb{R}$$

#### 4. Partial fractions (*parcialni ulomki*)

Integrals of rational functions, e.g. $\frac{1}{x + 5}$. If the numerator has a degree at least that of the denominator, we first divide:

$$\frac{x^2 + x - 6}{x + 5} = \text{polynomial (here linear)} + k\cdot\frac{1}{x + 5}$$

Example:

$$\frac{1 + x}{(x + 3)(x + 2)} = \frac{A}{x + 3} + \frac{B}{x + 2}$$

In reality this is a system of equations (*v resnici sistem z enačb*). In general (*splošno*):

$$\frac{Cx + d}{(x - a)(x - b)} = \frac{A}{x - a} + \frac{B}{x - b}$$

Bring the right side to a common denominator:

$$\frac{A(x + 2) + B(x + 3)}{(x + 3)(x + 2)} = \frac{x(A + B) + 2A + 3B}{(x + 3)(x + 2)}$$

Comparing with the numerator $1 + x$, i.e. the coefficient of $x$ (I. st.) and the constant term (II. st.):

$$A + B = 1 \;\big/\cdot(-2), \qquad 2A + 3B = 1$$

$$-2A - 2B = -2 \;\Rightarrow\; B = -1, \qquad A - 1 = 1 \;\Rightarrow\; A = 2$$

$$\frac{1 + x}{(x + 3)(x + 2)} = \frac{2}{x + 3} + \frac{-1}{x + 2}$$

So

$$\int\frac{1 + x}{(x + 3)(x + 2)}\,dx = \int\left(\frac{2}{x + 3} - \frac{1}{x + 2}\right)dx = 2\ln|x + 3| - \ln|x + 2| + C, \qquad C \in \mathbb{R}$$

using linearity and substitution (*linearnost, substitucija (uvedba nove spr.)*).

### Integrating Taylor series term by term

In the region of convergence of a Taylor series (found with the convergence tests — *prek kriterijev*), we can integrate the Taylor series term by term (*lahko Tay. vrsto členoma integriramo*).

$$e^x = 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \dots + \frac{x^n}{n!} + \dots$$

$$\int e^x\,dx = x + \frac{x^2}{2} + \frac{x^3}{3!} + \dots + \frac{x^{n+1}}{(n+1)!} + \dots + C = e^x - 1 + C', \qquad C' \in \mathbb{R}$$

#### The Gaussian function (*Gaussova funkcija*)

$$e^{-x^2} = 1 + (-x^2) + \frac{(-x^2)^2}{2} + \frac{(-x^2)^3}{3!} + \dots + \frac{(-x^2)^n}{n!} + \dots$$

$$= 1 - x^2 + \frac{x^4}{2} - \frac{x^6}{3!} + \dots + \frac{(-1)^n x^{2n}}{n!} + \dots$$

The Gaussian function (also called a bump function in the notebook) is the density of the normal distribution (*gostota za normalno porazdelitev*):

![[Calculus 11 gaussian.svg]]

$\int e^{-x^2}\,dx$ is **not an elementary function** (*ni elementarna funkcija*).

The **central limit theorem** (*centralni limitni izrek*): if we add up independent outcomes, we will converge towards such a limit (*neodvisni izzide seštevamo, bomo konvergirali proti taki limiti*).

Integrating term by term:

$$\int e^{-x^2}\,dx = x - \frac{x^3}{3} + \frac{x^5}{2\cdot 5} - \frac{x^7}{3!\cdot 7} + \dots + \frac{(-1)^n x^{2n+1}}{n!\,(2n+1)} + \dots$$

## Questions

- [ ] How do we decide which factor to take as $u$ and which as $dv$ in integration by parts?
- [ ] What do we do in partial fractions when the denominator has a repeated root or a quadratic factor without real roots?
- [ ] Why is $\int e^{-x^2}\,dx$ not an elementary function, and how do we then compute $\int_{-\infty}^{\infty}e^{-x^2}\,dx$?
- [ ] How exactly does the central limit theorem connect sums of independent outcomes with the Gaussian function?

## Connections

- Course: [[Calculus]]
- Previous lecture: [[2026-12-09 - Stationary Points, Hessian Matrix and Constrained Extrema - 10]]: second derivatives $f_{xx}$, $f_{xy}$, $f_{yy}$ (the Hessian), which are the coefficients of $T_2$
- [[2026-11-25 - Partial Derivatives, Directional Derivative, Gradient and Gradient Descent - 8]]: partial derivatives, the tangent plane, the gradient, level curves
- [[2026-12-02 - Taylor Series, Extrema and Convexity - 9]]: Taylor polynomials and series in one variable, the series of $e^x$
- [[2026-11-04 - Series and Convergence Tests - 5]]: convergence tests for the region of convergence
- [[Taylor Polynomial]], [[Taylor Series]], [[Tangent Plane]], [[Partial Derivative]], [[Hessian Matrix]]
- [[Indefinite Integral]], [[Integration by Substitution]], [[Integration by Parts]], [[Partial Fraction Decomposition]], [[Normal Distribution]], [[Central Limit Theorem]]

## Sources

- Handwritten notes: [[Sources/calculus/photoNotes/lectures/lecture 11.pdf|lecture 11]]
- *Analiza I* (skripta), chapter 5 *Integral*:
  - indefinite integral (Definicija 78), uniqueness up to a constant (Izrek 45) [[Sources/calculus/skripta.pdf#page=157|pp. 147–148]];
  - table of elementary integrals [[Sources/calculus/skripta.pdf#page=159|p. 149]];
  - rules: linearity, per partes (example $\int xe^x\,dx$) [[Sources/calculus/skripta.pdf#page=160|p. 150]];
  - substitution (*uvedba nove spremenljivke*) [[Sources/calculus/skripta.pdf#page=161|pp. 151–152]];
  - integrals of rational functions, partial fractions [[Sources/calculus/skripta.pdf#page=163|p. 153]];
  - integrating power series term by term [[Sources/calculus/skripta.pdf#page=256|p. 246]].
- *Analiza II* (skriptaII), 1.10 Taylor's formula for functions of several variables [[Sources/calculus/skriptaII.pdf#page=66|pp. 60–64]]
