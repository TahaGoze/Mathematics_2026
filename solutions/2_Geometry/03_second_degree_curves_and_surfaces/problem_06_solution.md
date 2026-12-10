# Exercise 6 - Shifted Ellipse

## Question

Rewrite the equation

$$
4x^2+9y^2-16x+18y-11=0
$$

in canonical form by completing the square. Find the center and the semiaxis lengths of the ellipse. Then substitute the center into the left-hand side of the original equation and explain why the result agrees with the canonical form.

## Solution

### 1. Group the x and y terms

I start by grouping the terms with the same variable:

$$
(4x^2-16x)+(9y^2+18y)-11=0
$$

I factor out the coefficients of the squared terms:

$$
4(x^2-4x)+9(y^2+2y)-11=0
$$

### 2. Complete the squares

For $x^2-4x$, half of $-4$ is $-2$, and its square is $4$:

$$
x^2-4x=(x-2)^2-4
$$

For $y^2+2y$, half of $2$ is $1$, and its square is $1$:

$$
y^2+2y=(y+1)^2-1
$$

Substituting both expressions back into the equation:

$$
4((x-2)^2-4)+9((y+1)^2-1)-11=0
$$

I expand the terms outside the squares:

$$
4(x-2)^2-16+9(y+1)^2-9-11=0
$$

The constants add up to $-36$, so

$$
4(x-2)^2+9(y+1)^2-36=0
$$

Moving the constant to the right side gives

$$
4(x-2)^2+9(y+1)^2=36
$$

Finally, I divide every term by $36$:

$$
\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1
$$

This is the canonical form.

### 3. Find the center and semiaxis lengths

The standard equation for an ellipse with its axes parallel to the coordinate axes is

$$
\frac{(x-h)^2}{a^2}+\frac{(y-k)^2}{b^2}=1
$$

Here $(h,k)$ is the center, and $a$ and $b$ are the semiaxis lengths.

Comparing it with the equation I obtained:

$$
\frac{(x-2)^2}{3^2}+\frac{(y-(-1))^2}{2^2}=1
$$

The center is

$$
C=(2,-1)
$$

The horizontal semiaxis length is $a=3$, and the vertical semiaxis length is $b=2$.

Since $3>2$, the ellipse is longer in the horizontal direction. Its full axis lengths are $6$ and $4$.

## Verification

### 1. Substitute the center into the original equation

The question asks us to check the original left-hand side at the center $C=(2,-1)$.

$$
4(2)^2+9(-1)^2-16(2)+18(-1)-11
$$

Calculating each term:

$$
16+9-32-18-11=-36
$$

The result is $-36$, not zero. This is expected because the **center is inside the ellipse**, not on the ellipse itself.

To confirm that the result agrees with the completed-square form, I substitute the center into

$$
4(x-2)^2+9(y+1)^2-36
$$

This gives

$$
4(2-2)^2+9(-1+1)^2-36=-36
$$

Both forms give exactly the same value at the center. In the canonical equation, the left-hand side at the center is $0$, which is smaller than $1$. Therefore, the center is not a point on the curve.

### 2. Check two points on the ellipse

Moving $3$ units to the right of the center gives the point $P=(5,-1)$. In canonical form:

$$
\frac{(5-2)^2}{9}+\frac{(-1+1)^2}{4}
=\frac99+0=1
$$

In the original equation:

$$
4(5)^2+9(-1)^2-16(5)+18(-1)-11
$$

$$
=100+9-80-18-11=0
$$

Moving $2$ units up from the center gives $Q=(2,1)$. In canonical form:

$$
\frac{(2-2)^2}{9}+\frac{(1+1)^2}{4}
=0+\frac44=1
$$

In the original equation:

$$
4(2)^2+9(1)^2-16(2)+18(1)-11
$$

$$
=16+9-32+18-11=0
$$

Both points satisfy both forms of the equation, confirming the completed-square calculation.

**Final answer:** The canonical equation is $\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1$. The center is $C=(2,-1)$, the horizontal semiaxis is $3$, and the vertical semiaxis is $2$.
