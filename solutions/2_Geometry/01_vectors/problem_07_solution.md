# Exercise 7 - Linear Dependence Without Heavy Computation

## Question

Given the vectors

$$
u=(1,2,3),\qquad v=(2,4,6),\qquad w=(0,1,1)
$$

identify a specific relation between $u$ and $v$. Decide whether the three vectors can be linearly independent, and explain why no lengthy calculation is needed.

## Solution

### 1. Identify a relation between u and v

I compare the corresponding coordinates of $u$ and $v$:

$$
2u=2(1,2,3)
$$

Multiplying each coordinate by $2$ gives

$$
2u=(2,4,6)=v
$$

Therefore, $v$ is twice $u$:

$$
v=2u
$$

### 2. Determine linear independence

Three vectors are linearly independent if the equation

$$
au+bv+cw=(0,0,0)
$$

has only the trivial solution $a=b=c=0$.

Using $v=2u$, I rearrange the relation as

$$
2u-v+0w=(0,0,0)
$$

This equation has the coefficients

$$
a=2,\qquad b=-1,\qquad c=0
$$

These coefficients are not all zero. Therefore, the relation is nontrivial, and the set of vectors $\{u,v,w\}$ is **linearly dependent**.

### 3. Explain why no long calculation is necessary

The vectors $u$ and $v$ are proportional. That already provides a nontrivial linear relation, even without using $w$.

Adding a third vector cannot make the full set linearly independent when two vectors in that set are already dependent. Thus, it is not necessary to calculate a determinant or perform Gaussian elimination.

## Verification

I check the nontrivial relation directly using the given coordinates:

$$
2u-v+0w=2(1,2,3)-(2,4,6)+0(0,1,1)
$$

Performing the coordinate operations gives

$$
2u-v+0w=(2-2,\;4-4,\;6-6)
$$

Hence,

$$
2u-v+0w=(0,0,0)
$$

Because the coefficients $(2,-1,0)$ are not all zero, this verifies the linear dependence.

The final conclusion is that $v=2u$ and the three vectors cannot be linearly independent.
