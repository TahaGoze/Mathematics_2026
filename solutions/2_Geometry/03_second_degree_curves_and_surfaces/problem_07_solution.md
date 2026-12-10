# Exercise 7 - Classifying a Second-Degree Equation

## Question

Determine the type of curve or object described by each equation:

1. $4x^2+9y^2=36$
2. $x^2-y^2=1$
3. $x^2-4y=0$
4. $x^2+y^2+1=0$

For the fourth equation, explain why there are no real points.

## Solution

### 1. Equation: 4x² + 9y² = 36

I divide the whole equation by $36$ to get the standard form:

$$
\frac{4x^2}{36}+\frac{9y^2}{36}=1
$$

Simplifying gives

$$
\frac{x^2}{9}+\frac{y^2}{4}=1
$$

Both squared terms are added and have positive coefficients. This is the standard form of an **ellipse**:

$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}=1
$$

From the denominators,

$$
a^2=9,\qquad b^2=4
$$

So the horizontal semiaxis is $a=3$ and the vertical semiaxis is $b=2$.

The ellipse is centered at $(0,0)$. Its intercepts are $(3,0)$, $(-3,0)$, $(0,2)$, and $(0,-2)$. It is longer along the $x$-axis.

**Classification: Ellipse.**

### 2. Equation: x² - y² = 1

I can write the equation as

$$
\frac{x^2}{1}-\frac{y^2}{1}=1
$$

This matches the standard form

$$
\frac{x^2}{a^2}-\frac{y^2}{b^2}=1
$$

The minus sign between the two squared terms identifies a **hyperbola**.

Here,

$$
a^2=1,\qquad b^2=1
$$

Thus, $a=1$ and $b=1$. The center is $(0,0)$, and the two branches open left and right because the positive squared term is $x^2$.

The vertices are $(-1,0)$ and $(1,0)$. The asymptotes are

$$
y=\frac ba x=x,\qquad y=-\frac ba x=-x
$$

**Classification: Hyperbola.**

### 3. Equation: x² - 4y = 0

First, I isolate the term with $y$:

$$
x^2=4y
$$

A vertical parabola with its vertex at the origin has the standard equation

$$
x^2=4py
$$

Comparing the equations gives

$$
4p=4
$$

Therefore,

$$
p=1
$$

Only $x$ is squared, while $y$ is linear. This identifies a **parabola**, not an ellipse or hyperbola.

Its vertex is $(0,0)$, its axis of symmetry is $x=0$, and it opens upward because $p$ is positive. Its focus is $(0,1)$, and its directrix is $y=-1$.

**Classification: Upward-opening parabola.**

### 4. Equation: x² + y² + 1 = 0

I move the constant to the right side:

$$
x^2+y^2=-1
$$

For any real numbers $x$ and $y$, their squares are nonnegative:

$$
x^2\geq0,\qquad y^2\geq0
$$

Therefore,

$$
x^2+y^2\geq0
$$

But the equation requires this sum to equal $-1$, which is negative. This is impossible for real $x$ and $y$.

The expression resembles a circle equation centered at the origin, but it would require a squared radius of $-1$. There is **no real curve and no real points**.

**Classification: Empty set in the real coordinate plane.**

## Verification

### 1. Verify a point on the ellipse

For $(3,0)$ in the original equation:

$$
4(3)^2+9(0)^2=36+0=36
$$

The point satisfies the ellipse equation.

### 2. Verify a point on the hyperbola

For $(\sqrt2,1)$:

$$
(\sqrt2)^2-1^2=2-1=1
$$

This confirms a real point on the hyperbola.

### 3. Verify a point on the parabola

For $(2,1)$ in the original equation:

$$
2^2-4(1)=4-4=0
$$

This confirms a real point on the parabola.

### 4. Verify why the last equation has no real solution

For real $x$ and $y$, the left-hand side is

$$
x^2+y^2+1\geq1
$$

It can never equal zero. Therefore, the last equation has no real solutions, not even at the origin.

**Final answers:**

1. $4x^2+9y^2=36$: ellipse.
2. $x^2-y^2=1$: hyperbola.
3. $x^2-4y=0$: upward-opening parabola.
4. $x^2+y^2+1=0$: no real points (empty set).
