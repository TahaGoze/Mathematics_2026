# Exercise 9 - Ellipsoid and Its Cross-Sections

## Question

Consider the ellipsoid

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1
$$

Find its three semiaxis lengths. Describe the cross-section for $z=0$, and explain how the cross-sections $z=c$ change when $|c|<4$.

## Solution

### 1. Find the semiaxis lengths

The standard equation of an ellipsoid centered at the origin is

$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}+\frac{z^2}{c_0^2}=1
$$

Here $a$, $b$, and $c_0$ are the semiaxis lengths along the $x$, $y$, and $z$ directions. I use $c_0$ here so it does not get confused with the height $z=c$ in the question.

Comparing the denominators of the given equation, I obtain

$$
a^2=9,\qquad b^2=4,\qquad c_0^2=16
$$

Taking the positive square roots gives

$$
a=3,\qquad b=2,\qquad c_0=4
$$

Therefore, the semiaxis lengths are:

- $3$ in the $x$ direction.
- $2$ in the $y$ direction.
- $4$ in the $z$ direction.

The ellipsoid is centered at $(0,0,0)$ and is longest along the $z$-axis.

### 2. Find the cross-section at z = 0

To find the intersection of the ellipsoid with the horizontal plane $z=0$, I substitute $z=0$ into its equation:

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{0^2}{16}=1
$$

This simplifies to

$$
\frac{x^2}{9}+\frac{y^2}{4}=1
$$

This is an **ellipse in the plane $z=0$**, centered at $(0,0,0)$.

Its semiaxes are $3$ along $x$ and $2$ along $y$. Its intercepts in this plane are

$$
(3,0,0),\qquad (-3,0,0)
$$

and

$$
(0,2,0),\qquad (0,-2,0)
$$

This is the widest horizontal cross-section because it passes through the center of the ellipsoid.

### 3. Find the general cross-section at z = c

Now I replace $z$ with a fixed number $c$:

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{c^2}{16}=1
$$

Moving the last term to the right side:

$$
\frac{x^2}{9}+\frac{y^2}{4}=1-\frac{c^2}{16}
$$

For $|c|<4$, I have $c^2<16$, so the right side is positive. I can divide by it to write the ellipse in standard form:

$$
\frac{x^2}{9(1-c^2/16)}+\frac{y^2}{4(1-c^2/16)}=1
$$

Therefore, each horizontal section at height $z=c$ is an ellipse with semiaxes

$$
a(c)=3\sqrt{1-\frac{c^2}{16}}
$$

$$
b(c)=2\sqrt{1-\frac{c^2}{16}}
$$

Its center in three-dimensional coordinates is $(0,0,c)$.

### 4. Explain how the sections change

Both semiaxes contain the same factor

$$
\sqrt{1-\frac{c^2}{16}}
$$

At $c=0$, the factor is $1$, so the semiaxes are $3$ and $2$.

As $|c|$ increases from $0$ toward $4$, this factor decreases toward zero. Therefore, the horizontal ellipses become smaller and smaller. Their shape stays similar because both semiaxes are multiplied by the same factor.

Sections at $z=c$ and $z=-c$ are the same size, since the formulas depend on $c^2$.

At the endpoints $c=4$ and $c=-4$, the cross-section shrinks to just one point, $(0,0,4)$ or $(0,0,-4)$. Outside these heights, there are no real points of the ellipsoid.

## Verification

### 1. Check the central section

The point $(3,0,0)$ should lie on the ellipsoid:

$$
\frac{3^2}{9}+\frac{0^2}{4}+\frac{0^2}{16}=1
$$

Also, for $(0,2,0)$:

$$
\frac{0^2}{9}+\frac{2^2}{4}+\frac{0^2}{16}=1
$$

Both points satisfy the equation, confirming the semiaxes of the section $z=0$.

### 2. Test the section at z = 2

If $c=2$, then

$$
1-\frac{c^2}{16}=1-\frac4{16}=\frac34
$$

The semiaxis lengths at this height are

$$
a(2)=3\sqrt{\frac34}=\frac{3\sqrt3}{2}
$$

$$
b(2)=2\sqrt{\frac34}=\sqrt3
$$

For example, the point

$$
P=\left(\frac{3\sqrt3}{2},0,2\right)
$$

lies at the end of the horizontal semiaxis. Substituting it into the original ellipsoid equation:

$$
\frac{(3\sqrt3/2)^2}{9}+\frac{0^2}{4}+\frac{2^2}{16}
$$

$$
=\frac{27/4}{9}+\frac4{16}=\frac34+\frac14=1
$$

This confirms the formula for a horizontal section away from the center.

### 3. Check the symmetry and endpoints

The same semiaxes are obtained for $c=-2$, because $(-2)^2=2^2$.

At $c=4$, the equation becomes

$$
\frac{x^2}{9}+\frac{y^2}{4}=1-\frac{16}{16}=0
$$

Since both terms on the left are nonnegative, the only solution is $x=0$, $y=0$. This gives the point $(0,0,4)$, as expected.

**Final result:** The ellipsoid has semiaxes $3$, $2$, and $4$. Its central horizontal section $z=0$ is an ellipse with semiaxes $3$ and $2$. At any height $|c|<4$, the section is a smaller ellipse with semiaxes $3\sqrt{1-c^2/16}$ and $2\sqrt{1-c^2/16}$.
