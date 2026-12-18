# Exercise 11 - An n-th Root

## Question

Compute

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}
$$

Explain which term is dominant and why the method looks different from the limit of a quotient of polynomials.

## Solution

### 1. Identify the dominant term

The expression contains two exponential terms, $5^n$ and $2^n$.

Since $5>2$, the term $5^n$ grows faster. To see the difference, divide the smaller term by the larger term:

$$
\frac{2^n}{5^n}=\left(\frac25\right)^n
$$

The base $2/5$ is between $0$ and $1$, so

$$
\lim_{n\to\infty}\left(\frac25\right)^n=0
$$

This means that $2^n$ becomes small relative to $5^n$, even though both terms grow.

### 2. Factor the dominant term from the root

I factor $5^n$ from the sum inside the root:

$$
5^n+2^n=5^n\left(1+\left(\frac25\right)^n\right)
$$

For positive terms, the $n$-th root of a product is the product of the $n$-th roots:

$$
\sqrt[n]{5^n+2^n}
=\sqrt[n]{5^n}\sqrt[n]{1+\left(\frac25\right)^n}
$$

Since $\sqrt[n]{5^n}=5$ for positive integers $n$, this simplifies to

$$
\sqrt[n]{5^n+2^n}
=5\left(1+\left(\frac25\right)^n\right)^{1/n}
$$

### 3. Justify the limit

For every positive integer $n$,

$$
0<\left(\frac25\right)^n\le1
$$

Therefore,

$$
1\le1+\left(\frac25\right)^n\le2
$$

Taking the increasing $n$-th root of all three positive numbers gives

$$
1\le\left(1+\left(\frac25\right)^n\right)^{1/n}\le2^{1/n}
$$

The upper bound approaches $1$ because

$$
2^{1/n}=e^{(\ln2)/n}\to e^0=1
$$

The lower bound is always $1$. By the squeeze theorem, the factor between them approaches $1$:

$$
\lim_{n\to\infty}\left(1+\left(\frac25\right)^n\right)^{1/n}=1
$$

Multiplying by $5$, we obtain

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}=5\cdot1=5
$$

### 4. Compare with quotients of polynomials

For a quotient of polynomials, such as

$$
\frac{4n^2-3n+1}{2n^2+5n-7}
$$

we divide the numerator and denominator by the highest power, here $n^2$. The lower-degree terms then tend to zero, leaving a ratio of leading coefficients.

In this problem, there is **a sum of exponential terms inside an $n$-th root**, not a quotient of polynomials. I factor out the larger exponential $5^n$. After taking the root, it becomes the number $5$.

The term $(2/5)^n$ measures how small the other exponential is compared with $5^n$. This is why the dominant-term idea still works, although the algebraic transformation is different.

## Verification

### 1. Check numerical values

The values of the original expression for increasing $n$ are:

| $n$ | $\sqrt[n]{5^n+2^n}$ (approximately) |
| ---: | ---: |
| $1$ | $7.000000$ |
| $2$ | $5.385165$ |
| $5$ | $5.010198$ |
| $10$ | $5.000052$ |
| $20$ | $5.000000$ |

These values approach $5$ from above.

### 2. Verify a direct bound

Because $0<2^n\le5^n$ for every positive integer $n$,

$$
5^n\le5^n+2^n\le2\cdot5^n
$$

Taking $n$-th roots:

$$
5\le\sqrt[n]{5^n+2^n}\le5\cdot2^{1/n}
$$

Both ends tend to $5$ as $n\to\infty$, confirming the limit using the squeeze theorem directly.

**Final answer:**

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}=5
$$
