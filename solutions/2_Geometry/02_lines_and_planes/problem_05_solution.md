# Exercise 5 - Relative Position of Two Lines

## Question

Analyze the relative position of these two lines in three-dimensional space:

$$
L_1:(x,y,z)=(1,1,0)+t(1,2,1)
$$

$$
L_2:(x,y,z)=(2,0,1)+s(0,1,-1)
$$

Check whether the lines intersect. If they do, find the intersection point. Otherwise, decide whether they are parallel or skew, and justify the answer.

## Solution

### 1. Write the coordinate equations

For the first line, I expand the parametric equation:

$$
L_1:
\begin{cases}
x=1+t, \\
y=1+2t, \\
z=t. \\
\end{cases}
$$

For the second line:

$$
L_2:
\begin{cases}
x=2, \\
y=s, \\
z=1-s. \\
\end{cases}
$$

### 2. Check whether the lines intersect

If the two lines intersect, the same point must belong to both. Therefore, their $x$, $y$, and $z$ coordinates must agree for some values of $t$ and $s$.

Equating corresponding coordinates gives

$$
\begin{cases}
1+t=2, \\
1+2t=s, \\
t=1-s. \\
\end{cases}
$$

From the first equation,

$$
1+t=2
$$

so

$$
t=1
$$

I substitute $t=1$ into the second equation:

$$
1+2\cdot1=s
$$

Thus,

$$
s=3
$$

Now I check the third equation using these values:

$$
t=1-s
$$

$$
1=1-3=-2
$$

This is false. The equations cannot all be satisfied at the same time, so there is **no intersection point**.

### 3. Check whether the lines are parallel

The direction vector of the first line is

$$
d_1=(1,2,1)
$$

The direction vector of the second line is

$$
d_2=(0,1,-1)
$$

Parallel lines must have proportional direction vectors, meaning one direction vector is a scalar multiple of the other.

Here, the first coordinate of $d_1$ is $1$, but the first coordinate of $d_2$ is $0$. There is no scalar $k$ such that $d_1=kd_2$.

Therefore, the lines are **not parallel**.

### 4. Classify the relative position

In three-dimensional space, two lines that do not intersect and are not parallel are called skew lines.

Since $L_1$ and $L_2$ have no common point and their direction vectors are not proportional, **the two lines are skew**.

## Verification

First, I check the points obtained when solving the first two coordinate equations.

For $t=1$ on $L_1$:

$$
(1,1,0)+1(1,2,1)=(2,3,1)
$$

For $s=3$ on $L_2$:

$$
(2,0,1)+3(0,1,-1)=(2,3,-2)
$$

The $x$ and $y$ coordinates agree, but the $z$ coordinates are different. This confirms that these parameters do not give an intersection.

As an additional geometric check, I calculate the cross product of the direction vectors:

$$
d_1\times d_2=(2\cdot(-1)-1\cdot1,\;1\cdot0-1\cdot(-1),\;1\cdot1-2\cdot0)
$$

Therefore,

$$
d_1\times d_2=(-3,1,1)
$$

Since the cross product is nonzero, the directions are not parallel.

I take a point $A=(1,1,0)$ on $L_1$ and a point $B=(2,0,1)$ on $L_2$. Their difference is

$$
\overrightarrow{AB}=B-A=(1,-1,1)
$$

The scalar triple product is

$$
\overrightarrow{AB}\cdot(d_1\times d_2)=(1,-1,1)\cdot(-3,1,1)
$$

$$
\overrightarrow{AB}\cdot(d_1\times d_2)=-3-1+1=-3
$$

The nonzero result means the two lines are not in the same plane. Therefore, they cannot intersect, which independently confirms the classification.

**Final answer:** $L_1$ and $L_2$ are skew lines. They do not intersect and are not parallel.
