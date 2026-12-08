# Exercise 8 - Intersection Point of a Line and a Plane

## Question

Find the intersection point of the line

$$
L:(x,y,z)=(1,0,2)+t(1,2,-1)
$$

and the plane

$$
\Pi:x+y+z=4
$$

Check the result by substituting the point into both the line equation and the plane equation.

## Solution

### 1. Write the line in coordinate form

The parametric equation gives a point on the line for each real value of $t$.

$$
\begin{cases}
x=1+t, \\
y=2t, \\
z=2-t. \\
\end{cases}
$$

### 2. Substitute the line into the plane equation

A point of intersection must satisfy both equations. I substitute the coordinates from the line into $x+y+z=4$:

$$
(1+t)+2t+(2-t)=4
$$

I combine the constant and parameter terms:

$$
3+2t=4
$$

Subtracting $3$ from both sides:

$$
2t=1
$$

Therefore,

$$
t=\frac12
$$

### 3. Find the intersection point

I substitute $t=\frac12$ into the line's coordinate equations.

For the first coordinate:

$$
x=1+\frac12=\frac32
$$

For the second coordinate:

$$
y=2\cdot\frac12=1
$$

For the third coordinate:

$$
z=2-\frac12=\frac32
$$

Thus, the intersection point is

$$
P=\left(\frac32,1,\frac32\right)
$$

### 4. Explain why the intersection is unique

The line's direction vector is $v=(1,2,-1)$, and the plane's normal vector is $n=(1,1,1)$.

Their dot product is

$$
v\cdot n=1\cdot1+2\cdot1+(-1)\cdot1=2
$$

Because $v\cdot n\neq0$, the line is not parallel to the plane. Therefore, it intersects the plane at exactly one point.

## Verification

**Check 1: Substitute the point into the line equation.**

Using $t=\frac12$:

$$
(1,0,2)+\frac12(1,2,-1)
$$

$$
=\left(1+\frac12,0+1,2-\frac12\right)
$$

$$
=\left(\frac32,1,\frac32\right)=P
$$

This confirms that the calculated point lies on the line.

**Check 2: Substitute the point into the plane equation.**

$$
x+y+z=\frac32+1+\frac32
$$

$$
x+y+z=\frac32+\frac22+\frac32=\frac82=4
$$

The result matches the plane equation, so the same point also lies in the plane.

Both conditions are satisfied. Therefore, the unique intersection point is

$$
P=\left(\frac32,1,\frac32\right)
$$
