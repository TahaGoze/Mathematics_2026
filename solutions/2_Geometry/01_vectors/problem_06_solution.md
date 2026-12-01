# Exercise 6 - Projection and Perpendicular Component

## Question

For $u=(4,2)$ and $v=(1,1)$, find the projection of $u$ onto the direction of $v$.

Then calculate the residual vector

$$
r=u-\mathrm{proj}_v\,u
$$

Verify that $r\cdot v=0$ and explain the result geometrically.

## Solution

### 1. Find the projection of u onto v

The projection of a vector $u$ onto a nonzero vector $v$ is

$$
\mathrm{proj}_v\,u=\frac{u\cdot v}{v\cdot v}v
$$

The formula gives the component of $u$ that is parallel to $v$.

First, I calculate the dot product $u\cdot v$:

$$
u\cdot v=4\cdot1+2\cdot1=6
$$

Next, I calculate $v\cdot v$:

$$
v\cdot v=1\cdot1+1\cdot1=2
$$

Since $v\cdot v=2\neq0$, division by this value is valid.

Substituting into the projection formula:

$$
\mathrm{proj}_v\,u=\frac62(1,1)
$$

Thus,

$$
\mathrm{proj}_v\,u=3(1,1)=(3,3)
$$

### 2. Calculate the perpendicular component

The residual vector is the difference between $u$ and its projection onto $v$:

$$
r=u-\mathrm{proj}_v\,u
$$

Using the vectors already found:

$$
r=(4,2)-(3,3)
$$

Subtracting the coordinates gives

$$
r=(4-3,2-3)=(1,-1)
$$

### 3. Geometric explanation

The projection $(3,3)$ is a scalar multiple of $v=(1,1)$, so it lies along the direction of $v$.

The residual $r=(1,-1)$ is the part of $u$ that remains after the parallel component is removed. This part is perpendicular to $v$.

In this way, the original vector is split into two components: one parallel to $v$ and one perpendicular to $v$.

$$
u=\mathrm{proj}_v\,u+r
$$

## Verification

First, I verify that $r$ is perpendicular to $v$ by calculating their dot product:

$$
r\cdot v=(1,-1)\cdot(1,1)
$$

$$
r\cdot v=1\cdot1+(-1)\cdot1=1-1=0
$$

Since $r\cdot v=0$ and both vectors are nonzero, they are perpendicular.

I also check that the parallel and perpendicular components reconstruct the original vector:

$$
\mathrm{proj}_v\,u+r=(3,3)+(1,-1)
$$

$$
\mathrm{proj}_v\,u+r=(4,2)=u
$$

Both checks confirm the projection and perpendicular component are correct.
