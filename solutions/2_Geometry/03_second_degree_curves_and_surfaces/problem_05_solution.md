# Exercise 5 - Hyperbola and Asymptotes

## Question

For the hyperbola

$$
\frac{x^2}{16}-\frac{y^2}{9}=1
$$

find its intercepts with the $x$-axis and the equations of its asymptotes. Make a sketch and explain why the asymptotes describe the curve far from its center.

## Solution

### 1. Recognize the hyperbola

The standard form for a hyperbola opening left and right is

$$
\frac{x^2}{a^2}-\frac{y^2}{b^2}=1
$$

The subtraction between the squared terms tells us that this is a hyperbola. Because the positive term contains $x^2$, its branches open along the $x$-axis.

Comparing the equations:

$$
a^2=16,\qquad b^2=9
$$

So,

$$
a=4,\qquad b=3
$$

The center is $(0,0)$, since the equation has no coordinate shifts.

### 2. Find the x-axis intercepts

At an intersection with the $x$-axis, $y=0$. I substitute this into the original equation:

$$
\frac{x^2}{16}-\frac{0^2}{9}=1
$$

Therefore,

$$
x^2=16
$$

Taking both square roots:

$$
x=\pm4
$$

The intercepts are

$$
A=(-4,0),\qquad B=(4,0)
$$

These are also the vertices of the hyperbola. There are no $y$-axis intercepts: if $x=0$, the equation would become $-y^2/9=1$, which has no real solution.

### 3. Find the asymptotes

For a hyperbola of this form, the asymptote equations are

$$
y=\pm\frac{b}{a}x
$$

I substitute $a=4$ and $b=3$:

$$
y=\frac34x,\qquad y=-\frac34x
$$

Both asymptotes pass through the center $(0,0)$, with slopes $\frac34$ and $-\frac34$.

### 4. Explain the behavior far from the center

I can solve the original equation for $y^2$:

$$
\frac{y^2}{9}=\frac{x^2}{16}-1
$$

So,

$$
y^2=\frac9{16}(x^2-16)
$$

Therefore, along the branches,

$$
y=\pm\frac34\sqrt{x^2-16}
$$

For very large $|x|$, the expression $\sqrt{x^2-16}$ becomes close to $|x|$, so the branches come closer to the lines with slopes $\frac34$ and $-\frac34$.

More precisely, for $|x|>4$:

$$
|x|-\sqrt{x^2-16}=\frac{16}{|x|+\sqrt{x^2-16}}
$$

The right side approaches zero as $|x|$ increases. Multiplying it by $\frac34$ gives the vertical difference between a branch and the corresponding asymptote at the same $x$ value:

$$
\frac34\left(|x|-\sqrt{x^2-16}\right)
=\frac{12}{|x|+\sqrt{x^2-16}}
$$

This difference tends to zero as $|x|$ becomes very large.

Thus, the asymptotes show the directions followed by the branches far away from the center, even though the hyperbola does not meet the asymptote lines.

### 5. Sketch the hyperbola

I mark the center $(0,0)$ and the vertices $(-4,0)$ and $(4,0)$. Then I draw two separate branches, one opening left and one opening right. I also draw the diagonal asymptotes.

**Approximate sketch** (● = hyperbola, ◆ = vertices, · = asymptotes):

~~~text
                              y ↑
   ● ·                        │                        · ●   
     ●  ·                     │                      · ●     
        ● ·                   │                   · ●        
          ●  ·                │                 · ●          
            ●  ·              │              ·  ●            
              ●   ·           │            ·  ●              
                ●   ·         │         ·   ●                
                  ●    ·      │       ·    ●                 
                   ●     ·    │    ·     ●                   
                    ●       · │  ·      ●                    
────────────────────◆─────────┼─────────◆────────────────────  x →
                    ●       · │  ·      ●                    
                   ●     ·    │    ·     ●                   
                  ●    ·      │       ·    ●                 
                ●   ·         │         ·   ●                
              ●   ·           │            ·  ●              
            ●  ·              │              ·  ●            
          ●  ·                │                 · ●          
        ● ·                   │                   · ●        
     ●  ·                     │                      · ●     
   ● ·                        │                        · ●   
~~~

The left and right branches stay outside the region between the two vertices and get closer to the dotted diagonal lines as they extend outward.

## Verification

### 1. Check the x-axis intercepts

For $A=(-4,0)$:

$$
\frac{(-4)^2}{16}-\frac{0^2}{9}=1
$$

For $B=(4,0)$:

$$
\frac{4^2}{16}-\frac{0^2}{9}=1
$$

Both points lie on the hyperbola.

### 2. Check another point on the curve

Choose $x=5$. The equation gives

$$
\frac{25}{16}-\frac{y^2}{9}=1
$$

Hence,

$$
\frac{y^2}{9}=\frac9{16}
$$

So,

$$
y=\pm\frac94
$$

I verify $(5,\frac94)$ in the original equation:

$$
\frac{25}{16}-\frac{(9/4)^2}{9}
=\frac{25}{16}-\frac9{16}=1
$$

This provides another point for drawing the right branch. By symmetry, $(-5,\frac94)$ and their reflections across the $x$-axis are also points on the curve.

### 3. Check that the asymptotes have the correct slopes

If I substitute the line $y=\frac34x$ into the left-hand side of the hyperbola equation, I obtain

$$
\frac{x^2}{16}-\frac{(3x/4)^2}{9}
=\frac{x^2}{16}-\frac{x^2}{16}=0
$$

This is not $1$, so the asymptote is not part of the hyperbola. The same calculation works for $y=-\frac34x$ because $y$ is squared.

**Final answer:** The x-axis intercepts are $(-4,0)$ and $(4,0)$. The asymptotes are $y=\frac34x$ and $y=-\frac34x$. The hyperbola has two branches opening left and right and approaching these two lines far from the origin.
