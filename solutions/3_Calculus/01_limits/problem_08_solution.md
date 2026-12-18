# Exercise 8 - A Square Root in a Function Limit

## Question

Compute

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
$$

by rationalizing the numerator. Compare this method with Exercise 3, where a conjugate was used for a sequence limit.

## Solution

### 1. Check the indeterminate form

At $x=4$, the numerator is $\sqrt4-2=0$ and the denominator is $4-4=0$. Direct substitution gives $0/0$.

To remove this problem, I will multiply by the conjugate of the numerator.

### 2. Rationalize the numerator

The conjugate of $\sqrt{x}-2$ is $\sqrt{x}+2$. For $x\ge0$ and $x\ne4$,

$$
\frac{\sqrt{x}-2}{x-4}
=\frac{(\sqrt{x}-2)(\sqrt{x}+2)}{(x-4)(\sqrt{x}+2)}
$$

Use the difference of two squares:

$$
(\sqrt{x}-2)(\sqrt{x}+2)=x-4
$$

The numerator is now the same factor as part of the denominator:

$$
\frac{(\sqrt{x}-2)(\sqrt{x}+2)}{(x-4)(\sqrt{x}+2)}
=\frac{x-4}{(x-4)(\sqrt{x}+2)}
$$

Cancel $x-4$ for $x\ne4$:

$$
\frac{x-4}{(x-4)(\sqrt{x}+2)}
=\frac1{\sqrt{x}+2}
$$

### 3. Find the limit

The new denominator is continuous and approaches $4$:

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
=\lim_{x\to4}\frac1{\sqrt{x}+2}
=\frac1{2+2}
=\frac14
$$

### 4. Compare with Exercise 3

Exercise 3 calculated the sequence limit

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right)=\frac52
$$

That expression had an $\infty-\infty$ indeterminate form. Multiplying by the conjugate changed the difference of square roots into a difference of squares and allowed a simplification.

This exercise uses the **same algebraic idea**, but the original indeterminate form is $0/0$ and the variable is a real number approaching $4$, not an integer approaching infinity.

In both problems, multiplication by the conjugate creates a factor that can be simplified. The original limit is unchanged because the identities hold for all points sufficiently close to the limit point within the domain.

## Verification

### 1. Test values on each side of 4

| $x$ | Original fraction (approx.) | Rationalized fraction (approx.) |
| ---: | ---: | ---: |
| 3.99 | 0.250156 | 0.250156 |
| 4.01 | 0.249844 | 0.249844 |

These values agree and approach $0.25$ from the two sides.

### 2. Check the exact identity

For $x\ge0$ and $x\ne4$, we have

$$
x-4=(\sqrt{x}-2)(\sqrt{x}+2)
$$

Therefore,

$$
\frac{\sqrt{x}-2}{x-4}
=\frac{\sqrt{x}-2}{(\sqrt{x}-2)(\sqrt{x}+2)}
=\frac1{\sqrt{x}+2}
$$

The rationalized fraction is equal to the original wherever the original is defined. This confirms that the cancellation is valid for computing the limit.

**Final answer:**

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}=\frac14
$$
