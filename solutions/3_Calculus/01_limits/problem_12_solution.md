# Exercise 12 - Exponential Function Limit

## Question

Compute

$$
\lim_{x\to0}(1+3x)^{1/x}
$$

Connect this result with the classical limit in Exercise 5 and show a suitable transformation.

## Solution

### 1. Recognize the classical pattern

In Exercise 5, we found the sequence limit

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n=e
$$

The expression in this exercise looks similar, but it contains the real variable $x$ and the coefficient $3$.

When $x$ is close enough to $0$, the base $1+3x$ is positive, so the real power is defined.

### 2. Make a substitution

Let

$$
t=3x
$$

As $x\to0$, we also have $t\to0$, and $1/x=3/t$. The original expression becomes

$$
(1+3x)^{1/x}=(1+t)^{3/t}
$$

Using the power rule for a positive base,

$$
(1+t)^{3/t}=\left((1+t)^{1/t}\right)^3
$$

The classical continuous-variable form of Exercise 5 is

$$
\lim_{t\to0}(1+t)^{1/t}=e
$$

Therefore, by continuity of the cube function,

$$
\lim_{x\to0}(1+3x)^{1/x}=e^3
$$

### 3. Justify the continuous-variable limit

Exercise 5 directly deals with positive integers, so it is important to justify that the same idea works when $t$ approaches $0$ through real values from either side.

For a positive base, take a natural logarithm:

$$
\ln\left((1+t)^{1/t}\right)=\frac{\ln(1+t)}t
$$

We can use bounds for the logarithm when $t$ is close to $0$.

For $t>0$, the standard logarithm inequality gives

$$
\frac1{1+t}\le\frac{\ln(1+t)}t\le1
$$

For $-1<t<0$, the order of the bounds is

$$
1\le\frac{\ln(1+t)}t\le\frac1{1+t}
$$

Both bounds tend to $1$ as $t\to0$. These inequalities follow by comparing the function $1/u$ with its endpoint values while integrating between $1$ and $1+t$.

By the squeeze theorem, from either side,

$$
\lim_{t\to0}\frac{\ln(1+t)}t=1
$$

The exponential function is continuous, so

$$
\lim_{t\to0}(1+t)^{1/t}=e^1=e
$$

This confirms that the transformation in Step 2 also works for the two-sided limit.

### 4. Numerical result

The final limit is

$$
e^3\approx20.085537
$$

## Verification

### 1. Evaluate on both sides of zero

| $x$ | $(1+3x)^{1/x}$ (approximately) |
| ---: | ---: |
| $-0.01$ | $21.029385$ |
| $-0.001$ | $20.176308$ |
| $0.001$ | $19.995535$ |
| $0.01$ | $19.218632$ |

The values approach about $20.085537$ from above on the left and from below on the right, which is consistent with the answer.

### 2. Check by taking logarithms directly

Write

$$
y(x)=(1+3x)^{1/x}
$$

For $x\ne0$ close to zero,

$$
\ln y(x)=\frac{\ln(1+3x)}x
=3\frac{\ln(1+3x)}{3x}
$$

The fraction on the right tends to $1$. Thus $\ln y(x)\to3$ and consequently $y(x)\to e^3$.

**Final answer:**

$$
\lim_{x\to0}(1+3x)^{1/x}=e^3\approx20.085537
$$
