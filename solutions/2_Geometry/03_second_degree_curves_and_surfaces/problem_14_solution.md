# Exercise 14 - Cone and Cylinder

## Question

Compare the surfaces

$$
x^2+y^2=z^2
$$

and

$$
x^2+y^2=4
$$

For each surface, describe the cross-sections with the planes $z=c$, $x=0$, and $y=0$. Make a sketch of each surface. Explain why the radius of a horizontal cross-section depends on $z$ in the first equation but stays constant in the second.

## Solution

### 1. First surface: the cone

Start with

$$
x^2+y^2=z^2
$$

#### Horizontal cross-section z = c

For a fixed height $z=c$, substitute $c$ for $z$:

$$
x^2+y^2=c^2
$$

A horizontal circle centered on the $z$-axis has the equation $x^2+y^2=r^2$. Therefore,

$$
r^2=c^2
$$

Since a radius cannot be negative,

$$
r=|c|
$$

This means:

- If $c=0$, the section is just the point $(0,0,0)$ (radius $0$).
- If $c>0$, the section is a circle of radius $c$, centered at $(0,0,c)$.
- If $c<0$, the section is a circle of radius $-c=|c|$, centered at $(0,0,c)$.

For example, the radii at $z=1$, $z=2$, and $z=-2$ are $1$, $2$, and $2$.

#### Vertical cross-section x = 0

Substitute $x=0$:

$$
y^2=z^2
$$

Factoring gives

$$
(y-z)(y+z)=0
$$

Hence there are two straight lines in the $yz$-plane:

$$
y=z,\qquad y=-z
$$

They meet at the origin.

#### Vertical cross-section y = 0

Substitute $y=0$:

$$
x^2=z^2
$$

Therefore, in the $xz$-plane:

$$
x=z,\qquad x=-z
$$

These are also two straight lines meeting at the origin.

#### Sketch of the cone

The following is a qualitative front view of the cross-section in the plane $y=0$, with $x$ horizontal and $z$ vertical. The marked points show the two straight lines $x=\pm z$. Rotating this V-shaped upper part and inverted V-shaped lower part around the $z$-axis produces the full surface.

~~~text
       z ↑
 ●     │     ●   z=3
  ●    │    ●    z=2.5
   ●   │   ●     z=2
    ●  │  ●      z=1.5
     ● │ ●       z=1
      ●│●        z=0.5
───────V───────  x →
      ●│●        z=-0.5
     ● │ ●       z=-1
    ●  │  ●      z=-1.5
   ●   │   ●     z=-2
  ●    │    ●    z=-2.5
 ●     │     ●   z=-3
~~~

Here V marks the vertex at the origin. There are **two cones joined at one vertex**: one opens upward and the other opens downward. The surface is called a **double circular cone**.

### 2. Second surface: the cylinder

Now consider

$$
x^2+y^2=4
$$

#### Horizontal cross-section z = c

There is no $z$ term in the equation. For any fixed value $z=c$, the section is still

$$
x^2+y^2=4
$$

Thus,

$$
r=\sqrt4=2
$$

Every horizontal cross-section is a circle of radius $2$, centered at $(0,0,c)$. This is true for every real value of $c$, including $0$, positive values, and negative values.

#### Vertical cross-section x = 0

Substitute $x=0$:

$$
y^2=4
$$

Therefore,

$$
y=2,\qquad y=-2
$$

These are two **parallel vertical lines** in the $yz$-plane. The coordinate $z$ can take any real value.

#### Vertical cross-section y = 0

Substitute $y=0$:

$$
x^2=4
$$

Therefore,

$$
x=2,\qquad x=-2
$$

Again, these are two parallel vertical lines, this time in the $xz$-plane.

#### Sketch of the cylinder

The following is a qualitative front view of the section in the plane $y=0$. The sides $x=\pm2$ are vertical. Rotating this profile around the $z$-axis gives a circular cylinder, extending without a top or bottom limit.

~~~text
       z ↑
   ●   │   ●     z=3
   ●   │   ●     z=2.5
   ●   │   ●     z=2
   ●   │   ●     z=1.5
   ●   │   ●     z=1
   ●   │   ●     z=0.5
───●───O───●───  x →
   ●   │   ●     z=-0.5
   ●   │   ●     z=-1
   ●   │   ●     z=-1.5
   ●   │   ●     z=-2
   ●   │   ●     z=-2.5
   ●   │   ●     z=-3
~~~

Here O marks the origin. The cylinder is the same width at every height.

### 3. Why the radii behave differently

For the cone, the horizontal equation is

$$
x^2+y^2=c^2
$$

Its radius is $|c|$. The distance from the $z$-axis must change with the height, because the right-hand side depends on $z$.

For the cylinder, the horizontal equation is

$$
x^2+y^2=4
$$

Its radius is always $2$. Since the right-hand side is a constant and does not contain $z$, changing the height has no effect on the radius.

| Feature | Cone | Cylinder |
| --- | --- | --- |
| Equation | $x^2+y^2=z^2$ | $x^2+y^2=4$ |
| Section $z=c$ | Circle radius $|c|$ (point if $c=0$) | Circle radius $2$ |
| Section $x=0$ | Two intersecting lines $y=\pm z$ | Two parallel lines $y=\pm2$ |
| Section $y=0$ | Two intersecting lines $x=\pm z$ | Two parallel lines $x=\pm2$ |
| Overall shape | Double cone meeting at the origin | Circular cylinder of constant radius |

## Verification

### 1. Check points on the cone

At height $z=2$, the expected radius is $2$. The point $(2,0,2)$ satisfies the original equation:

$$
2^2+0^2=2^2=4
$$

At height $z=-2$, the point $(0,-2,-2)$ also satisfies it:

$$
0^2+(-2)^2=(-2)^2=4
$$

At $z=0$, the equation requires $x^2+y^2=0$. For real $x$ and $y$, this forces $x=y=0$, so the horizontal section really is a single point.

### 2. Check points on the cylinder

The points $(2,0,0)$, $(2,0,3)$, and $(2,0,-3)$ all satisfy

$$
2^2+0^2=4
$$

They have different heights but the same distance $2$ from the $z$-axis. This confirms the constant radius.

### 3. Check the vertical sections

For the cone in the plane $x=0$, the point $(0,1,1)$ satisfies

$$
0^2+1^2=1^2
$$

The point $(0,-1,1)$ satisfies it as well, showing the two different lines $y=z$ and $y=-z$.

For the cylinder in the plane $x=0$, the point $(0,2,5)$ satisfies

$$
0^2+2^2=4
$$

The same is true for $(0,-2,5)$. These points lie on the two parallel lines $y=2$ and $y=-2$.

**Final result:** The first equation represents a double cone, with circular horizontal sections of radius $|c|$ and intersecting straight-line vertical sections. The second represents a circular cylinder, with radius $2$ at all heights and parallel straight-line vertical sections.
