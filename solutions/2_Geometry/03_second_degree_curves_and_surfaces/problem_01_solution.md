# Exercise 1 - Recognizing Curves from Canonical Form

## Question

Identify each of the following curves:

$$
x^2+y^2=9
$$

$$
\frac{x^2}{16}+\frac{y^2}{9}=1
$$

$$
y^2=8x
$$

$$
\frac{x^2}{9}-\frac{y^2}{4}=1
$$

For every equation, explain how to recognize the curve from its form, give its most important features, and make a sketch.

## Solution

### 1. Circle: x² + y² = 9

The standard equation for a circle centered at the origin is

$$
x^2+y^2=r^2
$$

Both squared terms have the same positive coefficient, and they are added. This tells me that the first curve is a **circle**.

Comparing with the standard form:

$$
r^2=9,\qquad r=3
$$

Important features:

- Center: $(0,0)$.
- Radius: $3$; diameter: $6$.
- Intercepts: $(3,0)$, $(-3,0)$, $(0,3)$, and $(0,-3)$.
- Symmetric about both coordinate axes.

**Sketch (coordinate axes shown; approximate):**

~~~text
                    y ↑
                    │                    
                    │                    
                    ●                    
             ●      │      ●             
           ●        │        ●           
          ●         │         ●          
         ●          │          ●         
        ●           │           ●        
────────●───────────┼───────────●────────  x →
        ●           │           ●        
         ●          │          ●         
          ●         │         ●          
           ●        │        ●           
             ●      │      ●             
                    ●                    
                    │                    
                    │                    
~~~

The four intercepts mark the left, right, top, and bottom of the circle.

### 2. Ellipse: x²/16 + y²/9 = 1

An ellipse centered at the origin with axes along the coordinates has the standard equation

$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}=1
$$

There are two positive squared terms, but their denominators are different. This gives an **ellipse**, not a circle.

For this equation,

$$
a^2=16,\qquad b^2=9
$$

Therefore,

$$
a=4,\qquad b=3
$$

Important features:

- Center: $(0,0)$.
- Horizontal semiaxis: $4$; vertical semiaxis: $3$.
- Full axis lengths: $8$ horizontally and $6$ vertically.
- Vertices on the longer axis: $(-4,0)$ and $(4,0)$.
- Other axis intercepts: $(0,-3)$ and $(0,3)$.
- It is more stretched along the $x$-axis because $16$ is larger than $9$.

If the foci are needed, their distance from the center is

$$
c=\sqrt{a^2-b^2}=\sqrt{16-9}=\sqrt7
$$

So the foci are $(\sqrt7,0)$ and $(-\sqrt7,0)$.

**Sketch (approximate):**

~~~text
                    y ↑
                    │                    
                    │                    
                    ●                    
             ●      │      ●             
          ●         │         ●          
        ●           │           ●        
       ●            │            ●       
       ●            │            ●       
───────●────────────┼────────────●───────  x →
       ●            │            ●       
       ●            │            ●       
        ●           │           ●        
          ●         │         ●          
             ●      │      ●             
                    ●                    
                    │                    
                    │                    
~~~

### 3. Parabola: y² = 8x

The standard form for a parabola opening right or left is

$$
y^2=4px
$$

Only $y$ is squared, while $x$ is to the first power. This identifies a **parabola**.

Comparing with the given equation:

$$
4p=8
$$

Thus,

$$
p=2
$$

Important features:

- Vertex: $(0,0)$.
- Axis of symmetry: $y=0$, the $x$-axis.
- Opening direction: right, because the coefficient of $x$ is positive.
- Focus: $(2,0)$.
- Directrix: $x=-2$.
- The only axis intercept is $(0,0)$.

For example, when $x=2$:

$$
y^2=8\cdot2=16
$$

$$
y=4\quad \text{or}\quad y=-4
$$

Thus, the parabola contains $(2,4)$ and $(2,-4)$.

**Sketch (approximate):**

~~~text
    y ↑
    │                        ●           
    │                    ●               
    │                 ●                  
    │              ●                     
    │            ●                       
    │         ●                          
    │       ●                            
    │     ●                              
    │    ●                               
    │  ●                                 
    │ ●                                  
    │●                                   
    │●                                   
    ●                                    
────●────────────────────────────────────  x →
    ●                                    
    │●                                   
    │●                                   
    │ ●                                  
    │  ●                                 
    │    ●                               
    │     ●                              
    │       ●                            
    │         ●                          
    │            ●                       
    │              ●                     
    │                 ●                  
    │                    ●               
    │                        ●           
~~~

The curve starts at the origin and opens to the right, with upper and lower parts symmetric about the $x$-axis.

### 4. Hyperbola: x²/9 - y²/4 = 1

A hyperbola centered at the origin with a horizontal transverse axis has the standard equation

$$
\frac{x^2}{a^2}-\frac{y^2}{b^2}=1
$$

The main clue is the **minus sign between the squared terms**. This tells me the curve is a **hyperbola**.

For the given equation,

$$
a^2=9,\qquad b^2=4
$$

Therefore,

$$
a=3,\qquad b=2
$$

Important features:

- Center: $(0,0)$.
- Two branches opening left and right, because the $x^2$ term is positive.
- Vertices: $(-3,0)$ and $(3,0)$.
- Intercepts with the $x$-axis: $(-3,0)$ and $(3,0)$.
- No intercepts with the $y$-axis, since $x=0$ would give a negative square equal to $1$.
- Asymptotes:

$$
y=\frac23x,\qquad y=-\frac23x
$$

For completeness, the distance to either focus is

$$
c=\sqrt{a^2+b^2}=\sqrt{9+4}=\sqrt{13}
$$

The foci are $(\sqrt{13},0)$ and $(-\sqrt{13},0)$.

**Sketch (approximate; the branches approach the two asymptotes):**

~~~text
                      y ↑
   ●                  │                  ●   
      ●               │               ●      
         ●            │            ●         
           ●          │          ●           
              ●       │       ●              
               ●      │      ●               
────────────────●─────┼─────●────────────────  x →
               ●      │      ●               
              ●       │       ●              
           ●          │          ●           
         ●            │            ●         
      ●               │               ●      
   ●                  │                  ●   
~~~

The two separate branches have their closest points to the origin at $x=-3$ and $x=3$.

### How to recognize the four forms

- **Circle:** $x^2$ and $y^2$ are added with equal coefficients.
- **Ellipse:** two positive squared terms are added with different axis lengths.
- **Parabola:** one coordinate is squared and the other is linear.
- **Hyperbola:** the squared terms have opposite signs.

## Verification

I check one important point on every curve.

**Circle:** Using $(0,3)$:

$$
0^2+3^2=9
$$

**Ellipse:** Using $(4,0)$:

$$
\frac{4^2}{16}+\frac{0^2}{9}=1+0=1
$$

**Parabola:** Using $(2,4)$:

$$
4^2=16=8\cdot2
$$

**Hyperbola:** Using $(3,0)$:

$$
\frac{3^2}{9}-\frac{0^2}{4}=1-0=1
$$

I can also check an off-axis point on the hyperbola. Take $x=3\sqrt2$ and $y=2$:

$$
\frac{(3\sqrt2)^2}{9}-\frac{2^2}{4}=2-1=1
$$

All five substitutions agree with the original equations. The intercepts and the plotted shapes also match the four standard forms.

**Final result:** The curves are a circle of radius $3$, an ellipse with semiaxes $4$ and $3$, a right-opening parabola with $p=2$, and a left-right hyperbola with $a=3$ and $b=2$.
