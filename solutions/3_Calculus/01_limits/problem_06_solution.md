# Exercise 6 - From a Sequence to a Function: Limit at Infinity

## Question

Compute the limit

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}
$$

Compare this method with Exercise 1. Explain what changes when the variable is the real number $x$ instead of the integer $n$, and what remains the same.

## Solution

### 1. Identify the dominant terms

The numerator is $3x^2-x+1$, and the denominator is $5x^2+4x-2$.

Both polynomials have degree $2$. When $x$ becomes large, the terms with $x^2$ grow faster than the linear and constant terms. The dominant terms are $3x^2$ and $5x^2$.

So I expect a limit equal to the ratio of the leading coefficients:

$$
\frac{3x^2}{5x^2}=\frac35
$$

### 2. Divide by the highest power of x

I divide every term in the numerator and denominator by $x^2$. This is allowed when $x\ne0$, which includes all sufficiently large $x$.

$$
\frac{3x^2-x+1}{5x^2+4x-2}
=\frac{\frac{3x^2}{x^2}-\frac{x}{x^2}+\frac1{x^2}}
{\frac{5x^2}{x^2}+\frac{4x}{x^2}-\frac2{x^2}}
$$

After simplifying:

$$
\frac{3x^2-x+1}{5x^2+4x-2}
=\frac{3-\frac1x+\frac1{x^2}}{5+\frac4x-\frac2{x^2}}
$$

### 3. Calculate the limit

As $x$ tends to positive infinity,

$$
\lim_{x\to\infty}\frac1x=0,\qquad
\lim_{x\to\infty}\frac1{x^2}=0
$$

Therefore,

$$
\lim_{x\to\infty}\frac{3-\frac1x+\frac1{x^2}}{5+\frac4x-\frac2{x^2}}
=\frac{3-0+0}{5+0-0}=\frac35
$$

The limiting denominator is $5$, so the quotient rule applies.

**Result:**

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}=\frac35=0.6
$$

### 4. Compare with Exercise 1

In Exercise 1, the sequence limit was

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}=2
$$

**What stays the same:**

- Both expressions are ratios of polynomials of degree $2$.
- Both solutions divide the numerator and denominator by the highest power, $n^2$ or $x^2$.
- After division, the lower-degree terms contain $1/n$, $1/n^2$ or $1/x$, $1/x^2$, which tend to zero.
- In both cases, the limit is the ratio of the leading coefficients: $4/2$ for the sequence and $3/5$ for the function.

**What changes:**

- For the sequence, $n$ takes positive integer values, so the input moves through $1,2,3,\ldots$.
- For the function, $x$ may take any sufficiently large real value, not just integers.
- We are now taking a function limit at infinity rather than a sequence limit.

Even though the possible inputs are different, the same dominant-term method works.

## Verification

### 1. Numerical values

Substituting increasing values of $x$ into the original function gives:

| $x$ | Numerator | Denominator | Function value (approximately) |
| ---: | ---: | ---: | ---: |
| $10$ | $291$ | $538$ | $0.54089$ |
| $100$ | $29901$ | $50398$ | $0.59330$ |
| $1000$ | $2999001$ | $5003998$ | $0.59932$ |

These values approach $0.6$, which supports the result.

### 2. Check the difference from 3/5

Subtract $3/5$ from the original expression and use a common denominator:

$$
\frac{3x^2-x+1}{5x^2+4x-2}-\frac35
=\frac{5(3x^2-x+1)-3(5x^2+4x-2)}{5(5x^2+4x-2)}
$$

Expand and collect terms in the numerator:

$$
5(3x^2-x+1)-3(5x^2+4x-2)
=15x^2-5x+5-15x^2-12x+6
=-17x+11
$$

Therefore,

$$
\frac{3x^2-x+1}{5x^2+4x-2}-\frac35
=\frac{-17x+11}{5(5x^2+4x-2)}
$$

Dividing by $x^2$ gives

$$
\frac{-17x+11}{5(5x^2+4x-2)}
=\frac{-\frac{17}{x}+\frac{11}{x^2}}{5(5+\frac4x-\frac2{x^2})}
$$

This difference tends to $0/25=0$, confirming that the function approaches $3/5$.

**Final answer:**

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}=\frac35
$$
