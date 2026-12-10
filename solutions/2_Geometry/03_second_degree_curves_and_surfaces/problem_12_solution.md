# Exercise 12 - Recognizing a Surface from Cross-Sections

## Question

Find a simple equation for a surface with these properties:

1. Its horizontal cross-section at $z=0$ is just one point.
2. At every height $z>0$, the horizontal cross-section is a circle, and its radius increases as $z$ increases.
3. Vertical cross-sections through the $Oz$ (or $z$) axis are parabolas.

Explain why the proposed equation has all three properties.

## Solution

### 1. Choose a possible surface

I will use the equation

$$
z=x^2+y^2
$$

This describes an **elliptic paraboloid**, or more specifically a circular paraboloid, with its vertex at the origin. It looks like a bowl opening upward.

I will check each condition to show why this equation works.

### 2. Horizontal cross-section at z = 0

Substituting $z=0$ gives

$$
0=x^2+y^2
$$

For real numbers, both squares are nonnegative. Their sum can be zero only if both are zero:

$$
x=0,\qquad y=0
$$

So the entire cross-section at $z=0$ is the single point

$$
(0,0,0)
$$

This satisfies the first condition.

### 3. Horizontal cross-sections for z > 0

At any fixed height $z=c$, where $c>0$, I substitute $c$ for $z$:

$$
c=x^2+y^2
$$

Rearranging gives

$$
x^2+y^2=c
$$

A circle centered at the origin in the horizontal plane has the equation

$$
x^2+y^2=r^2
$$

Comparing the equations:

$$
r^2=c
$$

Since the radius is nonnegative,

$$
r=\sqrt c
$$

Therefore, the section at height $z=c$ is a circle centered at $(0,0,c)$, with radius $\sqrt c$.

For example:

- At $z=1$, the radius is $1$.
- At $z=4$, the radius is $2$.
- At $z=9$, the radius is $3$.

The radius increases as $c$ increases because the square root of a positive number increases with that number. This satisfies the second condition.

For $z<0$, there are no real points because $x^2+y^2$ cannot be negative. Thus, the surface opens only upward.

### 4. Vertical cross-sections through the Oz axis

A simple vertical plane containing the $z$-axis is $y=0$. Substituting it into the surface equation gives

$$
z=x^2
$$

This is an upward-opening parabola in the $xz$-plane, with vertex at the origin.

Another such plane is $x=0$. Substituting gives

$$
z=y^2
$$

This is also an upward-opening parabola, now in the $yz$-plane.

To check that **every** vertical plane through the $z$-axis gives a parabola, I can describe a horizontal direction in that plane by an angle $\theta$. Points of the plane can be written as

$$
x=t\cos\theta,\qquad y=t\sin\theta
$$

Here $t$ is the signed distance along that horizontal direction. Substituting into the surface equation:

$$
z=t^2\cos^2\theta+t^2\sin^2\theta
$$

I factor out $t^2$:

$$
z=t^2(\cos^2\theta+\sin^2\theta)
$$

Since $\cos^2\theta+\sin^2\theta=1$, I obtain

$$
z=t^2
$$

So the curve is an upward-opening parabola in every vertical plane through the $z$-axis. This satisfies the third condition.

## Verification

I will check some actual points to make sure the horizontal and vertical sections work.

### 1. Check the point at z = 0

The origin $(0,0,0)$ satisfies the equation:

$$
0=0^2+0^2
$$

There cannot be another point at this height because both $x^2$ and $y^2$ must be zero.

### 2. Check two circular sections

At $z=1$, the predicted radius is $1$. Two points on the section are $(1,0,1)$ and $(0,1,1)$.

For $(1,0,1)$:

$$
1=1^2+0^2
$$

For $(0,1,1)$:

$$
1=0^2+1^2
$$

At $z=4$, the predicted radius is $2$. The point $(2,0,4)$ satisfies

$$
4=2^2+0^2
$$

The circle at height $4$ has a larger radius than the circle at height $1$.

### 3. Check a vertical parabola

In the plane $y=0$, the point $(3,0,9)$ satisfies

$$
9=3^2+0^2
$$

This agrees with the vertical parabola $z=x^2$.

**Final answer:** A suitable equation is $z=x^2+y^2$. The section at $z=0$ is one point, the sections at $z=c>0$ are circles of radius $\sqrt c$, and the vertical sections through the $Oz$ axis are upward-opening parabolas.
