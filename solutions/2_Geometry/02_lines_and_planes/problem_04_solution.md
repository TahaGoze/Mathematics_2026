# Exercise 4 - Plane Through Three Points

## Question

Find the equation of the plane passing through the three points

$$
A=(1,0,0),\qquad B=(0,1,0),\qquad C=(0,0,1)
$$

First, construct two vectors lying in the plane and use their cross product to find a normal vector. Then check that all three points satisfy the plane equation.

## Solution

### 1. Construct two vectors in the plane

I start at point $A$ and form the vectors from $A$ to $B$ and from $A$ to $C$.

$$
\overrightarrow{AB}=B-A=(0-1,\;1-0,\;0-0)
$$

Thus,

$$
\overrightarrow{AB}=(-1,1,0)
$$

Similarly,

$$
\overrightarrow{AC}=C-A=(0-1,\;0-0,\;1-0)
$$

So,

$$
\overrightarrow{AC}=(-1,0,1)
$$

Both vectors lie in the plane because they connect two points on it.

### 2. Find a normal vector using the cross product

The cross product of two nonparallel vectors is perpendicular to both, so it can be used as a normal vector to the plane.

For $u=(u_1,u_2,u_3)$ and $v=(v_1,v_2,v_3)$, the cross-product formula is

$$
u\times v=(u_2v_3-u_3v_2,\;u_3v_1-u_1v_3,\;u_1v_2-u_2v_1)
$$

Using the vectors from part 1:

$$
n=\overrightarrow{AB}\times\overrightarrow{AC}
$$

$$
n=(1\cdot1-0\cdot0,\;0\cdot(-1)-(-1)\cdot1,\;(-1)\cdot0-1\cdot(-1))
$$

Calculating each coordinate gives

$$
n=(1,1,1)
$$

This normal vector is nonzero, so the two side vectors are not parallel and determine a plane.

### 3. Find the plane equation

A plane through $A=(x_0,y_0,z_0)$ with normal vector $n=(a,b,c)$ has the point-normal equation

$$
a(x-x_0)+b(y-y_0)+c(z-z_0)=0
$$

I substitute $A=(1,0,0)$ and $n=(1,1,1)$:

$$
1(x-1)+1(y-0)+1(z-0)=0
$$

Simplifying:

$$
x-1+y+z=0
$$

Therefore, the equation of the plane is

$$
x+y+z-1=0
$$

The equivalent form is $x+y+z=1$.

## Verification

### 1. Check all three points

**Point A:** Substitute $A=(1,0,0)$.

$$
1+0+0-1=0
$$

**Point B:** Substitute $B=(0,1,0)$.

$$
0+1+0-1=0
$$

**Point C:** Substitute $C=(0,0,1)$.

$$
0+0+1-1=0
$$

All three points satisfy the plane equation.

### 2. Check that n is perpendicular to both in-plane vectors

I check the dot product with $\overrightarrow{AB}=(-1,1,0)$:

$$
n\cdot\overrightarrow{AB}=(1,1,1)\cdot(-1,1,0)
$$

$$
n\cdot\overrightarrow{AB}=-1+1+0=0
$$

Next, I check the dot product with $\overrightarrow{AC}=(-1,0,1)$:

$$
n\cdot\overrightarrow{AC}=(1,1,1)\cdot(-1,0,1)
$$

$$
n\cdot\overrightarrow{AC}=-1+0+1=0
$$

Both dot products are zero, confirming that $n=(1,1,1)$ is a normal vector to the plane.

**Final result:** The required plane is $x+y+z-1=0$.
