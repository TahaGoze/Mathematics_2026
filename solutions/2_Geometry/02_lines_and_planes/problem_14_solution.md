# Exercise 14 - Contrast: Intersection and Parallelism

## Question

Two lines start from the point $P=(0,0,1)$ and have direction vectors

$$
v_1=(2,1,-1),\qquad v_2=(2,1,0)
$$

For each line, determine its position relative to the plane $z=0$. Find the intersection point for the line that crosses the plane. For the other line, explain how to recognize that it is parallel to the plane without solving an equation.

## Solution

### 1. Write both line equations

I use the parametric form of a line: a fixed point plus a parameter multiplied by a direction vector.

For the first line:

$$
L_1:(x,y,z)=(0,0,1)+t(2,1,-1)
$$

In coordinate form, this is

$$
\begin{cases}
x=2t, \\
y=t, \\
z=1-t. \\
\end{cases}
$$

For the second line, using a different parameter $s$:

$$
L_2:(x,y,z)=(0,0,1)+s(2,1,0)
$$

Its coordinate equations are

$$
\begin{cases}
x=2s, \\
y=s, \\
z=1. \\
\end{cases}
$$

### 2. Analyze the first line

The plane has equation $z=0$, so a normal vector is

$$
n=(0,0,1)
$$

I first calculate the dot product of the direction vector of $L_1$ with $n$:

$$
v_1\cdot n=(2,1,-1)\cdot(0,0,1)=-1
$$

Since the result is not zero, the direction of $L_1$ is not parallel to the plane. This means the line crosses the plane at exactly one point.

To find this point, I set the line's $z$ coordinate equal to zero:

$$
1-t=0
$$

Therefore,

$$
t=1
$$

I substitute $t=1$ into the other coordinate equations:

$$
x=2\cdot1=2,\qquad y=1,\qquad z=1-1=0
$$

The intersection point is

$$
A=(2,1,0)
$$

### 3. Analyze the second line

For $L_2$, the direction vector is $v_2=(2,1,0)$.

I check its dot product with the plane's normal vector:

$$
v_2\cdot n=(2,1,0)\cdot(0,0,1)=0
$$

This means $v_2$ is perpendicular to the normal vector and therefore parallel to the plane.

We can also recognize the parallel direction immediately: the third component of $v_2$ is zero, so moving along this line does not change $z$.

The starting point $P=(0,0,1)$ is not in the plane $z=0$, because its $z$ coordinate is $1$. Therefore, $L_2$ is not contained in the plane.

So **$L_2$ is parallel to the plane and does not intersect it**.

## Verification

### 1. Verify the intersection of L1

Substituting $t=1$ into the original vector equation gives

$$
(0,0,1)+1(2,1,-1)=(2,1,0)
$$

The resulting point satisfies the plane equation because $z=0$.

Also, the equation $1-t=0$ has only one solution, so there is exactly one intersection point.

### 2. Verify that L2 stays outside the plane

For any real parameter $s$, the second line has the form

$$
(x,y,z)=(2s,s,1)
$$

Its third coordinate is always $z=1$, while every point on the plane has $z=0$. Therefore, no value of $s$ produces a point on the plane.

This agrees with the dot-product test: $v_2\cdot n=0$ shows that the direction is parallel to the plane, while the starting point being outside the plane shows that the entire line remains outside it.

**Final answers:** $L_1$ intersects the plane $z=0$ at $A=(2,1,0)$. The line $L_2$ is parallel to the plane and has no intersection point.
