# Exercise 13 - Fundamental Trigonometric Limit

## Question

Using the fundamental limit

$$
\lim_{x\to0}\frac{\sin x}{x}=1
$$

calculate

$$
\lim_{x\to0}\frac{\sin5x}{x}
$$

and

$$
\lim_{x\to0}\frac{\sin2x}{\sin3x}
$$

Show how each expression can be reduced to the known limit.

## Solution

The fundamental trigonometric limit is

$$
\lim_{u\to0}\frac{\sin u}{u}=1
$$

Angles in this formula must be measured in radians. A substitution like $u=5x$ or $u=3x$ is valid because the new variable also approaches zero when $x\to0$.

### 1. First limit: sin(5x)/x

The numerator contains $5x$ inside the sine function. To create the fundamental form, I multiply and divide by $5$:

$$
\frac{\sin5x}{x}
=5\frac{\sin5x}{5x}
$$

Let $u=5x$. Then $u\to0$ as $x\to0$, so

$$
\lim_{x\to0}\frac{\sin5x}{5x}
=\lim_{u\to0}\frac{\sin u}{u}=1
$$

Therefore,

$$
\lim_{x\to0}\frac{\sin5x}{x}
=5\cdot1=5
$$

### 2. Second limit: sin(2x)/sin(3x)

The numerator and denominator both approach $0$. I rewrite the expression so that each sine is divided by its own argument:

$$
\frac{\sin2x}{\sin3x}
=\frac{\sin2x}{2x}\cdot\frac{3x}{\sin3x}\cdot\frac23
$$

This equality is valid for nonzero $x$ sufficiently close to zero, where $\sin3x$ is also nonzero.

The first factor has the limit

$$
\lim_{x\to0}\frac{\sin2x}{2x}=1
$$

For the second factor, first use the fundamental limit in the denominator:

$$
\lim_{x\to0}\frac{\sin3x}{3x}=1
$$

Since the limiting value is nonzero, its reciprocal also approaches $1$:

$$
\lim_{x\to0}\frac{3x}{\sin3x}=1
$$

Multiplying these limits gives

$$
\lim_{x\to0}\frac{\sin2x}{\sin3x}
=1\cdot1\cdot\frac23=\frac23
$$

### 3. Compare the methods

For $\sin5x/x$, only one factor of $5$ is needed to match the fundamental limit.

For $\sin2x/\sin3x$, the numerator and denominator are each converted to a sine-over-argument expression. The remaining constant is the ratio of their coefficients, $2/3$.

## Verification

### 1. Numerical values from both sides

| $x$ (radians) | $\sin5x/x$ (approx.) | $\sin2x/\sin3x$ (approx.) |
| ---: | ---: | ---: |
| $-0.10$ | $4.794255$ | $0.672270$ |
| $-0.01$ | $4.997917$ | $0.666722$ |
| $0.01$ | $4.997917$ | $0.666722$ |
| $0.10$ | $4.794255$ | $0.672270$ |

As $x$ gets closer to zero, the values approach $5$ and $0.666667$ respectively.

### 2. Check the algebraic factorization

For the second expression, the factors simplify back to the original fraction:

$$
\frac{\sin2x}{2x}\cdot\frac{3x}{\sin3x}\cdot\frac23
=\frac{\sin2x}{\sin3x}
$$

The identity holds whenever the denominators are nonzero. This verifies the transformation used for the limit.

**Final answers:**

$$
\lim_{x\to0}\frac{\sin5x}{x}=5
$$

$$
\lim_{x\to0}\frac{\sin2x}{\sin3x}=\frac23
$$
