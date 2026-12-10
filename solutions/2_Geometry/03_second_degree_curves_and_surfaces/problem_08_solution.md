# Exercise 8 - Sphere

## Question

Reduce the equation

$$
x^2+y^2+z^2-4x+2y-6z-2=0
$$

to canonical form by completing the squares. Find the center and radius of the sphere. Give two points on the sphere and verify that they satisfy the given equation.

## Solution

### 1. Group the terms

First, I put the terms involving the same variable together and move the constant to the right:

$$
(x^2-4x)+(y^2+2y)+(z^2-6z)=2
$$

### 2. Complete the squares

For the $x$ terms, half of $-4$ is $-2$, and its square is $4$:

$$
x^2-4x+4=(x-2)^2
$$

For the $y$ terms, half of $2$ is $1$, and its square is $1$:

$$
y^2+2y+1=(y+1)^2
$$

For the $z$ terms, half of $-6$ is $-3$, and its square is $9$:

$$
z^2-6z+9=(z-3)^2
$$

I add $4$, $1$, and $9$ to both sides of the grouped equation:

$$
(x^2-4x+4)+(y^2+2y+1)+(z^2-6z+9)=2+4+1+9
$$

Replacing each group with its square gives

$$
(x-2)^2+(y+1)^2+(z-3)^2=16
$$

This is the canonical form of the sphere.

### 3. Find the center and radius

The general canonical equation of a sphere is

$$
(x-a)^2+(y-b)^2+(z-c)^2=r^2
$$

Its center is $(a,b,c)$, and $r$ is its radius.

Comparing this form with the equation obtained above:

$$
(x-2)^2+(y-(-1))^2+(z-3)^2=4^2
$$

Therefore, the center is

$$
C=(2,-1,3)
$$

and the radius is

$$
r=\sqrt{16}=4
$$

### 4. Choose two points on the sphere

The radius is $4$, so moving $4$ units in one coordinate direction from the center gives a point on the sphere.

First, I move $4$ units in the positive $x$ direction:

$$
A=(2+4,-1,3)=(6,-1,3)
$$

Then I move $4$ units in the positive $y$ direction:

$$
B=(2,-1+4,3)=(2,3,3)
$$

These are two different points on the sphere.

## Verification

### 1. Check point A in both equations

For $A=(6,-1,3)$, the left-hand side of the original equation is

$$
6^2+(-1)^2+3^2-4(6)+2(-1)-6(3)-2
$$

Simplifying:

$$
36+1+9-24-2-18-2=0
$$

So $A$ satisfies the original equation.

Checking the canonical equation:

$$
(6-2)^2+(-1+1)^2+(3-3)^2=16+0+0=16
$$

Both equations are satisfied.

### 2. Check point B in both equations

For $B=(2,3,3)$, the original equation gives

$$
2^2+3^2+3^2-4(2)+2(3)-6(3)-2
$$

Simplifying:

$$
4+9+9-8+6-18-2=0
$$

So $B$ satisfies the original equation.

Checking the canonical equation:

$$
(2-2)^2+(3+1)^2+(3-3)^2=0+16+0=16
$$

This confirms that $B$ also lies on the sphere.

### 3. Check by expanding the canonical equation

Expanding the squares:

$$
x^2-4x+4+y^2+2y+1+z^2-6z+9=16
$$

Combining all the terms and moving $16$ to the left:

$$
x^2+y^2+z^2-4x+2y-6z-2=0
$$

This is exactly the original equation, so completing the squares did not change the surface.

**Final answers:** The canonical equation is $(x-2)^2+(y+1)^2+(z-3)^2=16$. The center is $C=(2,-1,3)$, the radius is $r=4$, and two points on the sphere are $A=(6,-1,3)$ and $B=(2,3,3)$.
