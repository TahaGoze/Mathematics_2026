# Exercise 13 - Intersection of a Sphere and a Plane

## Question

A sphere is given by

$$
x^2+y^2+z^2=25
$$

Find the intersection of this sphere with the plane $z=3$. Give the equation of the intersection curve and its radius. Then describe the different possible intersections with a horizontal plane $z=c$, depending on the value of $c$.

## Solution

### 1. Identify the sphere

The standard equation for a sphere centered at the origin is

$$
x^2+y^2+z^2=R^2
$$

In our equation, $R^2=25$, so the center is $O=(0,0,0)$ and the radius is

$$
R=\sqrt{25}=5
$$

### 2. Intersect the sphere with the plane z = 3

All points of the intersection must satisfy both the sphere equation and the plane equation.

Since $z=3$, I substitute this into the sphere equation:

$$
x^2+y^2+3^2=25
$$

Simplifying:

$$
x^2+y^2+9=25
$$

Therefore,

$$
x^2+y^2=16
$$

This is a circle of radius

$$
r=\sqrt{16}=4
$$

The circle lies in the plane $z=3$, so its center in three-dimensional coordinates is $(0,0,3)$.

The full intersection can be written as

$$
x^2+y^2=16,\qquad z=3
$$

Notice that the center of this circle is not the center of the sphere. It is the point where the plane meets the vertical line through the sphere's center.

### 3. Replace z = 3 with a general height z = c

For a plane at height $z=c$, I substitute $c$ into the sphere equation:

$$
x^2+y^2+c^2=25
$$

Rearranging gives

$$
x^2+y^2=25-c^2
$$

Since the left side is a sum of two squares, it cannot be negative for real $x$ and $y$. This gives three cases.

**Case 1: $|c|<5$**

In this case, $25-c^2>0$. The plane cuts the sphere in a circle with center $(0,0,c)$ and radius

$$
r(c)=\sqrt{25-c^2}
$$

The radius is largest at $c=0$, where $r(0)=5$. As $|c|$ increases toward $5$, the radius gets smaller.

**Case 2: $|c|=5$**

Then $25-c^2=0$, so

$$
x^2+y^2=0
$$

This is possible only when $x=0$ and $y=0$. The intersection is exactly one point: $(0,0,5)$ for $c=5$, or $(0,0,-5)$ for $c=-5$.

The horizontal plane is tangent to the sphere at that point.

**Case 3: $|c|>5$**

Here $25-c^2<0$. A sum of two real squares cannot be negative, so there is no intersection.

### 4. Compare a few heights

| Height $c$ | Intersection | Radius |
| --- | --- | --- |
| $0$ | Circle | $5$ |
| $3$ | Circle | $4$ |
| $4$ | Circle | $3$ |
| $5$ | One point (tangent) | $0$ |
| $-5$ | One point (tangent) | $0$ |
| $6$ | No real intersection | Not defined |

The same radius is obtained for $c$ and $-c$ because the formula contains $c^2$.

## Verification

### 1. Check points on the intersection at z = 3

For the point $P=(4,0,3)$:

$$
4^2+0^2+3^2=16+9=25
$$

For the point $Q=(0,-4,3)$:

$$
0^2+(-4)^2+3^2=16+9=25
$$

Both points are on the sphere and have $z=3$. Their distance from the circle center $(0,0,3)$ is $4$, so they also confirm the intersection radius.

### 2. Check the general radius formula

At $c=4$, the formula predicts

$$
r(4)=\sqrt{25-4^2}=\sqrt9=3
$$

The point $(3,0,4)$ satisfies the sphere equation:

$$
3^2+0^2+4^2=9+16=25
$$

At $c=5$, the point $(0,0,5)$ satisfies

$$
0^2+0^2+5^2=25
$$

At $c=6$, the section equation becomes

$$
x^2+y^2=25-36=-11
$$

This has no real solution, as predicted.

**Final answer:** The sphere and the plane $z=3$ intersect in the circle $x^2+y^2=16$, $z=3$, with center $(0,0,3)$ and radius $4$. More generally, for $|c|<5$ the intersection at $z=c$ is a circle of radius $\sqrt{25-c^2}$; for $|c|=5$ it is one tangent point; and for $|c|>5$ there is no intersection.
