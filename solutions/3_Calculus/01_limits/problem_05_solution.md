# Exercise 5 - The Classical Limit Leading to the Number e

## Question

Find the limit

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n
$$

Calculate several terms for increasing positive integers $n$, compare them with the value of the limit, and explain why numerical examples alone are not a proof.

## Solution

### 1. Calculate some terms

Let

$$
a_n=\left(1+\frac1n\right)^n
$$

Substitute some positive integers to see how the sequence behaves.

For $n=1$:

$$
a_1=(1+1)^1=2
$$

For $n=2$:

$$
a_2=\left(1+\frac12\right)^2=\left(\frac32\right)^2=\frac94=2.25
$$

For $n=5$:

$$
a_5=\left(\frac65\right)^5=2.48832
$$

Here are several values, rounded to five decimal places:

| $n$ | $a_n=(1+1/n)^n$ |
| ---: | ---: |
| $1$ | $2.00000$ |
| $2$ | $2.25000$ |
| $5$ | $2.48832$ |
| $10$ | $2.59374$ |
| $100$ | $2.70481$ |
| $1000$ | $2.71692$ |

The values increase and seem to approach a number near $2.71828$. This number is the mathematical constant $e$.

### 2. Establish the limit

We can justify the result rather than relying only on the numerical pattern.

For any $t>0$, the natural logarithm satisfies the inequality

$$
\frac{t}{1+t}\le\ln(1+t)\le t
$$

One reason for this inequality is that, between $1$ and $1+t$, the function $1/x$ lies between $1/(1+t)$ and $1$. Integrating these bounds gives the displayed inequality.

Set $t=1/n$, where $n$ is a positive integer:

$$
\frac{1/n}{1+1/n}\le\ln\left(1+\frac1n\right)\le\frac1n
$$

Simplifying the left side:

$$
\frac1{n+1}\le\ln\left(1+\frac1n\right)\le\frac1n
$$

Multiply every part by the positive number $n$:

$$
\frac{n}{n+1}\le n\ln\left(1+\frac1n\right)\le1
$$

Using the logarithm rule $n\ln a=\ln(a^n)$, this becomes

$$
\frac{n}{n+1}\le\ln\left(\left(1+\frac1n\right)^n\right)\le1
$$

Now both the left and right bounds approach $1$:

$$
\lim_{n\to\infty}\frac{n}{n+1}=1
$$

By the squeeze theorem,

$$
\lim_{n\to\infty}\ln\left(\left(1+\frac1n\right)^n\right)=1
$$

The exponential function is continuous, and $e^1=e$. Therefore,

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n=e
$$

Numerically,

$$
e\approx2.718281828
$$

### 3. Why a few values do not prove a limit

The table shows only six terms. A limit describes what happens to the sequence for **all sufficiently large** $n$, not just the values we have checked.

A sequence might look close to one number for its first several terms but behave differently later. Numerical values therefore help us guess the limit but cannot prove it.

The logarithm inequalities above are different: they work for every positive integer $n$. Because both bounds tend to $1$, the squeeze theorem gives a mathematical justification for the limit.

## Verification

### 1. Compare large terms with e

Using $e\approx2.718281828$:

| $n$ | $a_n$ (approximately) | $e-a_n$ (approximately) |
| ---: | ---: | ---: |
| $10$ | $2.59374246$ | $0.12453937$ |
| $100$ | $2.70481383$ | $0.01346800$ |
| $1000$ | $2.71692393$ | $0.00135790$ |

The difference becomes smaller when $n$ increases. This agrees with the limit found above.

### 2. Check the theoretical bounds

From the logarithm inequality, we also obtained

$$
\frac{n}{n+1}\le\ln(a_n)\le1
$$

Exponentiating each part gives

$$
e^{n/(n+1)}\le a_n\le e
$$

Both bounds approach $e$ as $n\to\infty$, so this is another way to see the squeeze result directly for $a_n$.

**Final answer:**

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n=e\approx2.71828
$$
