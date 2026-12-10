# Exercise 12 - Intersection Line of Two Planes

## Question

Find a parametric equation for the line where these two planes intersect:

$$
\Pi_1:x+y+z=3
$$

$$
\Pi_2:x-y+z=1
$$

Find the line's direction vector in two ways: first by solving the system of equations, and then by taking the cross product of the planes' normal vectors. Compare the two results.

## Solution

### 1. Find the intersection by solving the system

A point on the intersection line must satisfy both plane equations:

$$
\begin{cases}
x+y+z=3, \\
x-y+z=1. \\
\end{cases}
$$

I subtract the second equation from the first to eliminate $x$ and $z$:

$$
(x+y+z)-(x-y+z)=3-1
$$

The result is

$$
2y=2
$$

Therefore,

$$
y=1
$$

Next, I put $y=1$ into the first plane equation:

$$
x+1+z=3
$$

So,

$$
x+z=2
$$

I can choose $z=t$ as a free parameter because this equation has two variables. Then

$$
x=2-t,\qquad y=1,\qquad z=t
$$

This gives the parametric equation

$$
(x,y,z)=(2-t,1,t)
$$

Writing it as a point plus a direction vector:

$$
L:(x,y,z)=(2,1,0)+t(-1,0,1)
$$

So the direction vector obtained from the system is

$$
v=(-1,0,1)
$$

### 2. Find the direction from a cross product

For a plane $ax+by+cz=d$, the normal vector is $(a,b,c)$.

The normal vectors of the two planes are

$$
n_1=(1,1,1),\qquad n_2=(1,-1,1)
$$

A direction that lies in both planes must be perpendicular to both normal vectors. Therefore, their cross product gives a direction along the intersection line.

Using the cross product formula:

$$
n_1\times n_2=(1\cdot1-1\cdot(-1),\;1\cdot1-1\cdot1,\;1\cdot(-1)-1\cdot1)
$$

Simplifying each coordinate:

$$
n_1\times n_2=(2,0,-2)
$$

This is a nonzero vector, so the two normal vectors are not parallel, and the planes intersect along a line.

### 3. Compare the direction vectors

From the system, the line's direction vector is $v=(-1,0,1)$.

From the cross product, the direction vector is $(2,0,-2)$.

These vectors are scalar multiples:

$$
(2,0,-2)=-2(-1,0,1)
$$

Multiplying a direction vector by a nonzero number does not change the direction of the line, so both methods give the same intersection line.

## Verification

### 1. Check that every point on the line belongs to both planes

The parametric equation gives

$$
\begin{cases}
x=2-t, \\
y=1, \\
z=t. \\
\end{cases}
$$

For the first plane:

$$
x+y+z=(2-t)+1+t=3
$$

For the second plane:

$$
x-y+z=(2-t)-1+t=1
$$

Both equations hold for every real value of $t$. This confirms that the entire line lies in both planes.

### 2. Check that the direction is perpendicular to both normals

For the direction vector $v=(-1,0,1)$:

$$
n_1\cdot v=(1,1,1)\cdot(-1,0,1)=-1+0+1=0
$$

$$
n_2\cdot v=(1,-1,1)\cdot(-1,0,1)=-1+0+1=0
$$

Both dot products are zero, as required for a direction lying in both planes.

**Final answer:** The intersection line is

$$
L:(x,y,z)=(2,1,0)+t(-1,0,1)
$$

The direction from the cross product is $(2,0,-2)$, which is $-2$ times the direction obtained from the system.
