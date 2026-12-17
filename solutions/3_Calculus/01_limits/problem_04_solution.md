# Exercise 4 - Powers and Oscillation

## Question

Analyze the following four sequences:

$$
\left(\frac23\right)^n,\qquad
\left(\frac32\right)^n,\qquad
(-1)^n,\qquad
\frac{(-1)^n}{n}
$$

For each sequence, describe its behavior as $n\to\infty$ and justify whether it converges, diverges, or oscillates.

## Solution

We consider positive integer values of $n$.

### 1. The sequence (2/3)^n

$$
a_n=\left(\frac23\right)^n
$$

The base is positive and less than $1$. Every new term is obtained by multiplying the previous term by $2/3$, so the terms stay positive and become smaller.

For example, the first terms are

$$
a_1=\frac23,\qquad a_2=\frac49,\qquad a_3=\frac8{27}
$$

The sequence is decreasing and bounded below by $0$. Therefore it has a finite limit $L$.

Since $a_{n+1}=(2/3)a_n$, taking limits on both sides gives

$$
L=\frac23 L
$$

Rearranging gives $(1-2/3)L=0$, so $L=0$.

Thus,

$$
\lim_{n\to\infty}\left(\frac23\right)^n=0
$$

This is a **convergent, decreasing geometric sequence**.

### 2. The sequence (3/2)^n

$$
b_n=\left(\frac32\right)^n
$$

This time, the base is greater than $1$. Every term is multiplied by $3/2$, so the positive terms keep increasing.

The first terms are

$$
b_1=\frac32,\qquad b_2=\frac94,\qquad b_3=\frac{27}{8}
$$

We can also justify that there is no upper bound. Bernoulli's inequality says that for $n\ge1$ and $t\ge-1$,

$$
(1+t)^n\ge1+nt
$$

Using $t=1/2$ gives

$$
\left(\frac32\right)^n=\left(1+\frac12\right)^n\ge1+\frac n2
$$

The right side grows without bound as $n\to\infty$. Therefore, $b_n$ also grows without bound.

$$
\lim_{n\to\infty}\left(\frac32\right)^n=+\infty
$$

This sequence is **increasing and divergent to positive infinity**. It does not have a finite real limit.

### 3. The sequence (-1)^n

$$
c_n=(-1)^n
$$

The terms alternate:

$$
c_1=-1,\qquad c_2=1,\qquad c_3=-1,\qquad c_4=1
$$

For every even index $n=2k$,

$$
c_{2k}=(-1)^{2k}=1
$$

For every odd index $n=2k+1$,

$$
c_{2k+1}=(-1)^{2k+1}=-1
$$

If the whole sequence had a limit, its even-indexed and odd-indexed subsequences would approach the same value. But the even subsequence stays at $1$ and the odd subsequence stays at $-1$.

Since these are different, the sequence **oscillates between two values and does not converge**. It is bounded, but being bounded alone is not enough for convergence.

### 4. The sequence (-1)^n/n

$$
d_n=\frac{(-1)^n}{n}
$$

This sequence also changes sign, but now the absolute values of its terms become smaller:

$$
d_1=-1,\qquad d_2=\frac12,\qquad
d_3=-\frac13,\qquad d_4=\frac14
$$

The absolute value is

$$
|d_n|=\frac1n
$$

Since $(-1)^n$ is always either $1$ or $-1$, we know that

$$
-\frac1n\le\frac{(-1)^n}{n}\le\frac1n
$$

The bounds both approach zero:

$$
\lim_{n\to\infty}-\frac1n=0,\qquad
\lim_{n\to\infty}\frac1n=0
$$

By the squeeze theorem,

$$
\lim_{n\to\infty}\frac{(-1)^n}{n}=0
$$

This sequence **oscillates in sign but still converges to zero**. The oscillation gets smaller because the magnitude is $1/n$.

### 5. Compare the four sequences

| Sequence | Behavior | Limit |
| --- | --- | --- |
| $(2/3)^n$ | Positive, decreasing, convergent | $0$ |
| $(3/2)^n$ | Positive, increasing without bound | $+\infty$ (no finite limit) |
| $(-1)^n$ | Alternates between $-1$ and $1$ | Does not exist |
| $(-1)^n/n$ | Alternating signs with shrinking magnitude | $0$ |

The important difference between the last two sequences is that $(-1)^n$ keeps oscillating with the same magnitude, while $(-1)^n/n$ has an amplitude that goes to zero.

## Verification

### 1. Numerical values

The following values show the behavior of all four sequences.

| $n$ | $(2/3)^n$ | $(3/2)^n$ | $(-1)^n$ | $(-1)^n/n$ |
| ---: | ---: | ---: | ---: | ---: |
| $1$ | $0.66667$ | $1.50000$ | $-1$ | $-1.00000$ |
| $2$ | $0.44444$ | $2.25000$ | $1$ | $0.50000$ |
| $3$ | $0.29630$ | $3.37500$ | $-1$ | $-0.33333$ |
| $4$ | $0.19753$ | $5.06250$ | $1$ | $0.25000$ |
| $10$ | $0.01734$ | $57.66504$ | $1$ | $0.10000$ |
| $11$ | $0.01156$ | $86.49756$ | $-1$ | $-0.09091$ |

The first column approaches zero, the second keeps increasing, and the third keeps changing between $1$ and $-1$. The last column changes sign but gets closer to zero.

### 2. Check the even and odd terms of the last sequence

For an even index $n=2k$,

$$
d_{2k}=\frac{1}{2k}\to0
$$

For an odd index $n=2k+1$,

$$
d_{2k+1}=-\frac{1}{2k+1}\to0
$$

Both subsequences approach $0$, in agreement with the squeeze theorem. This confirms why its oscillation does not prevent convergence.

**Final answers:** $(2/3)^n\to0$, $(3/2)^n\to+\infty$, $(-1)^n$ is oscillating and divergent, and $(-1)^n/n\to0$.
