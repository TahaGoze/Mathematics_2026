# Exercise 3 - Ellipse

## Question

For the ellipse

$$
\frac{x^2}{25}+\frac{y^2}{9}=1
$$

find the semiaxis lengths and the intercepts with both coordinate axes. Make a sketch and explain which direction the ellipse is stretched more and how the equation shows it.

## Solution

### 1. Identify the standard form

For an ellipse centered at the origin with axes along the coordinate axes, the standard equation is

$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}=1
$$

The given equation has two positive squared terms added together, which identifies an ellipse.

By comparing the denominators,

$$
a^2=25,\qquad b^2=9
$$

I take the positive square roots because semiaxis lengths are positive:

$$
a=\sqrt{25}=5,\qquad b=\sqrt9=3
$$

Therefore, the horizontal semiaxis is $5$ units and the vertical semiaxis is $3$ units.

The center is $(0,0)$ because there are no shifts inside the squared terms.

### 2. Find the x-axis intercepts

Points on the $x$-axis have $y=0$. I substitute this into the equation:

$$
\frac{x^2}{25}+\frac{0^2}{9}=1
$$

So,

$$
x^2=25
$$

Hence,

$$
x=\pm5
$$

The $x$-axis intercepts are

$$
(-5,0),\qquad (5,0)
$$

### 3. Find the y-axis intercepts

Points on the $y$-axis have $x=0$. I substitute this value:

$$
\frac{0^2}{25}+\frac{y^2}{9}=1
$$

This gives

$$
y^2=9
$$

Therefore,

$$
y=\pm3
$$

The $y$-axis intercepts are

$$
(0,-3),\qquad (0,3)
$$

### 4. Determine the longer axis

The horizontal semiaxis is $5$, while the vertical semiaxis is $3$.

Because $5>3$, the ellipse is stretched more along the **x-axis**. This is visible from the larger denominator $25$ below $x^2$: it allows the $x$ coordinate to reach $5$ or $-5$, while the $y$ coordinate reaches only $3$ or $-3$.

The full horizontal axis has length $2\cdot5=10$. The full vertical axis has length $2\cdot3=6$.

### 5. Sketch the ellipse

I mark the center $(0,0)$ and the four intercepts $(-5,0)$, $(5,0)$, $(0,-3)$ and $(0,3)$, then connect them with a smooth oval. The shape is symmetric about both axes.

**Approximate sketch (● marks the curve; not a precise-scale drawing):**

~~~text
                        y ↑
                        │                        
                        │                        
                        ●                        
             ●          │          ●             
         ●              │              ●         
       ●                │                ●       
     ●                  │                  ●     
    ●                   │                   ●    
────●───────────────────┼───────────────────●────  x →
    ●                   │                   ●    
     ●                  │                  ●     
       ●                │                ●       
         ●              │              ●         
             ●          │          ●             
                        ●                        
                        │                        
                        │                        
~~~

The longest direction is left to right. The top and bottom points are at $y=3$ and $y=-3$.

## Verification

I check all four intercepts by substituting them into the original equation.

**At $(5,0)$ and $(-5,0)$:**

$$
\frac{(\pm5)^2}{25}+\frac{0^2}{9}=\frac{25}{25}=1
$$

**At $(0,3)$ and $(0,-3)$:**

$$
\frac{0^2}{25}+\frac{(\pm3)^2}{9}=\frac99=1
$$

So all four intercepts lie on the ellipse.

As another check, I choose $x=3$:

$$
\frac{3^2}{25}+\frac{y^2}{9}=1
$$

$$
\frac{y^2}{9}=1-\frac9{25}=\frac{16}{25}
$$

Therefore,

$$
y^2=\frac{144}{25},\qquad y=\pm\frac{12}{5}
$$

Substituting $(3,\frac{12}{5})$:

$$
\frac9{25}+\frac{(12/5)^2}{9}=\frac9{25}+\frac{16}{25}=1
$$

This confirms the equation and the expected shape.

**Final result:** The ellipse is centered at $(0,0)$, has horizontal semiaxis $5$ and vertical semiaxis $3$, and intersects the axes at $(\pm5,0)$ and $(0,\pm3)$. It is longer along the $x$-axis.
