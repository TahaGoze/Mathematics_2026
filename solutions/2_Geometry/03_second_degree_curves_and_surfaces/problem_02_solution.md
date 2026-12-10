# Exercise 2 - Circle by Completing the Square

## Question

Rewrite the equation

$$
x^2+y^2-6x+4y-3=0
$$

in canonical form by completing the square. Find the center and radius of the circle. Then choose two simple points on the circle and check that each point satisfies both the original equation and the canonical form.

## Solution

### 1. Group the terms

First, I move the constant term to the right side and group the $x$ and $y$ terms:

$$
(x^2-6x)+(y^2+4y)=3
$$

### 2. Complete the square for x

For $x^2-6x$, half of $-6$ is $-3$, and its square is $9$.

$$
x^2-6x+9=(x-3)^2
$$

### 3. Complete the square for y

For $y^2+4y$, half of $4$ is $2$, and its square is $4$.

$$
y^2+4y+4=(y+2)^2
$$

To keep the equation balanced, I add both $9$ and $4$ to the right side as well:

$$
(x^2-6x+9)+(y^2+4y+4)=3+9+4
$$

Therefore,

$$
(x-3)^2+(y+2)^2=16
$$

This is the canonical form.

### 4. Find the center and radius

The standard equation of a circle is

$$
(x-a)^2+(y-b)^2=r^2
$$

Here $(a,b)$ is the center and $r$ is the radius.

Comparing this with the equation I obtained:

$$
(x-3)^2+(y-(-2))^2=4^2
$$

So the circle has:

- Center $C=(3,-2)$.
- Radius $r=4$.

### 5. Choose two points on the circle

The radius is $4$, so I can move $4$ units to the right of the center to get one point, and $4$ units upward to get another point.

$$
P=(7,-2)
$$

$$
Q=(3,2)
$$

Both points should satisfy the original equation and the new canonical equation.

## Verification

### 1. Check P = (7, -2)

**Original equation:**

$$
7^2+(-2)^2-6\cdot7+4\cdot(-2)-3
$$

$$
=49+4-42-8-3=0
$$

**Canonical equation:**

$$
(7-3)^2+(-2+2)^2=4^2+0^2=16
$$

Thus, $P$ satisfies both equations.

### 2. Check Q = (3, 2)

**Original equation:**

$$
3^2+2^2-6\cdot3+4\cdot2-3
$$

$$
=9+4-18+8-3=0
$$

**Canonical equation:**

$$
(3-3)^2+(2+2)^2=0^2+4^2=16
$$

Thus, $Q$ also satisfies both equations.

### 3. Check by expanding the canonical form

Finally, I expand the canonical form to see whether I get the original equation:

$$
(x-3)^2+(y+2)^2=16
$$

$$
x^2-6x+9+y^2+4y+4=16
$$

$$
x^2+y^2-6x+4y-3=0
$$

I obtained exactly the starting equation, confirming that the two forms describe the same circle.

**Final answer:** The canonical equation is $(x-3)^2+(y+2)^2=16$. The center is $C=(3,-2)$, and the radius is $r=4$.
