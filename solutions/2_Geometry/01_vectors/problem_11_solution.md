# Exercise 11 - Decomposition into Parallel and Perpendicular Components

## Question

Decompose $u=(3,4)$ into a component parallel to $v=(1,2)$ and a component perpendicular to $v$.

Check both conditions:

$$
u=u_{\parallel}+u_{\perp}
$$

$$
u_{\perp}\cdot v=0
$$

Explain why these are two independent checks of correctness.

## Solution

### 1. Find the parallel component

The component of $u$ parallel to $v$ is the projection of $u$ onto $v$:

$$
u_{\parallel}=\frac{u\cdot v}{v\cdot v}v
$$

First, I calculate the dot products:

$$
u\cdot v=3\cdot1+4\cdot2=11
$$

$$
v\cdot v=1^2+2^2=5
$$

Substituting these into the projection formula:

$$
u_{\parallel}=\frac{11}{5}(1,2)
$$

Therefore,

$$
u_{\parallel}=\left(\frac{11}{5},\frac{22}{5}\right)
$$

This component is parallel to $v$ because it is a scalar multiple of $v$.

### 2. Find the perpendicular component

I subtract the parallel component from the original vector:

$$
u_{\perp}=u-u_{\parallel}
$$

$$
u_{\perp}=(3,4)-\left(\frac{11}{5},\frac{22}{5}\right)
$$

Calculating each coordinate gives

$$
u_{\perp}=\left(\frac{15}{5}-\frac{11}{5},\frac{20}{5}-\frac{22}{5}\right)
$$

Thus,

$$
u_{\perp}=\left(\frac45,-\frac25\right)
$$

### 3. Why two checks are needed

The first check, $u=u_{\parallel}+u_{\perp}$, shows that the two components add back to the original vector. It confirms that no part of $u$ is missing.

The second check, $u_{\perp}\cdot v=0$, tests the direction of the residual component. A zero dot product confirms that it is perpendicular to $v$.

These test different properties. Two arbitrary vectors can add up to $u$ without one being perpendicular to $v$. Also, a vector can be perpendicular to $v$ without completing the correct decomposition of $u$.

For example, $(1,2)+(2,2)=(3,4)$, but $(2,2)\cdot(1,2)=6$, so simply reconstructing $u$ does not prove perpendicularity.

## Verification

**Check 1: Reconstruct the original vector.**

$$
u_{\parallel}+u_{\perp}
=\left(\frac{11}{5},\frac{22}{5}\right)+\left(\frac45,-\frac25\right)
$$

Adding coordinates:

$$
u_{\parallel}+u_{\perp}
=\left(\frac{15}{5},\frac{20}{5}\right)=(3,4)=u
$$

**Check 2: Verify perpendicularity.**

$$
u_{\perp}\cdot v
=\left(\frac45,-\frac25\right)\cdot(1,2)
$$

$$
u_{\perp}\cdot v=\frac45\cdot1-\frac25\cdot2=\frac45-\frac45=0
$$

Both checks are satisfied. Therefore, the decomposition is correct:

$$
u=\left(\frac{11}{5},\frac{22}{5}\right)+\left(\frac45,-\frac25\right)
$$
