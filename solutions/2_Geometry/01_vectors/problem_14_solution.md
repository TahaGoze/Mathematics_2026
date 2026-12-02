# Exercise 14 - Closest Point on a Line

## Question

Given the point $P=(4,1)$ and the line through the origin with direction $v=(1,2)$:

1. Use projection to find the point $Q$ on the line that is closest to $P$.
2. Find the distance from $P$ to the line.
3. Verify that the vector from $Q$ to $P$ is perpendicular to the line direction $v$.

## Solution

### 1. Find the closest point using projection

Because the line passes through the origin and has direction $v=(1,2)$, every point on it has the form $tv$ for some number $t$.

The closest point $Q$ is the projection of $P$ onto $v$:

$$
Q=\mathrm{proj}_v\,P=\frac{P\cdot v}{v\cdot v}v
$$

I calculate the dot products:

$$
P\cdot v=4\cdot1+1\cdot2=6
$$

$$
v\cdot v=1^2+2^2=5
$$

Now I substitute these into the projection formula:

$$
Q=\frac65(1,2)
$$

Multiplying each coordinate gives

$$
Q=\left(\frac65,\frac{12}{5}\right)
$$

This point is on the line because it equals $\frac65v$.

### 2. Calculate the distance from P to the line

The shortest distance from $P$ to the line is the length of the vector from $Q$ to $P$.

I subtract their coordinates:

$$
\overrightarrow{QP}=P-Q
$$

$$
P-Q=(4,1)-\left(\frac65,\frac{12}{5}\right)
$$

$$
P-Q=\left(\frac{20}{5}-\frac65,\frac55-\frac{12}{5}\right)
$$

Therefore,

$$
P-Q=\left(\frac{14}{5},-\frac75\right)
$$

The distance is the length of this vector:

$$
d=\|P-Q\|=\sqrt{\left(\frac{14}{5}\right)^2+\left(-\frac75\right)^2}
$$

Simplifying:

$$
d=\sqrt{\frac{196}{25}+\frac{49}{25}}=\sqrt{\frac{245}{25}}
$$

So,

$$
d=\frac{7\sqrt5}{5}
$$

This is approximately $3.13$ units.

### 3. Explain why Q is the closest point

The vector $P-Q$ is perpendicular to the direction of the line, as checked below.

A perpendicular segment gives the shortest path from a point to a line. To see why, let $R$ be any other point on the line. The segment from $P$ to $R$ contains a perpendicular part $P-Q$ and a part along the line $Q-R$.

By the Pythagorean theorem,

$$
\|P-R\|^2=\|P-Q\|^2+\|Q-R\|^2
$$

Since $\|Q-R\|^2$ cannot be negative, the distance to any other point $R$ cannot be smaller than $\|P-Q\|$.

## Verification

First, I verify that $Q$ is on the line:

$$
Q=\frac65v=\frac65(1,2)=\left(\frac65,\frac{12}{5}\right)
$$

Next, I check the required perpendicularity of $P-Q$ to the line direction $v$:

$$
(P-Q)\cdot v=\left(\frac{14}{5},-\frac75\right)\cdot(1,2)
$$

$$
(P-Q)\cdot v=\frac{14}{5}\cdot1-\frac75\cdot2
$$

$$
(P-Q)\cdot v=\frac{14}{5}-\frac{14}{5}=0
$$

The dot product is zero, so the vector from $Q$ to $P$ is perpendicular to the line.

Finally, squaring the distance checks the length calculation:

$$
d^2=\left(\frac{7\sqrt5}{5}\right)^2=\frac{49}{5}
$$

$$
\|P-Q\|^2=\frac{14^2+(-7)^2}{25}=\frac{245}{25}=\frac{49}{5}
$$

Both results match. Thus, the closest point is $Q=\left(\frac65,\frac{12}{5}\right)$ and the distance is $\frac{7\sqrt5}{5}$.
