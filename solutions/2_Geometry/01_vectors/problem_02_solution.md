# Exercise 2 - Distance as the Length of a Vector

## Question

The points are $A=(1,2,3)$ and $B=(4,-2,6)$.

1. Construct the vector $\overrightarrow{AB}$.
2. Compute the length of $\overrightarrow{AB}$.
3. Compute the distance between the points using the coordinate formula.
4. Explain why the two calculations give the same result.

## Solution

### 1. Construct the vector AB

The vector $\overrightarrow{AB}$ points from $A$ to $B$. I subtract the coordinates of the starting point $A$ from the coordinates of the ending point $B$:

$$
\overrightarrow{AB}=B-A
$$

$$
\overrightarrow{AB}=(4-1,\;-2-2,\;6-3)
$$

Therefore,

$$
\overrightarrow{AB}=(3,-4,3)
$$

### 2. Calculate the vector length

For a vector $w=(w_1,w_2,w_3)$, its Euclidean length is

$$
\|w\|=\sqrt{w_1^2+w_2^2+w_3^2}
$$

I use the components of $\overrightarrow{AB}$:

$$
\|\overrightarrow{AB}\|=\sqrt{3^2+(-4)^2+3^2}
$$

$$
\|\overrightarrow{AB}\|=\sqrt{9+16+9}=\sqrt{34}
$$

### 3. Calculate the distance using the coordinate formula

For points $A=(x_1,y_1,z_1)$ and $B=(x_2,y_2,z_2)$, the distance formula is

$$
d(A,B)=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2+(z_2-z_1)^2}
$$

Substituting the given coordinates:

$$
d(A,B)=\sqrt{(4-1)^2+(-2-2)^2+(6-3)^2}
$$

$$
d(A,B)=\sqrt{3^2+(-4)^2+3^2}=\sqrt{34}
$$

### 4. Explain why both results agree

The vector $\overrightarrow{AB}=B-A$ describes the displacement needed to move from $A$ to $B$.

Its three components are exactly the coordinate differences used in the distance formula. Both calculations therefore use the same sum of squared coordinate differences.

Geometrically, the distance between two points is the length of the displacement vector joining them. Thus,

$$
d(A,B)=\|\overrightarrow{AB}\|=\sqrt{34}
$$

## Verification

I check the displacement by starting at $A$ and adding $\overrightarrow{AB}$:

$$
A+\overrightarrow{AB}=(1,2,3)+(3,-4,3)
$$

$$
A+\overrightarrow{AB}=(4,-2,6)=B
$$

This confirms that the constructed vector goes from $A$ to $B$.

I also check the squared length:

$$
\|\overrightarrow{AB}\|^2=3^2+(-4)^2+3^2=34
$$

Both the vector-length calculation and the independent coordinate-distance calculation give the same positive result, $\sqrt{34}$.
