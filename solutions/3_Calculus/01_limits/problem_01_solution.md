# Exercise 1 - Dominant Terms in a Sequence

## Question

Compute the limit

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}
$$

and explain why the highest-degree terms determine the result.

## Solution

### 1. Identify the dominant terms

The numerator is $4n^2-3n+1$, and the denominator is $2n^2+5n-7$. Both polynomials have degree $2$.

For large $n$, terms containing $n^2$ grow faster than the terms containing $n$ and the constant terms. The leading terms are $4n^2$ in the numerator and $2n^2$ in the denominator. This suggests that the limit will be $4/2=2$.

### 2. Divide numerator and denominator by n²

I divide every term by $n^2$. This is allowed for positive integers $n$, and a limit as $n\to\infty$ only uses sufficiently large positive values of $n$.

$$
\frac{4n^2-3n+1}{2n^2+5n-7} = \frac{\frac{4n^2}{n^2}-\frac{3n}{n^2}+\frac1{n^2}}
{\frac{2n^2}{n^2}+\frac{5n}{n^2}-\frac7{n^2}}
$$

After simplifying:

$$
\frac{4n^2-3n+1}{2n^2+5n-7} = \frac{4-\frac3n+\frac1{n^2}}
{2+\frac5n-\frac7{n^2}}
$$

### 3. Take the limit

As $n$ becomes larger and larger,

$$
\lim_{n\to\infty}\frac1n=0,\qquad \lim_{n\to\infty}\frac1{n^2}=0
$$

Therefore, the fractions involving $n$ in the denominator approach zero:

$$
\lim_{n\to\infty}
\frac{4-\frac3n+\frac1{n^2}}
{2+\frac5n-\frac7{n^2}} = \frac{4-0+0}{2+0-0} = \frac42=2
$$

The limiting denominator is $2$, not zero, so the quotient rule for limits applies.

### 4. Explain the dominant terms

After dividing by the highest power $n^2$, the coefficients of the leading terms stay as $4$ and $2$. Every lower-degree term contains a fraction such as $1/n$ or $1/n^2$ and therefore disappears in the limit.

This is why the expression behaves like

$$
\frac{4n^2}{2n^2}=\frac42=2
$$

for large $n$. More generally, when the numerator and denominator are polynomials of the same degree, the limit of their ratio as $n\to\infty$ is the ratio of their leading coefficients, provided the denominator's leading coefficient is not zero.

## Verification

### 1. Check with numerical examples

I evaluate the original expression at a few increasing values of $n$.

| $n$ | Numerator | Denominator | Fraction (approximately) |
| ---: | ---: | ---: | ---: |
| $10$ | $371$ | $243$ | $1.5267$ |
| $100$ | $39701$ | $20493$ | $1.9373$ |
| $1000$ | $3997001$ | $2004993$ | $1.9935$ |

The values approach $2$, which agrees with the limit found algebraically.

### 2. Check the difference from 2

I subtract the proposed limit $2$ from the original expression:

$$
\frac{4n^2-3n+1}{2n^2+5n-7}-2 = \frac{4n^2-3n+1-2(2n^2+5n-7)}
{2n^2+5n-7}
$$

Simplifying the numerator gives

$$
\frac{4n^2-3n+1}{2n^2+5n-7}-2 = \frac{-13n+15}{2n^2+5n-7}
$$

Dividing by $n^2$ again:

$$
\frac{-13n+15}{2n^2+5n-7} = \frac{-\frac{13}{n}+\frac{15}{n^2}}
{2+\frac5n-\frac7{n^2}}
$$

This difference tends to $0/2=0$. Therefore, the original expression tends to $2$. This is a second algebraic verification, not just a numerical estimate.

**Final answer:**

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}=2
$$
