# Exercise 10 - Projection of a Point onto a Plane

## Question

Given the point $P=(2,1,3)$ and the plane

$$
\Pi:x+y+z=3
$$

1. Find the orthogonal projection of $P$ onto the plane.
2. Find the reflection of $P$ across the plane.
3. Check that the midpoint of the segment joining $P$ and its reflection lies on the plane.

## Solution

### 1. Find the orthogonal projection

The plane has equation $x+y+z=3$, so its normal vector is

$$
n=(1,1,1)
$$

The orthogonal projection is the closest point on the plane to $P$. To find it, I move from $P$ in the normal direction until I reach the plane.

I write this point as

$$
H=P-tn=(2,1,3)-t(1,1,1)
$$

Therefore,

$$
H=(2-t,1-t,3-t)
$$

Since $H$ must lie on the plane, its coordinates must satisfy $x+y+z=3$:

$$
(2-t)+(1-t)+(3-t)=3
$$

Combining the terms gives

$$
6-3t=3
$$

So,

$$
3t=3
$$

$$
t=1
$$

Now I substitute this into the expression for $H$:

$$
H=(2-1,1-1,3-1)
$$

Thus, the orthogonal projection is

$$
H=(1,0,2)
$$

### 2. Find the reflection across the plane

The reflected point $R$ is on the other side of the plane at the same perpendicular distance as $P$.

This means that $H$ is the midpoint between $P$ and $R$. Therefore,

$$
H=\frac{P+R}{2}
$$

Solving for the reflection gives

$$
R=2H-P
$$

Substituting the coordinates:

$$
R=2(1,0,2)-(2,1,3)
$$

$$
R=(2,0,4)-(2,1,3)
$$

So the reflected point is

$$
R=(0,-1,1)
$$

## Verification

### 1. Check that the projection lies on the plane

For $H=(1,0,2)$:

$$
1+0+2=3
$$

So $H$ is on the plane.

Also, the vector from $P$ to $H$ is

$$
\overrightarrow{PH}=H-P=(-1,-1,-1)
$$

This equals $-n$, so the segment from $P$ to $H$ is perpendicular to the plane. Therefore, $H$ really is the orthogonal projection.

### 2. Check the midpoint of P and its reflection

The midpoint of $P=(2,1,3)$ and $R=(0,-1,1)$ is

$$
M=\left(\frac{2+0}{2},\frac{1+(-1)}{2},\frac{3+1}{2}\right)
$$

This gives

$$
M=(1,0,2)
$$

Substituting $M$ into the plane equation:

$$
1+0+2=3
$$

The midpoint lies on the plane, exactly as required.

### 3. Check the equal perpendicular distances

The vectors from $H$ to $P$ and from $H$ to $R$ are

$$
\overrightarrow{HP}=P-H=(1,1,1)
$$

$$
\overrightarrow{HR}=R-H=(-1,-1,-1)
$$

They are opposites and have equal lengths:

$$
\|\overrightarrow{HP}\|=\|\overrightarrow{HR}\|=\sqrt{1^2+1^2+1^2}=\sqrt3
$$

This confirms that $P$ and $R$ are on opposite sides of the plane at equal perpendicular distances.

**Final answers:** The orthogonal projection is $H=(1,0,2)$, and the reflection is $R=(0,-1,1)$. Their midpoint check gives $M=(1,0,2)$, which lies on the plane.
