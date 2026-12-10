# Exercise 11 - Two Similar Surfaces

## Question

Compare the surfaces

$$
x^2+y^2-z^2=1
$$

and

$$
x^2+y^2-z^2=-1
$$

For several horizontal levels $z=c$, determine whether the cross-section exists and calculate its radius. Use the cross-sections to describe the qualitative difference between the surfaces and make sketches.

## Solution

### 1. First surface: x² + y² - z² = 1

I start with the first surface:

$$
x^2+y^2-z^2=1
$$

At a fixed height $z=c$, I replace $z$ with $c$:

$$
x^2+y^2-c^2=1
$$

Moving the constant term gives

$$
x^2+y^2=1+c^2
$$

The equation of a circle centered on the $z$-axis at height $c$ is $x^2+y^2=r^2$. Therefore, the radius of this cross-section is

$$
r_1(c)=\sqrt{1+c^2}
$$

The expression $1+c^2$ is always positive for real $c$, so **a circular cross-section exists at every height**.

For some example heights:

- At $c=0$, the radius is $1$.
- At $c=1$ or $c=-1$, the radius is $\sqrt2$.
- At $c=2$ or $c=-2$, the radius is $\sqrt5$.

The smallest radius is $1$, at $z=0$. Moving upward or downward makes the circles wider. They never shrink to a single point, so all of the circular sections join into **one connected surface**.

This surface is a **hyperboloid of one sheet**. It has a narrow waist around the plane $z=0$, rather like a cooling tower.

**Qualitative sketch:**

The diagram shows the section in the vertical plane $y=0$. The horizontal direction is $x$, the vertical direction is $z$, and the filled circles mark the curve. Rotating this profile around the $z$-axis gives the whole one-sheet surface.

~~~text
                        z ↑
   ●                    │                    ●   
    ●                   │                   ●    
      ●                 │                 ●      
        ●               │               ●        
         ●              │              ●         
           ●            │            ●           
            ●           │           ●            
             ●          │          ●             
               ●        │        ●               
                ●       │       ●                
                 ●      │      ●                 
                 ●      │      ●                 
─────────────────●──────O──────●─────────────────  x →
                 ●      │      ●                 
                 ●      │      ●                 
                ●       │       ●                
               ●        │        ●               
             ●          │          ●             
            ●           │           ●            
           ●            │            ●           
         ●              │              ●         
        ●               │               ●        
      ●                 │                 ●      
    ●                   │                   ●    
   ●                    │                    ●   
~~~

At $z=0$ the two sides are at $x=-1$ and $x=1$, representing the circle of radius $1$ around the $z$-axis. The profile becomes wider in both directions away from this waist.

### 2. Second surface: x² + y² - z² = -1

Now I use the second equation:

$$
x^2+y^2-z^2=-1
$$

At height $z=c$:

$$
x^2+y^2-c^2=-1
$$

Rearranging gives

$$
x^2+y^2=c^2-1
$$

For a real circular section, the right side must be nonnegative because $x^2+y^2$ cannot be negative.

There are three possibilities:

**Case A: $|c|>1$**

Then $c^2-1>0$, so the horizontal cross-section is a circle with radius

$$
r_2(c)=\sqrt{c^2-1}
$$

For instance, at $c=2$ or $c=-2$, its radius is $\sqrt3$.

**Case B: $|c|=1$**

Then $c^2-1=0$, so

$$
x^2+y^2=0
$$

The only possibility is $x=0$ and $y=0$. Thus the section is just **one point**, $(0,0,1)$ at $c=1$ or $(0,0,-1)$ at $c=-1$. Its radius is zero.

**Case C: $|c|<1$**

Here $c^2-1<0$. A sum of two real squares cannot be negative, so there is **no real cross-section**.

In particular, at $z=0$ the equation would become

$$
x^2+y^2=-1
$$

which has no real solution.

The surface is therefore split into two separate parts: one begins at $(0,0,1)$ and extends upward, while the other begins at $(0,0,-1)$ and extends downward. The region with $-1<z<1$ is completely empty.

This is a **hyperboloid of two sheets**.

**Qualitative sketch:**

Again I draw the vertical section $y=0$. The V symbols mark the tips of the sheets at $(0,1)$ and $(0,-1)$ in the $(x,z)$ plane. Rotating both branches around the $z$-axis gives two disconnected three-dimensional sheets.

~~~text
                        z ↑
     ●                  │                  ●     
       ●                │                ●       
         ●              │              ●         
           ●            │            ●           
            ●           │           ●            
              ●         │         ●              
                 ●      │      ●                 
                   ●    │    ●                   
                        V                        
                        │                        
                        │                        
                        │                        
────────────────────────O────────────────────────  x →
                        │                        
                        │                        
                        │                        
                        V                        
                   ●    │    ●                   
                 ●      │      ●                 
              ●         │         ●              
            ●           │           ●            
           ●            │            ●           
         ●              │              ●         
       ●                │                ●       
     ●                  │                  ●     
~~~

Notice that the sketch has no points between $z=-1$ and $z=1$. The upper and lower parts are separated.

### 3. Compare some horizontal cross-sections

| Height $z=c$ | First surface: $r_1(c)$ | Second surface: $r_2(c)$ |
| --- | --- | --- |
| $c=-2$ | $\sqrt5$ (circle) | $\sqrt3$ (circle) |
| $c=-1$ | $\sqrt2$ (circle) | $0$ (one point) |
| $c=0$ | $1$ (circle) | No real section |
| $c=1$ | $\sqrt2$ (circle) | $0$ (one point) |
| $c=2$ | $\sqrt5$ (circle) | $\sqrt3$ (circle) |

The two equations look nearly identical, but changing the right side from $1$ to $-1$ changes the geometry.

- The first surface has circles at all heights and stays connected.
- The second has circles only for $|c|>1$, single points at $c=\pm1$, and no points for $|c|<1$. This produces two disconnected sheets.
- Both surfaces are symmetric under $z$ changing to $-z$, because the equation uses $z^2$.

## Verification

### 1. Check points on the first surface

At $z=0$, the cross-section is $x^2+y^2=1$. The point $(1,0,0)$ satisfies the original equation:

$$
1^2+0^2-0^2=1
$$

At $z=2$, the predicted radius is $\sqrt5$. Using the point $(\sqrt5,0,2)$:

$$
(\sqrt5)^2+0^2-2^2=5-4=1
$$

Both points are on the first surface.

### 2. Check points on the second surface

At $z=1$, the section is the point $(0,0,1)$:

$$
0^2+0^2-1^2=-1
$$

At $z=2$, the radius is $\sqrt3$. Taking $(\sqrt3,0,2)$:

$$
(\sqrt3)^2+0^2-2^2=3-4=-1
$$

Both points are on the second surface.

### 3. Check why the middle region is empty for the second surface

If $|z|<1$, then $z^2-1<0$. However, the second surface requires

$$
x^2+y^2=z^2-1
$$

The left side is always nonnegative for real coordinates, and the right side would be negative. So there are no real points in this entire middle region.

**Final result:** The surface $x^2+y^2-z^2=1$ is a connected, one-sheet hyperboloid with horizontal circle radius $\sqrt{1+c^2}$ at every height $z=c$. The surface $x^2+y^2-z^2=-1$ is a two-sheet hyperboloid: it has circular sections of radius $\sqrt{c^2-1}$ only for $|c|>1$, single points at $c=\pm1$, and no points for $|c|<1$.
