# Exercise 1 - Line Through Two Points

## Question

Find the equation of the line passing through $A=(1,2)$ and $B=(4,-1)$ in both parametric and general form.

Identify a direction vector and an example of a normal vector. Check that both given points satisfy the line equation.

## Solution

### 1. Find a direction vector

A direction vector of the line can be obtained by subtracting the coordinates of $A$ from $B$:

$$
\overrightarrow{AB}=B-A=(4-1,\;-1-2)
$$

Therefore,

$$
d=(3,-3)
$$

The vector is nonzero, so it is a valid direction vector. The simpler vector $(1,-1)$ also gives the same direction because $(3,-3)=3(1,-1)$.

### 2. Write the parametric equation

A line through a point $A=(x_0,y_0)$ with direction $d=(d_1,d_2)$ has the parametric form

$$
(x,y)=(x_0,y_0)+t(d_1,d_2),\qquad t\in\mathbb R
$$

I substitute $A=(1,2)$ and $d=(3,-3)$:

$$
(x,y)=(1,2)+t(3,-3)
$$

Equivalently, the coordinate equations are

$$
\begin{cases}
x=1+3t, \\
y=2-3t. \\
\end{cases}
$$

When $t=0$, this gives $A=(1,2)$, and when $t=1$, this gives $B=(4,-1)$.

### 3. Find the general equation

To eliminate $t$, I add the two parametric equations:

$$
x+y=(1+3t)+(2-3t)
$$

The terms containing $t$ cancel:

$$
x+y=3
$$

Moving everything to one side gives the general form

$$
x+y-3=0
$$

This is of the form $ax+by+c=0$, with $a=1$, $b=1$, and $c=-3$.

### 4. Identify a normal vector

For the line $ax+by+c=0$, a normal vector is $(a,b)$. Therefore, an example of a normal vector to our line is

$$
n=(1,1)
$$

A normal vector is perpendicular to every direction vector of the line. Here, $n$ is perpendicular to $d=(3,-3)$ because their dot product is zero, as checked below.

## Verification

**Check point A.**

Substitute $A=(1,2)$ into the general equation:

$$
1+2-3=0
$$

Thus, point $A$ satisfies the equation.

**Check point B.**

Substitute $B=(4,-1)$:

$$
4+(-1)-3=0
$$

Thus, point $B$ also satisfies the equation.

**Check the direction and normal vectors.**

The dot product must equal zero:

$$
d\cdot n=(3,-3)\cdot(1,1)
$$

$$
d\cdot n=3\cdot1+(-3)\cdot1=3-3=0
$$

This confirms that $n$ is perpendicular to the line direction.

As a final check, substitute the parametric coordinates into the general equation:

$$
(1+3t)+(2-3t)-3=0
$$

The equation is true for every real value of $t$, so the parametric and general forms describe the same line.

**Final answers:** The parametric form is $(x,y)=(1,2)+t(3,-3)$, the general form is $x+y-3=0$, the direction vector is $d=(3,-3)$, and a normal vector is $n=(1,1)$.
