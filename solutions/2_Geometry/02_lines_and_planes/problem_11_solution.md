# Exercise 11 - Plane Containing a Line and a Point

## Question

Find the equation of the plane that contains the entire line

$$
L:(x,y,z)=(1,0,2)+t(1,1,-1)
$$

and the point $P=(0,2,1)$.

Check that the point $P$ lies in the resulting plane and that every point of the line also satisfies its equation.

## Solution

### 1. Find two directions in the plane

From the parametric line equation, I can read one point on the line and its direction vector:

$$
A=(1,0,2),\qquad v=(1,1,-1)
$$

Because the plane must contain the entire line, it contains the direction $v$.

The plane also contains $P=(0,2,1)$, so the vector from $A$ to $P$ gives another direction in the plane:

$$
w=\overrightarrow{AP}=P-A
$$

$$
w=(0-1,\;2-0,\;1-2)=(-1,2,-1)
$$

The vectors $v$ and $w$ are not proportional: their first coordinates would require a multiplier of $-1$, but their second coordinates do not match that multiplier. Thus, they give two independent directions and determine a unique plane.

### 2. Find the normal vector using the cross product

A normal vector to the plane must be perpendicular to both $v$ and $w$. I find it using the cross product:

$$
n=v\times w
$$

For two vectors, the coordinate formula is

$$
v\times w=(v_2w_3-v_3w_2,\;v_3w_1-v_1w_3,\;v_1w_2-v_2w_1)
$$

Using $v=(1,1,-1)$ and $w=(-1,2,-1)$:

$$
n=(1\cdot(-1)-(-1)\cdot2,\;(-1)\cdot(-1)-1\cdot(-1),\;1\cdot2-1\cdot(-1))
$$

Simplifying each coordinate gives

$$
n=(-1+2,\;1+1,\;2+1)=(1,2,3)
$$

The cross product is nonzero, which also confirms that the two directions are independent.

### 3. Construct the plane equation

A plane through $A=(x_0,y_0,z_0)$ with normal $n=(a,b,c)$ has the equation

$$
a(x-x_0)+b(y-y_0)+c(z-z_0)=0
$$

I substitute $A=(1,0,2)$ and $n=(1,2,3)$:

$$
1(x-1)+2(y-0)+3(z-2)=0
$$

Expanding the brackets:

$$
x-1+2y+3z-6=0
$$

Therefore, the equation of the required plane is

$$
x+2y+3z-7=0
$$

Equivalently, $x+2y+3z=7$.

## Verification

### 1. Check that the given point lies in the plane

For $P=(0,2,1)$, I substitute its coordinates into the equation:

$$
0+2\cdot2+3\cdot1-7=0+4+3-7=0
$$

So the plane contains $P$.

### 2. Check the entire line, not just one point

The line's parametric form gives

$$
\begin{cases}
x=1+t, \\
y=t, \\
z=2-t. \\
\end{cases}
$$

I substitute these expressions into the plane equation:

$$
x+2y+3z-7=(1+t)+2t+3(2-t)-7
$$

Expanding and simplifying:

$$
1+t+2t+6-3t-7=0
$$

This equality holds for every real value of $t$. Therefore, **every point of the given line lies in the plane**.

### 3. Check that the normal vector is perpendicular to both directions

For the line direction $v=(1,1,-1)$:

$$
n\cdot v=(1,2,3)\cdot(1,1,-1)=1+2-3=0
$$

For the vector from the line point to $P$, $w=(-1,2,-1)$:

$$
n\cdot w=(1,2,3)\cdot(-1,2,-1)=-1+4-3=0
$$

The two dot products are zero, so $n$ is perpendicular to both directions used to construct the plane.

**Final answer:** The plane containing the line and the given point is $x+2y+3z-7=0$.
