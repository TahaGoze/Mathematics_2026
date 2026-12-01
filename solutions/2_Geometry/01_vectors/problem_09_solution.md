# Exercise 9 - Cross Product as a Perpendicular Direction

## Question

For the vectors $u=(1,2,0)$ and $v=(0,1,3)$:

1. Compute the cross product $u\times v$.
2. Use dot products to verify that the cross product is perpendicular to both $u$ and $v$.
3. Compute $v\times u$.
4. Compare the two cross products and explain the geometric result.

## Solution

### 1. Calculate the cross product

For three-dimensional vectors $a=(a_1,a_2,a_3)$ and $b=(b_1,b_2,b_3)$, I use the coordinate formula

$$
a\times b=(a_2b_3-a_3b_2,\;a_3b_1-a_1b_3,\;a_1b_2-a_2b_1)
$$

Substituting $u=(1,2,0)$ and $v=(0,1,3)$:

$$
u\times v=(2\cdot3-0\cdot1,\;0\cdot0-1\cdot3,\;1\cdot1-2\cdot0)
$$

Simplifying the three coordinates gives

$$
u\times v=(6,-3,1)
$$

### 2. Verify perpendicularity using dot products

A nonzero vector is perpendicular to another nonzero vector when their dot product equals zero.

First, check the dot product with $u$:

$$
(u\times v)\cdot u=(6,-3,1)\cdot(1,2,0)
$$

$$
(u\times v)\cdot u=6\cdot1+(-3)\cdot2+1\cdot0=6-6=0
$$

Next, check the dot product with $v$:

$$
(u\times v)\cdot v=(6,-3,1)\cdot(0,1,3)
$$

$$
(u\times v)\cdot v=6\cdot0+(-3)\cdot1+1\cdot3=-3+3=0
$$

Both results are zero, so $u\times v$ is perpendicular to both $u$ and $v$.

### 3. Calculate the cross product in reverse order

I reverse the order in the coordinate formula:

$$
v\times u=(1\cdot0-3\cdot2,\;3\cdot1-0\cdot0,\;0\cdot2-1\cdot1)
$$

Thus,

$$
v\times u=(-6,3,-1)
$$

### 4. Compare the results

The cross products are

$$
u\times v=(6,-3,1)
$$

$$
v\times u=(-6,3,-1)
$$

Every coordinate changes sign when the order is reversed. Therefore,

$$
v\times u=-(u\times v)
$$

The cross product is anti-commutative: reversing the input order reverses the output direction.

Geometrically, both cross products are perpendicular to the plane spanned by $u$ and $v$. They have the same length, but point in opposite directions, consistent with the right-hand rule.

## Verification

The required perpendicularity checks give

$$
(6,-3,1)\cdot(1,2,0)=0
$$

$$
(6,-3,1)\cdot(0,1,3)=0
$$

To check the effect of reversing the order, I compare the lengths:

$$
\|u\times v\|=\sqrt{6^2+(-3)^2+1^2}=\sqrt{46}
$$

$$
\|v\times u\|=\sqrt{(-6)^2+3^2+(-1)^2}=\sqrt{46}
$$

Finally, their sum is the zero vector:

$$
(u\times v)+(v\times u)=(6,-3,1)+(-6,3,-1)=(0,0,0)
$$

Both cross products have equal length and opposite direction, and the original cross product is perpendicular to both $u$ and $v$. All requested properties are verified.
