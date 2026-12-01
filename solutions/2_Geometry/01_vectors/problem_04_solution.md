# Exercise 4 - Dot Product and Perpendicularity

## Question

For the vectors $u=(1,2,-1)$ and $v=(2,-1,3)$:

1. Compute the dot product $u\cdot v$.
2. Determine whether $u$ and $v$ are perpendicular.
3. Find the value of $a$ for which $w=(2,-1,a)$ is perpendicular to $u$.
4. Check the result.

## Solution

### 1. Calculate the dot product

For two vectors in three dimensions, the dot product is the sum of the products of corresponding coordinates.

Using $u=(1,2,-1)$ and $v=(2,-1,3)$:

$$
u\cdot v=1\cdot2+2\cdot(-1)+(-1)\cdot3
$$

Calculating each term gives

$$
u\cdot v=2-2-3=-3
$$

### 2. Test perpendicularity

Two nonzero vectors are perpendicular if and only if their dot product equals zero.

Here $u\cdot v=-3$, which is not zero. Therefore, $u$ and $v$ are **not perpendicular**.

### 3. Find a so that w is perpendicular to u

The vector is $w=(2,-1,a)$. To make $w$ perpendicular to $u$, the condition is

$$
u\cdot w=0
$$

I substitute the coordinates:

$$
1\cdot2+2\cdot(-1)+(-1)\cdot a=0
$$

Simplifying:

$$
2-2-a=0
$$

Thus,

$$
-a=0,\qquad a=0
$$

The required vector is

$$
w=(2,-1,0)
$$

## Verification

I check the dot product of $u=(1,2,-1)$ and the constructed vector $w=(2,-1,0)$:

$$
u\cdot w=1\cdot2+2\cdot(-1)+(-1)\cdot0
$$

Therefore,

$$
u\cdot w=2-2+0=0
$$

The dot product is zero, so $w$ is perpendicular to $u$, as required.

For comparison, the original vectors gave $u\cdot v=-3\neq0$, which confirms that $u$ and $v$ are not perpendicular.

The final answers are $u\cdot v=-3$ and $a=0$.
