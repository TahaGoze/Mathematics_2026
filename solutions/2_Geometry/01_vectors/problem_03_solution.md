# Exercise 3 - Vector Normalization

## Question

For the vector $v=(3,4)$, find a unit vector $e$ with the same direction and orientation.

Check that $\|e\|=1$, reconstruct $v$ in the form $v=\|v\|e$, and explain what changes during normalization and what remains unchanged.

## Solution

### 1. Find the length of v

The length of a vector $v=(v_1,v_2)$ is calculated by

$$
\|v\|=\sqrt{v_1^2+v_2^2}
$$

For $v=(3,4)$:

$$
\|v\|=\sqrt{3^2+4^2}
$$

$$
\|v\|=\sqrt{9+16}=\sqrt{25}=5
$$

### 2. Normalize the vector

To obtain a unit vector pointing in the same direction and with the same orientation, I divide the original vector by its positive length:

$$
e=\frac{v}{\|v\|}
$$

Substituting the values gives

$$
e=\frac{1}{5}(3,4)
$$

Therefore,

$$
e=\left(\frac35,\frac45\right)
$$

### 3. Check that e is a unit vector

I calculate the length of the resulting vector:

$$
\|e\|=\sqrt{\left(\frac35\right)^2+\left(\frac45\right)^2}
$$

$$
\|e\|=\sqrt{\frac9{25}+\frac{16}{25}}
$$

$$
\|e\|=\sqrt{\frac{25}{25}}=1
$$

Since $\|e\|=1$, the normalized vector is a unit vector.

### 4. Reconstruct the original vector

The requested reconstruction formula is

$$
v=\|v\|e
$$

Using $\|v\|=5$ and the unit vector found above:

$$
\|v\|e=5\left(\frac35,\frac45\right)
$$

Multiplying both coordinates by $5$ gives

$$
\|v\|e=(3,4)=v
$$

### 5. Geometric meaning

Normalization changes the length of the vector from $5$ to $1$, while keeping its direction and orientation unchanged.

The coordinates are scaled by the same positive factor $\frac15$. A positive factor preserves the orientation of a nonzero vector, so $e$ points the same way as $v$. Only its magnitude changes.

## Verification

The original vector and the unit vector are related by

$$
5e=5\left(\frac35,\frac45\right)=(3,4)=v
$$

Their lengths also match the scaling factor:

$$
\|v\|=5,\qquad \|e\|=1
$$

As an additional check, the components of $e$ have the same ratio as those of $v$:

$$
\frac{3/5}{4/5}=\frac34
$$

Thus, the unit length, reconstruction, direction, and orientation conditions are all satisfied.
