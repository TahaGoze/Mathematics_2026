# Exercise 10 - Paraboloids

## Question

Compare the two surfaces

$$
z=x^2+y^2
$$

and

$$
z=x^2-y^2
$$

For each surface, describe the cross-sections when $x=0$, when $y=0$, and when $z=c$ for a constant $c$. Then make a qualitative sketch showing its shape.

## Solution

### 1. Surface A: z = x² + y²

This is an **elliptic paraboloid** (in this case, a circular paraboloid). It looks like a bowl that opens upward.

#### Cross-section x = 0

Substituting $x=0$ gives

$$
z=0^2+y^2=y^2
$$

In the $yz$-plane, this is a parabola opening upward. Its vertex is $(y,z)=(0,0)$.

#### Cross-section y = 0

Substituting $y=0$ gives

$$
z=x^2+0^2=x^2
$$

In the $xz$-plane, this is also a parabola opening upward with vertex at the origin.

Both vertical cross-sections have the same shape, which shows that the surface rises in both the $x$ and $y$ directions.

#### Horizontal cross-section z = c

At a fixed height $z=c$:

$$
c=x^2+y^2
$$

Or,

$$
x^2+y^2=c
$$

There are three possibilities:

- If $c>0$, the section is a circle of radius $\sqrt c$, centered at $(0,0,c)$.
- If $c=0$, the only point is $(0,0,0)$.
- If $c<0$, there are no real points because $x^2+y^2$ cannot be negative.

The circles grow as $c$ increases, so the bowl becomes wider as we move upward.

**Qualitative sketch:**

~~~text
     z = x² + y²       (upward bowl)

                     z ↑
               ______________
             /                \
            /    ________      \
            \   /        \     /
             \  \________/    /
              \              /
                \          /
                  \__O___/
                     |
                O = (0,0,0)

    Vertical sections:        Horizontal z=c>0:
    z=x² and z=y²             x²+y²=c

          z ↑                    y ↑
       *  |  *                .-------.
        * | *               .'         '.
         *|*               (      O      ) → x
    ------O------→ x,y      '.         .'
                               '-------'
~~~

The vertical curves open upward, and the horizontal curves are circles.

### 2. Surface B: z = x² - y²

This is a **hyperbolic paraboloid**, usually called a **saddle surface**.

Unlike the bowl, it curves upward in one direction and downward in the perpendicular direction.

#### Cross-section x = 0

Substituting $x=0$ gives

$$
z=0^2-y^2=-y^2
$$

In the $yz$-plane, this is a parabola opening **downward**. The highest point of this particular vertical section is the origin.

#### Cross-section y = 0

Substituting $y=0$ gives

$$
z=x^2-0^2=x^2
$$

In the $xz$-plane, this is a parabola opening **upward**.

The opposite opening directions are the main reason the surface has a saddle shape. The origin is a saddle point, not a highest or lowest point of the whole surface.

#### Horizontal cross-section z = c

At a fixed height $z=c$:

$$
c=x^2-y^2
$$

Or,

$$
x^2-y^2=c
$$

The result depends on the sign of $c$:

**If $c>0$:**

$$
\frac{x^2}{c}-\frac{y^2}{c}=1
$$

This is a hyperbola whose two separate branches open in the positive and negative $x$ directions, with vertices $(-\sqrt c,0)$ and $(\sqrt c,0)$ in the horizontal plane.

**If $c<0$:** Let $k=-c$, so $k>0$. Then

$$
x^2-y^2=-k
$$

Rearranging and dividing by $k$:

$$
\frac{y^2}{k}-\frac{x^2}{k}=1
$$

This is a hyperbola whose two separate branches open in the positive and negative $y$ directions, with vertices $(0,-\sqrt k)$ and $(0,\sqrt k)$, where $k=-c>0$.

**If $c=0$:**

$$
x^2-y^2=0
$$

Factoring the difference of two squares:

$$
(x-y)(x+y)=0
$$

Hence, the section consists of two intersecting straight lines:

$$
y=x,\qquad y=-x
$$

**Qualitative sketch of the vertical sections:**

~~~text
         z = x² - y²       (saddle)

       Along x: upward      Along y: downward

              z ↑                 z ↑
           *  |  *                |
            * | *           ------O------→ y
             *|*                  * *
       -------O------→ x         *   *
                                 *     *

       The two perpendicular vertical sections
       curve in opposite directions.
~~~

**Horizontal sections in the xy-plane:**

For $c>0$, the hyperbola $x^2-y^2=c$ has two **separate, curved branches** opening left and right. Their vertices are $(-\sqrt c,0)$ and $(\sqrt c,0)$.

Here is the section at $c=1$, where the vertices are $(-1,0)$ and $(1,0)$:

~~~text
                y ↑
●               │               ●
 ●              │              ● 
   ●            │            ●   
     ●          │          ●     
       ●        │        ●       
         ●      │      ●         
          ●     │     ●          
            ●   │   ●            
────────────V───O───V────────────  x →
            ●   │   ●            
          ●     │     ●          
         ●      │      ●         
       ●        │        ●       
     ●          │          ●     
   ●            │            ●   
 ●              │              ● 
●               │               ●
~~~

For $c<0$, the hyperbola opens **up and down** instead. Its vertices are $(0,-\sqrt{-c})$ and $(0,\sqrt{-c})$.

Here is the section at $c=-1$, where the vertices are $(0,-1)$ and $(0,1)$:

~~~text
                y ↑
●●              │              ●●
  ●●            │            ●●  
    ●●          │          ●●    
      ●●        │        ●●      
        ●●●     │     ●●●        
           ●●   │   ●●           
             ●●●V●●●             
                │                
────────────────O────────────────  x →
                │                
              ●●V●●              
           ●●●  │  ●●●           
        ●●●     │     ●●●        
      ●●        │        ●●      
    ●●          │          ●●    
  ●●            │            ●●  
●●              │              ●●
~~~

Only when $c=0$ does the horizontal section consist of two crossing straight lines, $y=x$ and $y=-x$:

~~~text
                y ↑
×               │               ×
  ×             │             ×  
    ×           │           ×    
      ×         │         ×      
        ×       │       ×        
          ×     │     ×          
            ×   │   ×            
              × │ ×              
────────────────O────────────────  x →
              × │ ×              
            ×   │   ×            
          ×     │     ×          
        ×       │       ×        
      ×         │         ×      
    ×           │           ×    
  ×             │             ×  
×               │               ×
~~~

In the horizontal sketches, ● marks the curves, V marks a hyperbola vertex, × marks either of the crossing lines, and O marks the origin. They are approximate coordinate plots, not precise-scale drawings.

The bowl and saddle have different shapes. For the saddle, the two vertical parabolas bend in opposite directions, and its horizontal sections switch between left-right hyperbolas, crossing lines at zero, and up-down hyperbolas. Unlike the cases $c=1$ and $c=-1$, the lines at $c=0$ really do intersect.

### 3. Comparison

| Feature | $z=x^2+y^2$ | $z=x^2-y^2$ |
| --- | --- | --- |
| Surface type | Elliptic paraboloid (bowl) | Hyperbolic paraboloid (saddle) |
| Section $x=0$ | $z=y^2$, opens up | $z=-y^2$, opens down |
| Section $y=0$ | $z=x^2$, opens up | $z=x^2$, opens up |
| Section $z=c>0$ | Circle | Hyperbola opening along $x$ |
| Section $z=0$ | One point | Two crossing lines |
| Section $z=c<0$ | No real points | Hyperbola opening along $y$ |
| At the origin | Minimum | Saddle point |

## Verification

### 1. Check the first surface

For the point $(1,0,1)$:

$$
x^2+y^2=1^2+0^2=1=z
$$

For $(0,1,1)$:

$$
x^2+y^2=0^2+1^2=1=z
$$

For $(1,1,2)$:

$$
x^2+y^2=1+1=2=z
$$

These examples show the surface rising from $z=0$ in both horizontal directions.

For the horizontal section $z=4$, the equation becomes

$$
x^2+y^2=4
$$

The points $(2,0,4)$ and $(0,2,4)$ satisfy it. This confirms that the section is a circle of radius $2$.

### 2. Check the second surface

For $(1,0,1)$:

$$
x^2-y^2=1^2-0^2=1=z
$$

For $(0,1,-1)$:

$$
x^2-y^2=0^2-1^2=-1=z
$$

Thus, the surface rises along $x$ but falls along $y$.

For $(1,1,0)$:

$$
x^2-y^2=1^2-1^2=0=z
$$

This point lies on the crossing lines of the horizontal section $z=0$.

For a positive horizontal level $c=1$, the point $(1,0,1)$ works. For a negative level $c=-1$, the point $(0,1,-1)$ works. These confirm the two different directions of the hyperbola branches.

**Final result:** The first surface is an upward-opening bowl with upward parabolic vertical sections and circular horizontal sections. The second is a saddle with one upward and one downward parabolic vertical section, hyperbolic horizontal sections when $c\neq0$, and two crossing lines when $c=0$.
