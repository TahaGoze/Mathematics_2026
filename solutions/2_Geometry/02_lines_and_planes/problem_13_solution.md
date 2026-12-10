# Exercise 13 - Closest Point on a Plane

## Question

For the point $P=(3,0,0)$ and the plane

$$
\Pi:x+2y+2z=4
$$

find the point on the plane closest to $P$. Calculate the distance from $P$ to the plane and check that the segment joining $P$ and the closest point is perpendicular to the plane.

## Solution

### 1. Find the plane's normal vector

The plane has equation $x+2y+2z=4$. The coefficients of $x$, $y$, and $z$ give a normal vector:

$$
n=(1,2,2)
$$

The shortest path from a point to a plane follows the normal direction, because this direction is perpendicular to the plane.

I will call the closest point $H$. It must lie on the line passing through $P$ in the normal direction, so I write

$$
H=P+tn=(3,0,0)+t(1,2,2)
$$

This gives the coordinates

$$
H=(3+t,2t,2t)
$$

### 2. Find where the normal line meets the plane

Because $H$ belongs to the plane, its coordinates must satisfy $x+2y+2z=4$.

I substitute the coordinates from the previous step:

$$
(3+t)+2(2t)+2(2t)=4
$$

Combining the terms:

$$
3+9t=4
$$

Subtracting $3$ and dividing by $9$ gives

$$
9t=1
$$

$$
t=\frac19
$$

Now I substitute this parameter into the coordinates of $H$:

$$
H=\left(3+\frac19,\frac29,\frac29\right)
$$

Therefore, the closest point on the plane is

$$
H=\left(\frac{28}{9},\frac29,\frac29\right)
$$

### 3. Calculate the distance

The distance between $P$ and $H$ is the length of the segment joining them.

First, the displacement vector is

$$
\overrightarrow{PH}=H-P
$$

$$
\overrightarrow{PH}=\left(\frac{28}{9}-3,\frac29-0,\frac29-0\right)
$$

$$
\overrightarrow{PH}=\left(\frac19,\frac29,\frac29\right)
$$

Using the formula for the length of a vector:

$$
d=\|\overrightarrow{PH}\|=\sqrt{\left(\frac19\right)^2+\left(\frac29\right)^2+\left(\frac29\right)^2}
$$

Simplifying:

$$
d=\sqrt{\frac{1+4+4}{81}}=\sqrt{\frac9{81}}=\frac13
$$

So the distance from $P$ to the plane is

$$
d=\frac13
$$

## Verification

### 1. Check that H is on the plane

I substitute $H$ into the given plane equation:

$$
\frac{28}{9}+2\cdot\frac29+2\cdot\frac29
$$

$$
=\frac{28+4+4}{9}=\frac{36}{9}=4
$$

The equation is satisfied, so $H$ lies in the plane.

### 2. Check that PH is perpendicular to the plane

The displacement vector is

$$
\overrightarrow{PH}=\left(\frac19,\frac29,\frac29\right)
$$

The normal vector is $n=(1,2,2)$. We can write

$$
\overrightarrow{PH}=\frac19(1,2,2)=\frac19n
$$

This shows that $\overrightarrow{PH}$ is parallel to the normal vector. Since the normal vector is perpendicular to the plane, the segment $PH$ is also perpendicular to the plane.

### 3. Check the distance with the point-to-plane formula

For a plane $ax+by+cz+d=0$, the distance from $(x_0,y_0,z_0)$ is

$$
D=\frac{|ax_0+by_0+cz_0+d|}{\sqrt{a^2+b^2+c^2}}
$$

Our plane is $x+2y+2z-4=0$. Substituting $P=(3,0,0)$:

$$
D=\frac{|3+2\cdot0+2\cdot0-4|}{\sqrt{1^2+2^2+2^2}}
$$

$$
D=\frac{|-1|}{\sqrt9}=\frac13
$$

This matches the distance calculated from the segment $PH$.

**Final answers:** The closest point is $H=(\frac{28}{9},\frac29,\frac29)$, and the distance is $\frac13$. The segment $PH$ is perpendicular to the plane because it is parallel to the normal vector.
