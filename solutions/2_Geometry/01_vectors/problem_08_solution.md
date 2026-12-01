# Exercise 8 - Linear Combination and Checking the Result

## Question

Determine whether the vector $w=(5,1)$ can be written as

$$
w=au+bv
$$

where $u=(1,1)$ and $v=(2,-1)$.

If such coefficients exist, find $a$ and $b$, reconstruct $w$ using them, and explain the geometric meaning of the result.

## Solution

### 1. Set up the linear combination

I write the expression with the given vectors:

$$
(5,1)=a(1,1)+b(2,-1)
$$

Scalar multiplication and vector addition are carried out coordinate by coordinate:

$$
a(1,1)+b(2,-1)=(a,a)+(2b,-b)
$$

Therefore,

$$
(a+2b,a-b)=(5,1)
$$

Equating corresponding coordinates gives the system

$$
\begin{cases}
a+2b=5, \\
a-b=1. \\
\end{cases}
$$

### 2. Solve for a and b

I subtract the second equation from the first to eliminate $a$:

$$
(a+2b)-(a-b)=5-1
$$

Simplifying yields

$$
3b=4
$$

Thus,

$$
b=\frac43
$$

From $a-b=1$, I substitute $b=\frac43$:

$$
a-\frac43=1
$$

Therefore,

$$
a=1+\frac43=\frac73
$$

Both coefficients exist, so $w$ can be expressed as a linear combination of $u$ and $v$:

$$
w=\frac73u+\frac43v
$$

### 3. Geometric meaning

The coefficients $a$ and $b$ describe how far to move along the directed vectors $u$ and $v$ to obtain the displacement $w$.

The directions of $u=(1,1)$ and $v=(2,-1)$ are not parallel: neither vector is a scalar multiple of the other. In two dimensions, two nonparallel vectors span the whole plane, so every vector in the plane can be expressed as their linear combination.

This representation is unique because $u$ and $v$ are linearly independent. In particular, the coefficients $\frac73$ and $\frac43$ are the unique amounts of these two directions needed to produce $w=(5,1)$.

## Verification

I reconstruct $w$ using the calculated coefficients:

$$
\frac73u=\frac73(1,1)=\left(\frac73,\frac73\right)
$$

$$
\frac43v=\frac43(2,-1)=\left(\frac83,-\frac43\right)
$$

Adding these vectors:

$$
\frac73u+\frac43v=
\left(\frac73+\frac83,\frac73-\frac43\right)
$$

This simplifies to

$$
\frac73u+\frac43v=\left(\frac{15}{3},\frac33\right)=(5,1)=w
$$

Both coordinates match the given vector.

As an additional check that the representation is unique, the coefficient matrix of the two vector directions is

$$
A=
\begin{pmatrix}
1 & 2 \\
1 & -1 \\
\end{pmatrix}
$$

Its determinant is

$$
\det A=1\cdot(-1)-2\cdot1=-3\neq0
$$

The nonzero determinant confirms that the two vectors are linearly independent and the coefficients are uniquely determined.
