# Exercise 9 - One-Sided Limits and an Asymptote

## Question

For the function

$$
f(x)=\frac1{x-2}
$$

analyze the left-hand and right-hand limits as $x\to2$. Does the two-sided limit exist? Sketch the graph, interpret what happens near $x=2$, and identify the vertical asymptote.

## Solution

### 1. Examine the denominator

The numerator is always $1$, which is positive. The denominator $x-2$ is negative when $x<2$, positive when $x>2$, and zero at $x=2$.

The function is not defined at $x=2$.

### 2. Left-hand limit

When $x$ approaches $2$ from below, $x-2$ is a negative number getting closer and closer to zero.

For example,

$$
f(1.5)=\frac1{1.5-2}=-2
$$

$$
f(1.9)=\frac1{1.9-2}=-10
$$

$$
f(1.99)=\frac1{1.99-2}=-100
$$

The values decrease without bound. Thus,

$$
\lim_{x\to2^-}\frac1{x-2}=-\infty
$$

### 3. Right-hand limit

When $x$ approaches $2$ from above, $x-2$ is a small positive number.

For example,

$$
f(2.5)=\frac1{2.5-2}=2
$$

$$
f(2.1)=\frac1{2.1-2}=10
$$

$$
f(2.01)=\frac1{2.01-2}=100
$$

The values grow without bound. Therefore,

$$
\lim_{x\to2^+}\frac1{x-2}=+\infty
$$

### 4. Two-sided limit and asymptote

The two one-sided limits are different:

$$
\lim_{x\to2^-}f(x)=-\infty,\qquad
\lim_{x\to2^+}f(x)=+\infty
$$

Because they do not agree, the **two-sided limit does not exist**, even as a common infinite limit.

The graph has a vertical asymptote at

$$
x=2
$$

The function falls toward $-\infty$ on the left side of this line and rises toward $+\infty$ on the right.

### 5. Qualitative sketch

The dots below show the two curved branches of $f(x)$. The vertical dotted line marks $x=2$. The diagram is approximate and is cropped where the values become too large.

~~~text
          y ↑
          │                   ┊                              
          │                   ┊                              
          │                   ┊  ●                           
          │                   ┊                              
          │                   ┊   ●                          
          │                   ┊    ●                         
          │                   ┊     ●●                       
          │                   ┊       ●●●●●●                 
          │                   ┊             ●●●●●●●●●●●●●●●●●
──────────O───────────────────┼──────────────────────────────  → x
●●●●●●●●●●●●●●●●●             ┊                              
          │      ●●●●●        ┊                              
          │           ●●●     ┊                              
          │              ●    ┊                              
          │               ●   ┊                              
          │                   ┊                              
          │                ●  ┊                              
          │                   ┊                              
          │                   ┊                              
                              2  (x=2: vertical asymptote)
~~~

The left branch is below the horizontal axis and the right branch is above it. Neither branch crosses the asymptote $x=2$. The function also approaches the horizontal line $y=0$ far away from $x=2$, but the required vertical asymptote is $x=2$.

## Verification

### 1. Compare values equally close to 2

| $x$ | Distance to 2 | $f(x)$ |
| ---: | ---: | ---: |
| 1.90 | 0.10 | -10 |
| 1.99 | 0.01 | -100 |
| 2.01 | 0.01 | 100 |
| 2.10 | 0.10 | 10 |

As the distance to $2$ decreases, the absolute value becomes larger, while the sign depends on the side.

### 2. Verify using a positive distance h

For any $h>0$, points at an equal distance from $2$ can be written as $2-h$ and $2+h$:

$$
f(2-h)=\frac1{-h}=-\frac1h
$$

$$
f(2+h)=\frac1h
$$

As $h\to0^+$, the first fraction tends to $-\infty$ and the second tends to $+\infty$. This checks the one-sided limits and shows why there cannot be a two-sided limit.

**Final answers:** The left-hand limit is $-\infty$, the right-hand limit is $+\infty$, the two-sided limit does not exist, and the vertical asymptote is $x=2$.
