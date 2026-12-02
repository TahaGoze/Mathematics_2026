# Exercise 13 - Do Four Points Lie in One Plane?

## Question

Given the points

$$
A=(0,0,0),\qquad B=(1,2,0),\qquad C=(0,1,1),\qquad D=(2,5,1)
$$

1. Construct the vectors $\overrightarrow{AB}$ and $\overrightarrow{AC}$.
2. Find $n=\overrightarrow{AB}\times\overrightarrow{AC}$.
3. Construct $\overrightarrow{AD}$ and check whether $\overrightarrow{AD}\cdot n=0$.
4. Decide whether $D$ lies in the plane determined by $A$, $B$, and $C$, and explain why the test works.

## Solution

### 1. Construct two vectors in the plane

I subtract the coordinates of the starting point $A$ from the ending points.

$$
\overrightarrow{AB}=B-A=(1-0,\;2-0,\;0-0)
$$

Therefore,

$$
\overrightarrow{AB}=(1,2,0)
$$

Similarly,

$$
\overrightarrow{AC}=C-A=(0-0,\;1-0,\;1-0)
$$

Thus,

$$
\overrightarrow{AC}=(0,1,1)
$$

### 2. Find the normal vector

The cross product of two nonparallel vectors is perpendicular to both. I use the formula

$$
u\times v=(u_2v_3-u_3v_2,\;u_3v_1-u_1v_3,\;u_1v_2-u_2v_1)
$$

For the two vectors from part 1:

$$
n=\overrightarrow{AB}\times\overrightarrow{AC}
$$

Substituting their coordinates gives

$$
n=(2\cdot1-0\cdot1,\;0\cdot0-1\cdot1,\;1\cdot1-2\cdot0)
$$

Therefore,

$$
n=(2,-1,1)
$$

Because $n$ is nonzero, $\overrightarrow{AB}$ and $\overrightarrow{AC}$ are not parallel, and they determine a plane with normal vector $n$.

### 3. Construct AD and perform the dot-product test

From $A$ to $D$:

$$
\overrightarrow{AD}=D-A=(2-0,\;5-0,\;1-0)
$$

Thus,

$$
\overrightarrow{AD}=(2,5,1)
$$

Now I calculate the dot product with the normal vector:

$$
\overrightarrow{AD}\cdot n=(2,5,1)\cdot(2,-1,1)
$$

$$
\overrightarrow{AD}\cdot n=2\cdot2+5\cdot(-1)+1\cdot1
$$

Simplifying:

$$
\overrightarrow{AD}\cdot n=4-5+1=0
$$

### 4. Decide whether D lies in the plane

The normal vector $n$ is perpendicular to the plane through $A$, $B$, and $C$.

A vector starting at $A$ lies along that plane exactly when it is perpendicular to the plane's nonzero normal vector. Since

$$
\overrightarrow{AD}\cdot n=0
$$

the vector $\overrightarrow{AD}$ lies in the plane. Therefore, the point $D$ also lies in the plane through $A$, $B$, and $C$.

The four points are **coplanar**, meaning they lie in one plane.

## Verification

First, I check that $n=(2,-1,1)$ is perpendicular to the two vectors used to build the plane:

$$
n\cdot\overrightarrow{AB}=(2,-1,1)\cdot(1,2,0)
$$

$$
n\cdot\overrightarrow{AB}=2-2+0=0
$$

$$
n\cdot\overrightarrow{AC}=(2,-1,1)\cdot(0,1,1)
$$

$$
n\cdot\overrightarrow{AC}=0-1+1=0
$$

As a second check, I express $\overrightarrow{AD}$ as a combination of the two in-plane vectors:

$$
2\overrightarrow{AB}+\overrightarrow{AC}
=2(1,2,0)+(0,1,1)
$$

$$
2\overrightarrow{AB}+\overrightarrow{AC}=(2,4,0)+(0,1,1)=(2,5,1)
$$

This equals $\overrightarrow{AD}$. So $D$ can be reached from $A$ by moving only in the two directions of the plane.

Both the dot-product test and the linear-combination check confirm that all four points lie in the same plane.
