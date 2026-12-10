# Exercise 15 - Complete Classification of a Line Relative to a Plane

## Question

Consider a line and a plane in the general forms

$$
L:x=p+tv,\qquad \Pi:n\cdot x=d
$$

State the conditions for each of the three possible positions:

1. The line intersects the plane at exactly one point.
2. The line is parallel to the plane and has no points in common with it.
3. The whole line is contained in the plane.

Give a simple numerical example for each case.

## Solution

### 1. Find the general test

Here $p$ is a fixed point on the line, $v$ is its nonzero direction vector, $t$ is a real parameter, and $n$ is a nonzero normal vector of the plane.

To check when the line meets the plane, I substitute $x=p+tv$ into $n\cdot x=d$:

$$
n\cdot(p+tv)=d
$$

Using the distributive property of the dot product gives

$$
n\cdot p+t(n\cdot v)=d
$$

Rearranging:

$$
t(n\cdot v)=d-n\cdot p
$$

The number $n\cdot v$ decides which situation occurs.

### 2. Case 1: Exactly one intersection point

**Condition:**

$$
n\cdot v\neq0
$$

The equation for $t$ has one solution because we can divide by the nonzero number $n\cdot v$:

$$
t=\frac{d-n\cdot p}{n\cdot v}
$$

So the line crosses the plane at exactly one point.

**Numerical example**

Take the plane $z=0$ and the line

$$
L_1:(x,y,z)=(0,0,1)+t(1,0,-1)
$$

For this plane, $n=(0,0,1)$ and $d=0$. The line has direction vector $v=(1,0,-1)$, so

$$
n\cdot v=(0,0,1)\cdot(1,0,-1)=-1\neq0
$$

The line's $z$ coordinate is $1-t$. Setting $z=0$:

$$
1-t=0
$$

This gives $t=1$. The intersection point is

$$
(0,0,1)+1(1,0,-1)=(1,0,0)
$$

### 3. Case 2: Parallel with no common points

**Conditions:**

$$
n\cdot v=0,\qquad n\cdot p\neq d
$$

The dot product $n\cdot v=0$ means that the direction vector is parallel to the plane. Since $p$ does not satisfy the plane equation, the line stays outside the plane and there is no intersection.

**Numerical example**

Again take the plane $z=0$, but use

$$
L_2:(x,y,z)=(0,0,1)+t(1,2,0)
$$

Here $p=(0,0,1)$ and $v=(1,2,0)$. We get

$$
n\cdot v=(0,0,1)\cdot(1,2,0)=0
$$

But the starting point is not on the plane:

$$
n\cdot p=(0,0,1)\cdot(0,0,1)=1\neq0=d
$$

The $z$ coordinate is always $1$, so $L_2$ never reaches the plane $z=0$.

### 4. Case 3: Line contained in the plane

**Conditions:**

$$
n\cdot v=0,\qquad n\cdot p=d
$$

The direction vector is parallel to the plane, and the starting point is already on it. Therefore, all points $p+tv$ remain in the plane.

**Numerical example**

Take the plane $z=0$ and the line

$$
L_3:(x,y,z)=(1,2,0)+t(1,-1,0)
$$

Its direction vector is $v=(1,-1,0)$ and its starting point is $p=(1,2,0)$. Their dot products with the normal are

$$
n\cdot v=(0,0,1)\cdot(1,-1,0)=0
$$

$$
n\cdot p=(0,0,1)\cdot(1,2,0)=0=d
$$

So the complete line is inside the plane.

## Verification

I can verify the three cases by substituting the coordinates of each line into the plane equation $z=0$.

**Case 1:** For $L_1$, the $z$ coordinate is $1-t$. It equals zero only when $t=1$, so there is exactly one intersection point, $(1,0,0)$.

**Case 2:** For $L_2$, the $z$ coordinate is always $1$. It never equals zero, so there is no point of intersection.

**Case 3:** For $L_3$, the $z$ coordinate is always $0$. Every point on this line lies in the plane.

These examples confirm that the three general conditions give three different results.

**Final classification:**

- **One intersection:** $n\cdot v\neq0$.
- **Parallel, no intersection:** $n\cdot v=0$ and $n\cdot p\neq d$.
- **Contained in the plane:** $n\cdot v=0$ and $n\cdot p=d$.
