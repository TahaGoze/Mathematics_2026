# Exercise 15 - Recognition and Sketch Without a Given Name

## Question

Consider the following equations:

$$
4x^2+9y^2-8x+36y+4=0
$$

$$
4x^2+y^2=z^2
$$

For the first equation, reduce it to canonical form, recognize the curve, state its important features, and make a sketch.

For the second equation, first examine the horizontal sections $z=c$ and the vertical sections $x=0$ and $y=0$. Pay attention to the different scales along the $x$ and $y$ directions. Only after analyzing these sections, identify the surface and make a sketch.

## Solution

### 1. First equation: reduce to canonical form

I start with the given equation:

$$
4x^2+9y^2-8x+36y+4=0
$$

Group the terms with the same variable and factor out the coefficients of the squared terms:

$$
4(x^2-2x)+9(y^2+4y)+4=0
$$

Complete each square:

$$
x^2-2x=(x-1)^2-1
$$

$$
y^2+4y=(y+2)^2-4
$$

Substituting these identities gives

$$
4((x-1)^2-1)+9((y+2)^2-4)+4=0
$$

Expand the constant terms:

$$
4(x-1)^2-4+9(y+2)^2-36+4=0
$$

Therefore,

$$
4(x-1)^2+9(y+2)^2=36
$$

Divide the whole equation by $36$:

$$
\frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1
$$

This is the canonical form.

The equation has two positive squared terms added to give $1$, so it describes an **ellipse**.

Its important features are:

- Center: $C=(1,-2)$.
- Horizontal semiaxis: $a=\sqrt9=3$.
- Vertical semiaxis: $b=\sqrt4=2$.
- Longer axis: horizontal, because $a>b$.
- Full axis lengths: $6$ horizontally and $4$ vertically.
- Left and right vertices: $(-2,-2)$ and $(4,-2)$.
- Bottom and top points: $(1,-4)$ and $(1,0)$.
- It is symmetric about the lines $x=1$ and $y=-2$.

The foci are on the horizontal line through the center. Since

$$
f^2=a^2-b^2=9-4=5
$$

their coordinates are $(1-\sqrt5,-2)$ and $(1+\sqrt5,-2)$.

**Sketch of the ellipse** (approximate coordinate plot; C is its center, O is the coordinate origin, and the dots show the ellipse):

~~~text
            y ↑
            │                    
            │                    
────────────O───●────────────────   x →
        ●   │           ●        
      ●     │             ●      
    ●       │               ●    
    ●       │   C           ●    
    ●       │               ●    
      ●     │             ●      
        ●   │           ●        
            │   ●                
            │                    
            │                    
~~~

The ellipse is shifted one unit to the right and two units downward from the origin, and it is wider horizontally.

### 2. Second equation: analyze the sections before naming the surface

Now examine

$$
4x^2+y^2=z^2
$$

#### Horizontal sections z = c

For any fixed $z=c$:

$$
4x^2+y^2=c^2
$$

If $c\neq0$, dividing by $c^2$ gives

$$
\frac{x^2}{c^2/4}+\frac{y^2}{c^2}=1
$$

This is an ellipse in the plane $z=c$, centered at $(0,0,c)$, with semiaxes

$$
a_x=\frac{|c|}{2},\qquad a_y=|c|
$$

The $y$ semiaxis is twice the length of the $x$ semiaxis. This difference is important: the horizontal sections are **ellipses, not circles**.

When $c=0$:

$$
4x^2+y^2=0
$$

Both terms are nonnegative, so the only real solution is $x=0$, $y=0$. Thus the section at $z=0$ is one point, $(0,0,0)$.

For example, at $z=2$, the section is

$$
4x^2+y^2=4
$$

or

$$
\frac{x^2}{1}+\frac{y^2}{4}=1
$$

Its semiaxes are $1$ in the $x$ direction and $2$ in the $y$ direction, with endpoints $(\pm1,0,2)$ and $(0,\pm2,2)$.

#### Vertical section x = 0

Substitute $x=0$ into the equation:

$$
y^2=z^2
$$

Factor the difference of two squares:

$$
(y-z)(y+z)=0
$$

So the section consists of two straight lines:

$$
y=z,\qquad y=-z
$$

In the $yz$-plane, these lines cross at the origin.

#### Vertical section y = 0

Substituting $y=0$ gives

$$
4x^2=z^2
$$

Taking both signs:

$$
z=2x,\qquad z=-2x
$$

These are two straight lines in the $xz$-plane, also meeting at the origin.

The difference in slope matches the horizontal semiaxes: at the same height $|z|$, the extent in $x$ is $|z|/2$, while the extent in $y$ is $|z|$.

#### Identify the surface from these sections

The horizontal sections are ellipses which get larger as $|z|$ increases, while both vertical sections consist of intersecting straight lines. The two halves meet only at the origin.

Therefore, the equation represents an **elliptic double cone**, with one half extending upward and the other downward along the $z$-axis.

Unlike a circular cone, this surface is narrower in the $x$ direction and wider in the $y$ direction.

#### Sketches of the second surface

A qualitative surface description can be drawn using two vertical profiles and a horizontal elliptical slice. Together these views show the shape and its unequal horizontal scales.

**Profile in the xz-plane (y = 0):** The horizontal direction is $x$. At $z=2$, the two boundary points have $x=\pm1$.

~~~text
              z ↑
        ●     │     ●        
         ●    │    ●         
          ●   │   ●          
           ●  │  ●           
            ● │ ●            
             ●│●             
──────────────V──────────────  horizontal x →
             ●│●             
            ● │ ●            
           ●  │  ●           
          ●   │   ●          
         ●    │    ●         
        ●     │     ●        
~~~

**Profile in the yz-plane (x = 0):** The horizontal direction is $y$. At $z=2$, the two boundary points have $y=\pm2$, so this profile is wider.

~~~text
              z ↑
  ●           │           ●  
    ●         │         ●    
      ●       │       ●      
        ●     │     ●        
          ●   │   ●          
            ● │ ●            
──────────────V──────────────  horizontal y →
            ● │ ●            
          ●   │   ●          
        ●     │     ●        
      ●       │       ●      
    ●         │         ●    
  ●           │           ●  
~~~

**Horizontal slice at z = 2:** This is the ellipse $x^2+y^2/4=1$.

~~~text
            y ↑
            │            
            │            
            ●            
        ●   │   ●        
       ●    │    ●       
      ●     │     ●      
     ●      │      ●     
     ●      │      ●     
    ●       │       ●    
    ●       │       ●    
────●───────O───────●────  x →
    ●       │       ●    
    ●       │       ●    
     ●      │      ●     
     ●      │      ●     
      ●     │     ●      
       ●    │    ●       
        ●   │   ●        
            ●            
            │            
            │            
~~~

Here V marks the common vertex $(0,0,0)$ in the vertical views; the dots mark the cross-sectional curves. The overall three-dimensional surface is obtained by following the expanding elliptical slices above and below that vertex. These are qualitative sketches, with the displayed horizontal and vertical units not necessarily at the same text scale.

## Verification

### 1. Check the first equation using points on the ellipse

For the right vertex $(4,-2)$, substitute into the original equation:

$$
4(4)^2+9(-2)^2-8(4)+36(-2)+4
$$

$$
=64+36-32-72+4=0
$$

For the top point $(1,0)$:

$$
4(1)^2+9(0)^2-8(1)+36(0)+4=4-8+4=0
$$

Both points satisfy the original equation.

The center $C=(1,-2)$ gives a left-hand side of $-36$, not zero, which is correct because the center is inside the ellipse, not on its boundary.

### 2. Check points on the second surface

At $z=2$, the horizontal section has semiaxes $1$ and $2$.

For $P=(1,0,2)$:

$$
4(1)^2+0^2=4=2^2
$$

For $Q=(0,2,2)$:

$$
4(0)^2+2^2=4=2^2
$$

For a point on the lower half, $R=(0,-2,-2)$:

$$
4(0)^2+(-2)^2=4=(-2)^2
$$

All three satisfy the surface equation.

For the vertical section $y=0$, $(1,0,2)$ and $(1,0,-2)$ both satisfy $z=\pm2x$, so its two straight lines are verified. For the section $x=0$, $(0,2,2)$ and $(0,2,-2)$ both satisfy $y=\pm z$.

**Final answers:** The first equation is an ellipse with canonical form $\frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1$, center $(1,-2)$ and semiaxes $3$ and $2$. The second equation represents an elliptic double cone, with horizontal ellipse semiaxes $|c|/2$ and $|c|$ at $z=c$ and straight-line vertical sections.
