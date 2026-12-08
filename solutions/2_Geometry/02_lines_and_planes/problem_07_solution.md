# Exercise 7 - A Line Relative to a Plane

## Question

Consider the line and plane

$$
L:(x,y,z)=(1,1,0)+t(1,-1,0)
$$

$$
\Pi:x+y+z=2
$$

Determine whether the line intersects the plane at exactly one point, is parallel to it without intersecting, or lies entirely in it. Explain how the dot product between the line's direction vector and the plane's normal vector helps decide the relative position.

## Solution

### 1. Identify the point, direction vector, and normal vector

The line is written as a point plus a scalar multiple of a direction vector:

$$
L:p+tv
$$

From the given equation, I identify

$$
p=(1,1,0),\qquad v=(1,-1,0)
$$

The plane has equation $x+y+z=2$. The coefficients of $x$, $y$, and $z$ give its normal vector:

$$
n=(1,1,1)
$$

### 2. Check the direction using the dot product

I calculate the dot product of the line direction and plane normal:

$$
v\cdot n=(1,-1,0)\cdot(1,1,1)
$$

$$
v\cdot n=1\cdot1+(-1)\cdot1+0\cdot1=1-1+0=0
$$

Since the dot product is zero, the direction vector $v$ is perpendicular to $n$. Therefore, the line's direction is parallel to the plane.

This does not yet tell me whether the line is outside the plane or lies inside it. I need to check a point on the line.

### 3. Check whether the point p lies in the plane

I substitute $p=(1,1,0)$ into the plane equation:

$$
x+y+z=1+1+0=2
$$

The result matches the right side of the equation, so $p$ lies in the plane.

Because the line has a direction parallel to the plane and also passes through a point in the plane, **the entire line lies in the plane**.

### 4. Explain the three possible cases

For a line $p+tv$ and a plane $n\cdot x=d$, the dot product $n\cdot v$ describes how the line moves relative to the normal direction.

- If $n\cdot v\neq0$, the line intersects the plane at exactly one point.
- If $n\cdot v=0$ but $n\cdot p\neq d$, the line is parallel to the plane and has no points in common with it.
- If $n\cdot v=0$ and $n\cdot p=d$, the line lies entirely in the plane.

In this problem,

$$
n\cdot v=0,\qquad n\cdot p=2=d
$$

So the third case applies.

## Verification

I verify the conclusion by substituting the line's parametric coordinates directly into the plane equation.

From the line equation,

$$
\begin{cases}
x=1+t, \\
y=1-t, \\
z=0. \\
\end{cases}
$$

The left side of the plane equation becomes

$$
x+y+z=(1+t)+(1-t)+0
$$

The terms with $t$ cancel:

$$
x+y+z=2
$$

This equality holds for **every real value of $t$**, not just one value. Therefore, every point on $L$ satisfies the plane equation.

As an additional example, for $t=2$ the line contains the point

$$
(1+2,1-2,0)=(3,-1,0)
$$

Checking this point in the plane equation gives

$$
3+(-1)+0=2
$$

Both the dot-product test and the direct substitution confirm the answer: **the line $L$ lies entirely in the plane $\Pi$**.
