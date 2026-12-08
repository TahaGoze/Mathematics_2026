# Exercise 6 - Angle Between Planes

## Question

Consider the two planes

$$
\Pi_1:x+y+z=1,\qquad \Pi_2:x-y=2
$$

1. Use their normal vectors to decide whether the planes are parallel.
2. If the planes are not parallel, calculate the angle between them.
3. Explain why the normal vectors are enough to find this angle.

## Solution

### 1. Find the normal vectors

A plane written in the form $ax+by+cz=d$ has a normal vector $n=(a,b,c)$, because the vector is perpendicular to every direction lying in that plane.

For the first plane, $\Pi_1:x+y+z=1$, the normal vector is

$$
n_1=(1,1,1)
$$

For the second plane, $\Pi_2:x-y=2$, the coefficient of $z$ is zero, so its normal vector is

$$
n_2=(1,-1,0)
$$

### 2. Decide whether the planes are parallel

Two planes are parallel when their nonzero normal vectors are scalar multiples of each other.

Here, $n_1$ has a third coordinate equal to $1$, while $n_2$ has a third coordinate equal to $0$. Therefore, no scalar multiple of $n_2$ can equal $n_1$.

The normal vectors are not proportional, so the two planes are **not parallel**.

### 3. Calculate the angle between the planes

The smaller angle $\theta$ between two planes can be found from the angle between their normal vectors:

$$
\cos\theta=\frac{|n_1\cdot n_2|}{\|n_1\|\|n_2\|}
$$

The absolute value gives the smaller angle between the planes, from $0^\circ$ to $90^\circ$.

First, I calculate the dot product:

$$
n_1\cdot n_2=1\cdot1+1\cdot(-1)+1\cdot0
$$

Thus,

$$
n_1\cdot n_2=1-1+0=0
$$

Next, I calculate the lengths of both normals:

$$
\|n_1\|=\sqrt{1^2+1^2+1^2}=\sqrt3
$$

$$
\|n_2\|=\sqrt{1^2+(-1)^2+0^2}=\sqrt2
$$

Substituting into the angle formula gives

$$
\cos\theta=\frac{|0|}{\sqrt3\cdot\sqrt2}=0
$$

Therefore,

$$
\theta=\arccos(0)=90^\circ=\frac{\pi}{2}
$$

The planes are perpendicular.

### 4. Explain why the normals are enough

The normal vector fixes the orientation of a plane because it is perpendicular to every direction in that plane. Changing the constant on the right side of a plane equation moves the plane without changing its orientation.

For this reason, the relative angle between two planes depends on the directions of their normal vectors, not on the planes' positions. We can calculate the angle directly from the dot product and the lengths of the normals, without finding their intersection line.

## Verification

I check that the normal vectors are nonzero and that their dot product is zero:

$$
n_1\cdot n_2=(1,1,1)\cdot(1,-1,0)=1-1+0=0
$$

Two nonzero vectors with zero dot product are perpendicular. Thus, the normal directions form a right angle, which confirms the $90^\circ$ angle between the planes.

As another check, I can use the point $P=(2,0,-1)$:

For $\Pi_1$,

$$
2+0+(-1)=1
$$

For $\Pi_2$,

$$
2-0=2
$$

The point satisfies both plane equations, so the planes have a common point. Together with their nonparallel normal vectors, this is consistent with the planes meeting at a right angle.

**Final result:** The planes are not parallel; the angle between them is $90^\circ$, or $\frac{\pi}{2}$ radians.
