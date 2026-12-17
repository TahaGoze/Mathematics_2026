# Exercise 3 - A Square Root and Removing an Indeterminate Form

## Question

Compute the limit

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right)
$$

using the conjugate expression. Explain why this transformation removes the difficulty.

## Solution

### 1. Identify the indeterminate form

As $n$ tends to infinity, both $\sqrt{n^2+5n}$ and $n$ grow without bound. Directly looking at their difference would give the indeterminate form $\infty-\infty$, which does not tell us the limit.

### 2. Multiply by the conjugate

The conjugate of $\sqrt{n^2+5n}-n$ is $\sqrt{n^2+5n}+n$. For positive $n$, this conjugate is nonzero, so multiplying and dividing by it is allowed:

$$
\sqrt{n^2+5n}-n
=\frac{(\sqrt{n^2+5n}-n)(\sqrt{n^2+5n}+n)}{\sqrt{n^2+5n}+n}
$$

The numerator is a difference of squares. Using $(a-b)(a+b)=a^2-b^2$:

$$
(\sqrt{n^2+5n}-n)(\sqrt{n^2+5n}+n)
=(n^2+5n)-n^2=5n
$$

Therefore,

$$
\sqrt{n^2+5n}-n=\frac{5n}{\sqrt{n^2+5n}+n}
$$

### 3. Simplify and take the limit

Since $n>0$, I can factor $n^2$ from under the square root:

$$
\sqrt{n^2+5n}=\sqrt{n^2\left(1+\frac5n\right)}
=n\sqrt{1+\frac5n}
$$

Substitute this into the denominator:

$$
\frac{5n}{\sqrt{n^2+5n}+n}
=\frac{5n}{n\sqrt{1+\frac5n}+n}
=\frac{5n}{n\left(\sqrt{1+\frac5n}+1\right)}
$$

Cancel $n$:

$$
\sqrt{n^2+5n}-n=\frac5{\sqrt{1+\frac5n}+1}
$$

Now $5/n\to0$ as $n\to\infty$. The square root is continuous at $1$, and the denominator approaches $2$, not zero. Thus,

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right)
=\lim_{n\to\infty}\frac5{\sqrt{1+\frac5n}+1}
=\frac5{\sqrt1+1}
=\frac52
$$

### 4. Why the conjugate helps

The original expression is an $\infty-\infty$ indeterminate form. Multiplying by the conjugate turns the subtraction into a difference of squares, so the $n^2$ terms cancel. We obtain a fraction with numerator $5n$, which can be simplified by dividing by $n$.

After this step, the denominator tends to the nonzero number $2$. The new expression is easier to evaluate and is exactly equal to the original for positive $n$.

## Verification

### 1. Numerical values

Using the original formula:

| $n$ | $\sqrt{n^2+5n}-n$ (approximately) |
| ---: | ---: |
| $10$ | $2.24745$ |
| $100$ | $2.46951$ |
| $1000$ | $2.49688$ |

The values approach $2.5$ as $n$ grows, which supports the calculated limit.

### 2. Check that the transformation is exact

Starting from the rationalized fraction, use the difference of squares in reverse:

$$
\frac{5n}{\sqrt{n^2+5n}+n}
=\frac{(n^2+5n)-n^2}{\sqrt{n^2+5n}+n}
$$

Factor the numerator and cancel the nonzero common factor:

$$
\frac{(\sqrt{n^2+5n}-n)(\sqrt{n^2+5n}+n)}{\sqrt{n^2+5n}+n}
=\sqrt{n^2+5n}-n
$$

This confirms that multiplying by the conjugate did not change the expression.

**Final answer:**

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right)=\frac52=2.5
$$
