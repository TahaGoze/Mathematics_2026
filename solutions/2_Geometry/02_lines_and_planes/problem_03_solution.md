# Exercise 3 - Plane Through a Point with a Given Normal Vector

## Question

Find the equation of the plane that passes through $P=(1,-2,3)$ and is perpendicular to the normal vector $n=(2,1,-1)$.

Check the equation by substituting $P$, and explain the role of the normal vector.

## Solution

### 1. Use the point-normal form

A plane through a point $P=(x_0,y_0,z_0)$ with normal vector $n=(a,b,c)$ has the equation

$$
a(x-x_0)+b(y-y_0)+c(z-z_0)=0
$$

This formula works because the vector from $P$ to any other point $(x,y,z)$ in the plane must be perpendicular to its normal vector. Perpendicular vectors have a dot product of zero.

For this question, I use

$$
P=(1,-2,3),\qquad n=(2,1,-1)
$$

Substituting the coordinates into the point-normal equation gives

$$
2(x-1)+1(y-(-2))+(-1)(z-3)=0
$$

I simplify the signs:

$$
2(x-1)+(y+2)-(z-3)=0
$$

Expanding the brackets:

$$
2x-2+y+2-z+3=0
$$

Combining the constant terms:

$$
2x+y-z+3=0
$$

So the plane equation is

$$
2x+y-z+3=0
$$

### 2. Explain the normal vector

The normal vector $n=(2,1,-1)$ is perpendicular to every direction lying in the plane.

In a plane equation $ax+by+cz+d=0$, the coefficients of $x$, $y$, and $z$ form a normal vector $(a,b,c)$.

For the equation I found, the coefficients are $2$, $1$, and $-1$. Therefore, its normal vector is exactly the given vector $n=(2,1,-1)$.

The normal vector controls the orientation of the plane. The point $P$ determines where this plane is located in space.

## Verification

### 1. Check that the plane contains P

I substitute $x=1$, $y=-2$, and $z=3$ into the equation:

$$
2(1)+(-2)-3+3=0
$$

Simplifying:

$$
2-2-3+3=0
$$

The result is $0=0$, so $P=(1,-2,3)$ lies in the plane.

### 2. Check the normal direction

As an additional check, I choose the point $Q=(0,0,3)$.

Substituting $Q$ into the plane equation gives

$$
2(0)+0-3+3=0
$$

Therefore, $Q$ also lies in the plane.

The vector from $P$ to $Q$ is

$$
\overrightarrow{PQ}=Q-P=(-1,2,0)
$$

I check its dot product with the given normal vector:

$$
\overrightarrow{PQ}\cdot n=(-1,2,0)\cdot(2,1,-1)
$$

$$
\overrightarrow{PQ}\cdot n=(-1)\cdot2+2\cdot1+0\cdot(-1)=-2+2=0
$$

This confirms that a direction lying in the plane is perpendicular to $n$.

**Final result:** The required plane is $2x+y-z+3=0$, with normal vector $n=(2,1,-1)$.
