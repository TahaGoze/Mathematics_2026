# Exercise 7 - Limit at a Point and Canceling a Factor

## Question

Compute

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}
$$

and explain why the value of the original function at $x=3$ is not needed to calculate its limit.

## Solution

### 1. Check direct substitution

If $x=3$, the numerator is

$$
3^2-4(3)+3=9-12+3=0
$$

and the denominator is $3-3=0$. Direct substitution gives the indeterminate form $0/0$, so the fraction cannot be evaluated at exactly $x=3$.

### 2. Factor and cancel

Two numbers with product $3$ and sum $-4$ are $-1$ and $-3$. Therefore,

$$
x^2-4x+3=(x-1)(x-3)
$$

Substitute this factorization into the fraction:

$$
\frac{x^2-4x+3}{x-3}=\frac{(x-1)(x-3)}{x-3}
$$

For $x\ne3$, the common nonzero factor $x-3$ cancels:

$$
\frac{(x-1)(x-3)}{x-3}=x-1
$$

### 3. Calculate the limit

Because $x-1$ is continuous at $3$,

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}
=\lim_{x\to3}(x-1)=3-1=2
$$

### 4. Why f(3) is not required

A limit describes what happens to function values as $x$ approaches a point, not what the function equals at that exact point. The original rational function is undefined at $x=3$, but for every nearby $x\ne3$ it is equal to $x-1$.

Its graph is the line $y=x-1$ with a missing point (a hole) at $(3,2)$. The values still approach $2$ from both sides.

## Verification

### 1. Test points near 3

| $x$ | Original fraction (approximately) | Simplified $x-1$ |
| ---: | ---: | ---: |
| 2.90 | 1.90 | 1.90 |
| 2.99 | 1.99 | 1.99 |
| 3.01 | 2.01 | 2.01 |
| 3.10 | 2.10 | 2.10 |

Both columns agree for values different from $3$ and approach $2$.

### 2. Expand the factorization

$$
(x-1)(x-3)=x^2-3x-x+3=x^2-4x+3
$$

This confirms the factorization and justifies the cancellation for $x\ne3$.

**Final answer:**

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}=2
$$
