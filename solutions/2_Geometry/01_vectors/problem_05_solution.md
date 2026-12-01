# Exercise 5 - Angle Between Vectors

## Question

Given the vectors $u=(1,1,0)$ and $v=(1,0,1)$:

1. Use the sign of the dot product $u\cdot v$ to predict the type of angle between the vectors.
2. Compute the angle between them.
3. Compare the calculated angle with the initial prediction.

## Solution

### 1. Predict the angle type from the dot product

The dot product is calculated by multiplying corresponding coordinates and adding the results:

$$
u\cdot v=1\cdot1+1\cdot0+0\cdot1
$$

Therefore,

$$
u\cdot v=1
$$

The dot product of two nonzero vectors is positive when the angle between them is acute, zero when the angle is a right angle, and negative when the angle is obtuse.

Since $u\cdot v=1>0$, I predict that the angle between $u$ and $v$ is **acute**, meaning it is less than $90^\circ$.

### 2. Calculate the angle

For nonzero vectors, the formula for the angle $\theta$ is

$$
\cos\theta=\frac{u\cdot v}{\|u\|\|v\|}
$$

First, I calculate the lengths of both vectors:

$$
\|u\|=\sqrt{1^2+1^2+0^2}=\sqrt2
$$

$$
\|v\|=\sqrt{1^2+0^2+1^2}=\sqrt2
$$

Substituting the dot product and the lengths into the cosine formula:

$$
\cos\theta=\frac{1}{\sqrt2\cdot\sqrt2}
$$

Thus,

$$
\cos\theta=\frac12
$$

I take the inverse cosine to find the angle:

$$
\theta=\arccos\left(\frac12\right)
$$

Therefore,

$$
\theta=\frac{\pi}{3}=60^\circ
$$

### 3. Compare the result with the prediction

The computed angle is $60^\circ$. Since $0^\circ<60^\circ<90^\circ$, it is acute.

This agrees with the prediction obtained from the positive dot product.

## Verification

I verify the result using the geometric dot product formula:

$$
u\cdot v=\|u\|\|v\|\cos\theta
$$

Substituting $\|u\|=\sqrt2$, $\|v\|=\sqrt2$, and $\theta=60^\circ$:

$$
u\cdot v=\sqrt2\cdot\sqrt2\cdot\cos60^\circ
$$

Since $\cos60^\circ=\frac12$:

$$
u\cdot v=2\cdot\frac12=1
$$

This matches the dot product computed directly from the coordinates.

The final result is that the vectors form an acute angle of $60^\circ$, or $\frac{\pi}{3}$ radians.
