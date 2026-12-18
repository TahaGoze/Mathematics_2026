# Exercise 14 - A 0/0 Limit with Trigonometry

## Question

Compute

$$
\lim_{x\to0}\frac{1-\cos x}{x^2}
$$

without using l'Hopital's rule. Justify the result by combining a trigonometric identity with the fundamental limit $\lim_{u\to0}\sin u/u=1$.

## Solution

### 1. Identify the indeterminate form

Direct substitution gives

$$
1-\cos0=1-1=0
$$

and $x^2=0$ at $x=0$. Thus the fraction has a $0/0$ form and needs to be simplified before taking the limit.

### 2. Use a trigonometric identity

The half-angle identity is

$$
1-\cos x=2\sin^2\left(\frac x2\right)
$$

Substitute this identity into the fraction:

$$
\frac{1-\cos x}{x^2}
=\frac{2\sin^2(x/2)}{x^2}
$$

To produce the fundamental sine limit, multiply and divide by the appropriate factor. Since $(x/2)^2=x^2/4$, we can write

$$
\frac{2\sin^2(x/2)}{x^2}
=\frac12\left(\frac{\sin(x/2)}{x/2}\right)^2
$$

This equality holds for all nonzero $x$ close to zero.

### 3. Use the fundamental limit

Set $u=x/2$. As $x\to0$, $u\to0$. The fundamental trigonometric limit tells us

$$
\lim_{x\to0}\frac{\sin(x/2)}{x/2}
=\lim_{u\to0}\frac{\sin u}{u}=1
$$

Therefore,

$$
\lim_{x\to0}\frac{1-\cos x}{x^2}
=\frac12\cdot1^2=\frac12
$$

No derivatives or l'Hopital's rule are needed.

## Verification

### 1. Check numerical values

The expression has the same value at $x$ and $-x$ because cosine is even and $x^2$ is also even.

| $x$ (radians) | $(1-\cos x)/x^2$ (approximately) |
| ---: | ---: |
| $-0.10$ | $0.49958347$ |
| $-0.01$ | $0.49999583$ |
| $0.01$ | $0.49999583$ |
| $0.10$ | $0.49958347$ |

The values approach $0.5$ on both sides of zero.

### 2. Check with a second identity

As another verification, multiply numerator and denominator by $1+\cos x$:

$$
\frac{1-\cos x}{x^2}
=\frac{(1-\cos x)(1+\cos x)}{x^2(1+\cos x)}
$$

Use the identity $1-\cos^2x=\sin^2x$:

$$
\frac{(1-\cos x)(1+\cos x)}{x^2(1+\cos x)}
=\frac{\sin^2x}{x^2(1+\cos x)}
=\left(\frac{\sin x}{x}\right)^2\frac1{1+\cos x}
$$

The sine factor tends to $1$ and $\cos x$ tends to $1$, so

$$
\lim_{x\to0}\left(\frac{\sin x}{x}\right)^2\frac1{1+\cos x}
=\frac{1^2}{1+1}=\frac12
$$

Both methods give the same answer and use trigonometric identities and familiar limits.

**Final answer:**

$$
\lim_{x\to0}\frac{1-\cos x}{x^2}=\frac12
$$
