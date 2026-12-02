# Exercise 12 - A Normal Vector to a Plane

## Question

Given the points $A=(1,0,2)$, $B=(2,1,0)$, and $C=(0,3,1)$:

1. Construct two vectors lying in the plane determined by these points.
2. Find a vector perpendicular to both of them.
3. Check perpendicularity using dot products.

## Solution

### 1. Construct two vectors in the plane

I choose the vectors from point $A$ to points $B$ and $C$.

Subtracting the coordinates of $A$ from $B$:

$$
\overrightarrow{AB}=B-A=(2-1,\;1-0,\;0-2)
$$

Thus,

$$
\overrightarrow{AB}=(1,1,-2)
$$

Similarly,

$$
\overrightarrow{AC}=C-A=(0-1,\;3-0,\;1-2)
$$

Therefore,

$$
\overrightarrow{AC}=(-1,3,-1)
$$

Both vectors lie in the plane because they connect points on that plane.

### 2. Find a perpendicular vector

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
n=(1\cdot(-1)-(-2)\cdot3,\;(-2)\cdot(-1)-1\cdot(-1),\;1\cdot3-1\cdot(-1))
$$

Calculating each coordinate:

$$
n=(-1+6,\;2+1,\;3+1)
$$

So the normal vector is

$$
n=(5,3,4)
$$

This vector is not zero, so it gives a valid direction perpendicular to the plane.

### 3. Geometric meaning

The two vectors $\overrightarrow{AB}$ and $\overrightarrow{AC}$ determine two directions in the plane. Since their cross product is perpendicular to both, $n=(5,3,4)$ is a normal vector to the plane through $A$, $B$, and $C$.

A nonzero scalar multiple of $n$, such as $(-5,-3,-4)$, would also be a normal vector, pointing in the opposite direction.

## Verification

First, I check the dot product of $n$ and $\overrightarrow{AB}$:

$$
n\cdot\overrightarrow{AB}=(5,3,4)\cdot(1,1,-2)
$$

$$
n\cdot\overrightarrow{AB}=5\cdot1+3\cdot1+4\cdot(-2)
$$

$$
n\cdot\overrightarrow{AB}=5+3-8=0
$$

Next, I check the dot product of $n$ and $\overrightarrow{AC}$:

$$
n\cdot\overrightarrow{AC}=(5,3,4)\cdot(-1,3,-1)
$$

$$
n\cdot\overrightarrow{AC}=5\cdot(-1)+3\cdot3+4\cdot(-1)
$$

$$
n\cdot\overrightarrow{AC}=-5+9-4=0
$$

Both dot products are zero. Since $n\neq(0,0,0)$, these checks confirm that $n=(5,3,4)$ is perpendicular to both in-plane vectors and is a normal vector to the plane.
