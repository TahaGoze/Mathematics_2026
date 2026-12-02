# Exercise 15 - Comparing Directions Using the Cosine of the Angle

## Question

Given the vectors

$$
a=(1,2,1),\qquad b=(2,4,2),\qquad c=(2,0,3)
$$

1. For each pair $(a,b)$, $(a,c)$, and $(b,c)$, calculate the value

$$
\frac{u\cdot v}{\|u\|\|v\|}
$$

2. Order the pairs by increasing angle between their vectors.
3. Explain why the value for $a$ and $b$ equals $1$ even though their lengths are different.

## Solution

### 1. Find the lengths

For a vector $u=(u_1,u_2,u_3)$, its length is

$$
\|u\|=\sqrt{u_1^2+u_2^2+u_3^2}
$$

I calculate the lengths of the three given vectors:

$$
\|a\|=\sqrt{1^2+2^2+1^2}=\sqrt6
$$

$$
\|b\|=\sqrt{2^2+4^2+2^2}=\sqrt{24}=2\sqrt6
$$

$$
\|c\|=\sqrt{2^2+0^2+3^2}=\sqrt{13}
$$

### 2. Calculate the cosine for each pair

The formula for the cosine of the angle between two nonzero vectors is

$$
\cos\theta=\frac{u\cdot v}{\|u\|\|v\|}
$$

**Pair (a, b):**

First, I calculate the dot product:

$$
a\cdot b=1\cdot2+2\cdot4+1\cdot2=2+8+2=12
$$

Then the cosine value is

$$
\frac{a\cdot b}{\|a\|\|b\|}
=\frac{12}{\sqrt6\cdot2\sqrt6}
=\frac{12}{12}=1
$$

So the angle between $a$ and $b$ is $0^\circ$.

**Pair (a, c):**

The dot product is

$$
a\cdot c=1\cdot2+2\cdot0+1\cdot3=2+0+3=5
$$

The cosine value is

$$
\frac{a\cdot c}{\|a\|\|c\|}
=\frac{5}{\sqrt6\cdot\sqrt{13}}
=\frac5{\sqrt{78}}
$$

Therefore, the angle is

$$
\theta_{ac}=\arccos\left(\frac5{\sqrt{78}}\right)\approx55.52^\circ
$$

**Pair (b, c):**

The dot product is

$$
b\cdot c=2\cdot2+4\cdot0+2\cdot3=4+0+6=10
$$

The cosine value is

$$
\frac{b\cdot c}{\|b\|\|c\|}
=\frac{10}{2\sqrt6\cdot\sqrt{13}}
=\frac{10}{2\sqrt{78}}
=\frac5{\sqrt{78}}
$$

Therefore,

$$
\theta_{bc}=\arccos\left(\frac5{\sqrt{78}}\right)\approx55.52^\circ
$$

### 3. Order the pairs by increasing angle

The angles between vectors are in the range from $0^\circ$ to $180^\circ$. On this range, a larger cosine means a smaller angle.

For $(a,b)$, the cosine is $1$, so the angle is $0^\circ$.

For both $(a,c)$ and $(b,c)$, the cosine is $\frac5{\sqrt{78}}$, so these two angles are equal and larger than $0^\circ$.

Thus, the increasing-angle order is

$$
(a,b)\;<\;(a,c)=(b,c)
$$

The last two pairs are tied.

### 4. Explain why a and b have cosine 1

I notice that

$$
b=(2,4,2)=2(1,2,1)=2a
$$

Multiplying a vector by a positive number changes its length but does not change its direction. Therefore, $a$ and $b$ point in exactly the same direction.

Their angle is $0^\circ$, and $\cos0^\circ=1$, even though $\|b\|=2\|a\|$.

## Verification

I check the dot product for $(a,b)$ using the relation $b=2a$:

$$
a\cdot b=a\cdot(2a)=2(a\cdot a)=2\cdot6=12
$$

This matches the earlier calculation, and

$$
\frac{a\cdot b}{\|a\|\|b\|}=\frac{12}{\sqrt6\cdot2\sqrt6}=1
$$

For the other two pairs, the cosine values match because $b=2a$:

$$
\frac{b\cdot c}{\|b\|\|c\|}
=\frac{2(a\cdot c)}{2\|a\|\|c\|}
=\frac{a\cdot c}{\|a\|\|c\|}
=\frac5{\sqrt{78}}
$$

So the final order is confirmed: $(a,b)$ has the smallest angle, while $(a,c)$ and $(b,c)$ have equal larger angles.
