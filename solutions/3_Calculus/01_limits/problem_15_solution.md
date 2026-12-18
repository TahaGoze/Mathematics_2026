# Exercise 15 - Observation Versus Proof

## Question

Choose one sequence and one function from this set. For the sequence, compute several values as $n$ increases. For the function, prepare a table of values approaching the limit point from both the left and the right.

Sketch the behavior of both objects. Compare the numerical observations with the analytical limits, and explain why a finite number of calculations or a sketch alone cannot prove that a limit exists.

## Solution

I choose the geometric sequence $(2/3)^n$ from Exercise 4 and the rational function $(x^2-4x+3)/(x-3)$ from Exercise 7.

### Part A. Sequence from Exercise 4

Consider the sequence

$$
a_n=\left(\frac23\right)^n
$$

#### 1. Numerical observations

| $n$ | $a_n$ (approximately) |
| ---: | ---: |
| $1$ | $0.666667$ |
| $2$ | $0.444444$ |
| $3$ | $0.296296$ |
| $4$ | $0.197531$ |
| $5$ | $0.131687$ |
| $10$ | $0.017342$ |
| $20$ | $0.000301$ |
| $30$ | $0.000005$ |

The terms are positive and decrease toward zero.

#### 2. Sketch of the sequence

This is a plot of discrete points at integer values $n=1,\ldots,10$. The vertical positions are rounded to the nearest $0.1$ to make the ASCII sketch readable; points drawn on the bottom row are still strictly positive in the actual sequence.

~~~text
0.7 | ●                                      
0.6 |                                        
0.5 |                                        
0.4 |     ●                                  
0.3 |         ●                              
0.2 |             ●                          
0.1 |                 ●   ●   ●              
0.0 |                             ●   ●   ●  
    +────────────────────────────────────────→ n
      1   2   3   4   5   6   7   8   9  10  
~~~

The dots get closer to the horizontal axis as the index increases.

#### 3. Analytical proof

Since $3/2=1+1/2$, Bernoulli's inequality gives

$$
\left(\frac32\right)^n=\left(1+\frac12\right)^n\ge1+\frac n2
$$

for all positive integers $n$.

Taking positive reciprocals reverses the inequality:

$$
0<\left(\frac23\right)^n\le\frac1{1+n/2}
$$

The upper bound approaches $0$ as $n\to\infty$:

$$
\lim_{n\to\infty}\frac1{1+n/2}=0
$$

By the squeeze theorem,

$$
\lim_{n\to\infty}\left(\frac23\right)^n=0
$$

This works for every positive integer $n$, not only those in the table.

### Part B. Function from Exercise 7

Now consider

$$
f(x)=\frac{x^2-4x+3}{x-3},\qquad x\ne3
$$

We want the limit as $x\to3$.

#### 1. Numerical values from both sides

| $x<3$ | $f(x)$ | $x>3$ | $f(x)$ |
| ---: | ---: | ---: | ---: |
| $2.9$ | $1.9$ | $3.1$ | $2.1$ |
| $2.99$ | $1.99$ | $3.01$ | $2.01$ |
| $2.999$ | $1.999$ | $3.001$ | $2.001$ |

The values approach $2$ as $x$ approaches $3$ from either side.

#### 2. Sketch near x = 3

For $x\ne3$, this function follows the line $y=x-1$, but the original fraction is undefined at $x=3$. The symbol O in the plot is an open circle at the missing point $(3,2)$; filled points belong to the function. The plot is a local coordinate sketch and does not include any point at $x=3$.

~~~text
2.5 |                               ● 
2.4 |                            ●    
2.3 |                         ●       
2.2 |                      ●          
2.1 |                   ●             
2.0 |                ○                
1.9 |             ●                   
1.8 |          ●                      
1.7 |       ●                         
1.6 |    ●                            
1.5 | ●                               
    +─────────────────────────────────→ x
       2.5           3.0           3.5
~~~

#### 3. Analytical proof

The numerator factors as

$$
x^2-4x+3=(x-1)(x-3)
$$

For $x\ne3$, we can cancel the common factor:

$$
f(x)=\frac{(x-1)(x-3)}{x-3}=x-1
$$

This identity gives

$$
\lim_{x\to3}f(x)=\lim_{x\to3}(x-1)=2
$$

To make the argument even more precise, for any $x\ne3$,

$$
|f(x)-2|=|(x-1)-2|=|x-3|
$$

For any tolerance $\varepsilon>0$, choosing $\delta=\varepsilon$ ensures that $0<|x-3|<\delta$ implies $|f(x)-2|<\varepsilon$.

Thus the limit is rigorously $2$, even though the original function is undefined at $x=3$.

### Part C. Observation versus proof

The tables and the sketches show a pattern, but a **finite number of calculations does not prove a limit**.

- In the sequence table, only selected integer values were evaluated. There are infinitely many terms, and checking a few cannot establish the behavior of all sufficiently large terms.
- In the function table, only a few points close to $3$ were tested. A different function could agree at those points but behave differently between them or still closer to $3$.
- Both sketches are approximate. They make the behavior easier to understand, but drawing them does not establish a mathematical statement for every relevant input.

The proofs above use inequalities and exact algebraic identities valid throughout the required ranges. They justify the limits independently of the observed values.

## Verification

### 1. Check the numerical sequence pattern

For every $n\ge1$,

$$
\frac{a_{n+1}}{a_n}=\frac23
$$

So each term is positive and exactly two-thirds of the previous term. The decreasing numerical values match this formula. The bound from Bernoulli's inequality proves that their limit is zero.

### 2. Check the function on both sides

For $x=2.99$,

$$
f(2.99)=2.99-1=1.99
$$

For $x=3.01$,

$$
f(3.01)=3.01-1=2.01
$$

These values are consistent with a limit of $2$. The factorization and the epsilon-delta argument above establish the result, while the numerical values are only a check.

**Final results:** The selected sequence converges to $0$, and the selected function has a two-sided limit of $2$ at $x=3$. Tables and sketches illustrate these results; the general inequalities and exact algebra prove them.
