# Exercise 10 - Triangle Area from Vectors

## Question

The points $A=(0,0,0)$, $B=(2,1,0)$, and $C=(1,3,2)$ form a triangle.

Construct $\overrightarrow{AB}$ and $\overrightarrow{AC}$. Use their cross product to find the area of the parallelogram formed by these vectors and then the area of triangle $ABC$. Explain why the triangle area includes a factor of $\frac12$.

## Solution

### 1. Construct the two side vectors

A vector from point $A$ to point $B$ is found by subtracting the coordinates of $A$ from those of $B$:

$$
\overrightarrow{AB}=B-A=(2-0,\;1-0,\;0-0)
$$

Therefore,

$$
\overrightarrow{AB}=(2,1,0)
$$

Similarly, the vector from $A$ to $C$ is

$$
\overrightarrow{AC}=C-A=(1-0,\;3-0,\;2-0)
$$

Thus,

$$
\overrightarrow{AC}=(1,3,2)
$$

### 2. Calculate the cross product

For three-dimensional vectors $u=(u_1,u_2,u_3)$ and $v=(v_1,v_2,v_3)$, I use

$$
u\times v=(u_2v_3-u_3v_2,\;u_3v_1-u_1v_3,\;u_1v_2-u_2v_1)
$$

Substituting $\overrightarrow{AB}=(2,1,0)$ and $\overrightarrow{AC}=(1,3,2)$:

$$
\overrightarrow{AB}\times\overrightarrow{AC}
=(1\cdot2-0\cdot3,\;0\cdot1-2\cdot2,\;2\cdot3-1\cdot1)
$$

Calculating each coordinate gives

$$
\overrightarrow{AB}\times\overrightarrow{AC}=(2,-4,5)
$$

### 3. Find the parallelogram area

The magnitude of the cross product equals the area of the parallelogram spanned by the two side vectors.

$$
S_{\mathrm{parallelogram}}=
\|\overrightarrow{AB}\times\overrightarrow{AC}\|
$$

I calculate the magnitude of $(2,-4,5)$:

$$
\|\overrightarrow{AB}\times\overrightarrow{AC}\|
=\sqrt{2^2+(-4)^2+5^2}
$$

$$
\|\overrightarrow{AB}\times\overrightarrow{AC}\|
=\sqrt{4+16+25}=\sqrt{45}=3\sqrt5
$$

Therefore, the parallelogram area is

$$
S_{\mathrm{parallelogram}}=3\sqrt5
$$

### 4. Find the triangle area

The triangle formed by $A$, $B$, and $C$ occupies half of the parallelogram with adjacent sides $\overrightarrow{AB}$ and $\overrightarrow{AC}$.

Therefore,

$$
S_{\mathrm{triangle}}=\frac12 S_{\mathrm{parallelogram}}
$$

Substituting the parallelogram area gives

$$
S_{\mathrm{triangle}}=\frac12\cdot3\sqrt5=\frac{3\sqrt5}{2}
$$

The factor $\frac12$ appears because a diagonal of a parallelogram divides it into two congruent triangles. The triangle with vertices $A$, $B$, and $C$ is one of those two halves.

## Verification

First, I verify that the cross product $(2,-4,5)$ is perpendicular to both side vectors.

For $\overrightarrow{AB}$:

$$
(2,-4,5)\cdot(2,1,0)=2\cdot2+(-4)\cdot1+5\cdot0=4-4=0
$$

For $\overrightarrow{AC}$:

$$
(2,-4,5)\cdot(1,3,2)=2\cdot1+(-4)\cdot3+5\cdot2=2-12+10=0
$$

Both dot products are zero, as required for a cross product.

As an independent area check, I use the identity

$$
\|u\times v\|^2=\|u\|^2\|v\|^2-(u\cdot v)^2
$$

The two squared lengths and dot product are

$$
\|\overrightarrow{AB}\|^2=2^2+1^2+0^2=5
$$

$$
\|\overrightarrow{AC}\|^2=1^2+3^2+2^2=14
$$

$$
\overrightarrow{AB}\cdot\overrightarrow{AC}
=2\cdot1+1\cdot3+0\cdot2=5
$$

Applying the identity:

$$
\|\overrightarrow{AB}\times\overrightarrow{AC}\|^2
=5\cdot14-5^2=70-25=45
$$

This confirms the magnitude $\sqrt{45}=3\sqrt5$, so the parallelogram area is $3\sqrt5$ and the triangle area is $\frac{3\sqrt5}{2}$.
