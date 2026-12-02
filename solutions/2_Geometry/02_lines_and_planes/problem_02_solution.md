# Exercise 2 - A Line in Space

## Question

Consider the line in three-dimensional space given by

$$
L:(x,y,z)=(2,-1,3)+t(1,2,-2)
$$

1. State one point on the line and its direction vector.
2. Check whether the point $P=(4,3,-1)$ lies on the line.
3. Find the point on the line corresponding to $t=-1$.

## Solution

### 1. Find a point and the direction vector

A line written in parametric form has the structure

$$
(x,y,z)=(x_0,y_0,z_0)+t(a,b,c)
$$

Here $(x_0,y_0,z_0)$ is a point on the line, and $(a,b,c)$ is its direction vector. The parameter $t$ tells us how far to move in that direction.

For the given line, I can read these values directly:

$$
A=(2,-1,3)
$$

$$
d=(1,2,-2)
$$

The point $A$ corresponds to $t=0$.

### 2. Check whether P lies on the line

First, I write the coordinate equations of the line:

$$
\begin{cases}
x=2+t, \\
y=-1+2t, \\
z=3-2t. \\
\end{cases}
$$

To check $P=(4,3,-1)$, I need to find one value of $t$ that makes all three coordinates match.

Using the first coordinate $x=4$:

$$
4=2+t
$$

Therefore,

$$
t=2
$$

Now I check the other coordinates using the same value of $t$.

For $y$:

$$
y=-1+2\cdot2=-1+4=3
$$

For $z$:

$$
z=3-2\cdot2=3-4=-1
$$

Both coordinates agree with $P$. Therefore, **the point $P=(4,3,-1)$ lies on the line**, at $t=2$.

### 3. Find the point for t = -1

I substitute $t=-1$ into the parametric equation:

$$
(x,y,z)=(2,-1,3)+(-1)(1,2,-2)
$$

First, multiply the direction vector:

$$
(-1)(1,2,-2)=(-1,-2,2)
$$

Then add the coordinates:

$$
(x,y,z)=(2-1,-1-2,3+2)
$$

Thus, the required point is

$$
Q=(1,-3,5)
$$

## Verification

**Check that P is on the line.**

I substitute $t=2$ into the original vector equation:

$$
(2,-1,3)+2(1,2,-2)
$$

$$
=(2,-1,3)+(2,4,-4)=(4,3,-1)=P
$$

**Check the point found for t = -1.**

I substitute $t=-1$ into the original coordinate equations:

$$
\begin{cases}
x=2+(-1)=1, \\
y=-1+2(-1)=-3, \\
z=3-2(-1)=5. \\
\end{cases}
$$

This confirms $Q=(1,-3,5)$.

Both checks use the same direction vector and parametric line equation. The final answers are the point $A=(2,-1,3)$, direction vector $d=(1,2,-2)$, $P$ lies on $L$ when $t=2$, and the point for $t=-1$ is $Q=(1,-3,5)$.
