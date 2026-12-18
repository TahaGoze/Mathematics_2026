# Exercise 10 - Continuity of a Piecewise Function

## Question

Find the value of $a$ that makes the function

$$
f(x)=
\begin{cases}
ax+1, & x<2,\\
x^2-1, & x\ge2.\\
\end{cases}
$$

continuous at $x=2$. Explicitly compare the left-hand limit, right-hand limit, and the value of the function at $x=2$.

## Solution

### 1. Recall the condition for continuity

A function is continuous at $x=2$ if both one-sided limits exist and agree with the function value:

$$
\lim_{x\to2^-}f(x)=\lim_{x\to2^+}f(x)=f(2)
$$

Because the function has two different rules, I check the left and right sides separately.

### 2. Left-hand limit

When $x<2$, the formula is $f(x)=ax+1$.

A linear expression is continuous, so its left-hand limit is found by letting $x$ approach $2$:

$$
\lim_{x\to2^-}f(x)=\lim_{x\to2^-}(ax+1)=2a+1
$$

### 3. Right-hand limit and function value

When $x\ge2$, the formula is $f(x)=x^2-1$. This polynomial is continuous, so

$$
\lim_{x\to2^+}f(x)=\lim_{x\to2^+}(x^2-1)=4-1=3
$$

The second rule also applies at $x=2$ because the condition includes equality. Therefore,

$$
f(2)=2^2-1=3
$$

The right-hand limit and function value are already equal.

### 4. Find a

For continuity, the left-hand limit must also equal $3$:

$$
2a+1=3
$$

Subtracting $1$ from both sides:

$$
2a=2
$$

Dividing by $2$ gives

$$
a=1
$$

With this value, the two pieces of the function are

$$
f(x)=
\begin{cases}
x+1, & x<2,\\
x^2-1, & x\ge2.\\
\end{cases}
$$

They meet at the point $(2,3)$, so there is no jump or hole at $x=2$.

## Verification

### 1. Check all three quantities using a = 1

The left-hand limit is

$$
\lim_{x\to2^-}(x+1)=2+1=3
$$

The right-hand limit is

$$
\lim_{x\to2^+}(x^2-1)=2^2-1=3
$$

The actual function value is

$$
f(2)=2^2-1=3
$$

Thus,

$$
\lim_{x\to2^-}f(x)=\lim_{x\to2^+}f(x)=f(2)=3
$$

All three required values agree.

### 2. Check nearby values

| $x$ | Rule used | $f(x)$ when $a=1$ |
| ---: | --- | ---: |
| $1.9$ | $x+1$ | $2.9$ |
| $1.99$ | $x+1$ | $2.99$ |
| $2$ | $x^2-1$ | $3$ |
| $2.01$ | $x^2-1$ | $3.0401$ |
| $2.1$ | $x^2-1$ | $3.41$ |

The values approach $3$ from both sides, which is consistent with the algebraic proof.

**Final answer:** The function is continuous at $x=2$ when $a=1$. Both one-sided limits and the function value are equal to $3$.
