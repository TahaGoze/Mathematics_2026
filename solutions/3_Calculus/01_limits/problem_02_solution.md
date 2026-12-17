# Exercise 2 - Different Growth Rates

## Question

Compute the two limits:

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4}
$$

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}
$$

Compare the results and explain how the degrees of the numerator and denominator affect the behavior of a ratio of polynomials.

## Solution

### 1. First limit

Consider

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4}
$$

The numerator has degree $1$, while the denominator has degree $2$. Since $n^2$ grows faster than $n$, I expect the fraction to approach zero.

To show this, I divide the numerator and denominator by $n^2$. This is allowed because $n$ is positive as it approaches infinity.

$$
\frac{3n+1}{n^2+4}=\frac{\frac{3}{n}+\frac{1}{n^2}}{1+\frac{4}{n^2}}
$$

As $n\to\infty$, both $1/n$ and $1/n^2$ approach zero:

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4}=\frac{0+0}{1+0}=0
$$

**First result:**

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4}=0
$$

### 2. Second limit

Now consider

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}
$$

The numerator has degree $3$, while the denominator has degree $2$. The leading term $2n^3$ grows faster than $5n^2$, so I expect the fraction to grow without bound.

I divide the numerator and denominator by $n^2$:

$$
\frac{2n^3-n}{5n^2+1}=\frac{2n-\frac1n}{5+\frac1{n^2}}
$$

As $n\to\infty$, the denominator approaches $5$, which is positive, while the numerator $2n-1/n$ increases without bound. Therefore, the whole fraction tends to positive infinity.

Another way to check the growth rate is to divide the fraction by $n$:

$$
\frac1n\cdot\frac{2n^3-n}{5n^2+1}=\frac{2-\frac1{n^2}}{5+\frac1{n^2}}
$$

The right side has the limit

$$
\lim_{n\to\infty}\frac{2-\frac1{n^2}}{5+\frac1{n^2}}=\frac25
$$

So, for large positive $n$, the original fraction behaves approximately like $(2/5)n$. Since this grows without bound, it confirms the result.

**Second result:**

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}=+\infty
$$

This means that there is no finite real limit; the expression diverges to positive infinity.

### 3. Compare the limits

The two expressions have different results because of the degrees of their polynomials.

- In the first fraction, the numerator has smaller degree than the denominator ($1<2$). The denominator grows faster, and the ratio approaches $0$.
- In the second fraction, the numerator has larger degree than the denominator ($3>2$). The numerator grows faster, and the ratio increases without bound.

A useful general observation for ratios of polynomials as $n\to+\infty$ is:

1. **Numerator degree smaller:** the limit is $0$.
2. **Degrees equal:** the limit is the ratio of the leading coefficients.
3. **Numerator degree larger:** the magnitude of the fraction grows without bound. The sign of the leading-coefficient ratio determines whether it tends to $+\infty$ or $-\infty$.

The rule assumes that the polynomials have nonzero leading coefficients and that the denominator is nonzero for sufficiently large $n$.

## Verification

### 1. Compare numerical values

I substitute some large values of $n$ into each fraction:

| $n$ | $(3n+1)/(n^2+4)$ | $(2n^3-n)/(5n^2+1)$ |
| ---: | ---: | ---: |
| $10$ | $31/104\approx0.29808$ | $1990/501\approx3.97206$ |
| $100$ | $301/10004\approx0.03009$ | $1999900/50001\approx39.99720$ |
| $1000$ | $3001/1000004\approx0.00300$ | $1999999000/5000001\approx399.99972$ |

The first column of fractions becomes smaller and approaches $0$. The second column grows rapidly, which agrees with a result of $+\infty$.

### 2. Verify using the leading terms

For the first fraction, compare the dominant terms:

$$
\frac{3n}{n^2}=\frac3n\to0
$$

For the second fraction:

$$
\frac{2n^3}{5n^2}=\frac25n\to+\infty
$$

These dominant-term comparisons agree with the exact calculations above.

**Final answers:**

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4}=0
$$

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}=+\infty
$$
