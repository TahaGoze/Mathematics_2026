# Exercise 9 - Distances

## Question

Calculate:

1. The distance from $P=(2,3)$ to the line $3x+4y-10=0$.
2. The distance from $Q=(2,-1,3)$ to the plane $2x-2y+z-4=0$.

Compare the two distance formulas and explain how both are related to the normal direction.

## Solution

### 1. Distance from a point to a line

For a line $ax+by+c=0$ and a point $(x_0,y_0)$, the distance formula is

$$
d=\frac{|ax_0+by_0+c|}{\sqrt{a^2+b^2}}
$$

Here the line is $3x+4y-10=0$ and the point is $P=(2,3)$. Therefore, $a=3$, $b=4$, and $c=-10$.

Substituting these values:

$$
d_1=\frac{|3\cdot2+4\cdot3-10|}{\sqrt{3^2+4^2}}
$$

I calculate the numerator and denominator separately:

$$
|6+12-10|=8
$$

$$
\sqrt{9+16}=\sqrt{25}=5
$$

So the distance from $P$ to the line is

$$
d_1=\frac85=1.6
$$

### 2. Distance from a point to a plane

For a plane $ax+by+cz+d=0$ and a point $(x_0,y_0,z_0)$, the distance formula is

$$
d=\frac{|ax_0+by_0+cz_0+d|}{\sqrt{a^2+b^2+c^2}}
$$

In this problem, $Q=(2,-1,3)$ and the plane is $2x-2y+z-4=0$.

The coefficients are $a=2$, $b=-2$, $c=1$, and $d=-4$.

Substitution gives

$$
d_2=\frac{|2\cdot2-2\cdot(-1)+1\cdot3-4|}{\sqrt{2^2+(-2)^2+1^2}}
$$

The numerator is

$$
|4+2+3-4|=5
$$

The denominator is

$$
\sqrt{4+4+1}=\sqrt9=3
$$

Thus, the distance from $Q$ to the plane is

$$
d_2=\frac53
$$

### 3. Compare the formulas

Both formulas have the same idea. In the numerator, I substitute the point into the line or plane equation and take the absolute value. In the denominator, I calculate the length of the normal vector.

For the line, the normal vector is $n_1=(3,4)$, with length $5$. For the plane, the normal vector is $n_2=(2,-2,1)$, with length $3$.

The shortest distance is always measured in the direction perpendicular to the line or plane, which is exactly the normal direction. Dividing by the length of the normal vector gives the actual perpendicular distance instead of a scaled value.

## Verification

### 1. Check the line distance

The perpendicular foot of $P$ onto the line can be found by moving from $P$ in the negative normal direction:

$$
H_1=P-\frac{3\cdot2+4\cdot3-10}{3^2+4^2}(3,4)
$$

$$
H_1=(2,3)-\frac8{25}(3,4)
$$

$$
H_1=\left(\frac{26}{25},\frac{43}{25}\right)
$$

Substituting $H_1$ into the line:

$$
3\cdot\frac{26}{25}+4\cdot\frac{43}{25}-10
=\frac{78+172-250}{25}=0
$$

The distance between $P$ and $H_1$ is

$$
\|P-H_1\|=\sqrt{\left(\frac{24}{25}\right)^2+\left(\frac{32}{25}\right)^2}
=\frac{40}{25}=\frac85
$$

This matches $d_1$.

### 2. Check the plane distance

For the plane, I use its normal vector $n_2=(2,-2,1)$ to find the perpendicular foot:

$$
H_2=Q-\frac{2\cdot2-2\cdot(-1)+3-4}{2^2+(-2)^2+1^2}(2,-2,1)
$$

$$
H_2=(2,-1,3)-\frac59(2,-2,1)
$$

$$
H_2=\left(\frac89,\frac19,\frac{22}{9}\right)
$$

Substituting $H_2$ into the plane:

$$
2\cdot\frac89-2\cdot\frac19+\frac{22}{9}-4
=\frac{16-2+22-36}{9}=0
$$

The length of the perpendicular segment is

$$
\|Q-H_2\|=\sqrt{\left(\frac{10}{9}\right)^2+\left(\frac{-10}{9}\right)^2+\left(\frac59\right)^2}
=\frac{15}{9}=\frac53
$$

This confirms $d_2$.

**Final answers:** The distance from $P$ to the line is $\frac85$, and the distance from $Q$ to the plane is $\frac53$.
