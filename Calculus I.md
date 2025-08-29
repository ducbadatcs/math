
PDF: [Free Calculus Volume 1 Textbook Available for Download - OpenStax](https://openstax.org/details/books/calculus-volume-1)

# Review of Functions

## 1.1: Review of Functions

### Definition

Given two sets $A$ and $B$, we define a **relation** from $A$ to $B$ as a set of elements of ordered pairs $(x, y)$ where $x \in A, y \in B$ . 

A **function** is a special type of relation, in which **for any two sets, each element of the first set is set to exactly one point in the second set**

> [!definition] Function
> A **function** $f$ consists of **a set of inputs, a set of outputs, and a rule to assign each input to exactly one output**. The **set of inputs** is called the **domain**, and the **set of outputs** is called the **range**

A function can also be defined differently on different parts of their number. They are called **piecewise functions**


### Notation

For a function $f$ with domain $D$, we (often) use **$x$ to denote the input and $y$ to denote the output associated with $x$** . We write this as $y = f(x)$ 

### Example of evaluation

Consider the function $f(x) = x^2$ and the input $x = 3$, which will be assigned to output $f(3) = 9$. This function's **domain** would be the set $\mathbb{R}$  because it has no further requirements, and **range** $\left[0, \infty\right)$ 

> For $f(x) = x^2 - 3x + 5$, evaluate $f(1)$ and $f(a + h)$ 
> We have:
> $$\begin{matrix}f(1) = 1^2 - 1 \cdot 3 + 5 = 3 \\~\\ f(a + h) = (a + h)^2 - 3(a + h) + 5 = a^2+ 2ah + h^2 -3a - 3h + 5\end{matrix}$$

### Domain and Range

##### Domain

Every function has a domain, but sometimes *(actually, most times)* they are described by an equation e.g. $f(x) = x^2$ with no specific domain given. 

> [!warning] About domains
> Since domains are pretty much never explicitly given, for a function, we should know its domain before working with it. 

For many functions *(and like most of them in the realm of calculus)*, there are infinitely many points in the domain, and you can't list them all *(nor can you bind them to a known set like $\mathbb{R}$)* , so we use **set-builder** notation.

> [!definition]
> A set $X$, as a subset of a more general set $S$, can be defined via set-builder notation as
> $$X = \left\{x \in S | P(x) \right\}$$ for a property $P(x)$


Many sets of real numbers essentially boil down to **intervals**, which are sets of real numbers bounded between between two values. Intervals have different ways depending on how they are bounded, but the rule is: **left-bracket, the smaller value, comma, the larger value, right bracket**

| **Bound**         | **Interval notation** |
| ----------------- | --------------------- |
| $a < x < b$       | $(a, b)$              |
| $a < x \leq b$    | $(a, b]$              |
| $a \leq x < b$    | $[a, b)$              |
| $a \leq x \leq b$ | $[a, b]$              |
##### Range

The **range of a function** is the all the possible values the function can take for all possible values in its domain.


> [!notation] Notation: Domain
> The domain of a given function $f$ has notation $D(f)$

> [!notation] Notation: Range
> The range of a function $f$ has notation $R(f)$


#### Example

> Find the domain and range of $f(x) = \sqrt{4 - 2x} + 5$ 
> We have: 
> $$D(f) = \{x | 4 - 2x \geq 0\} = \{x | x\leq 2\} = [0, 2]$$
> and $$R(f) = [5, 7]$$

### Representation

#### Visualization

Some ways of visualizing a function:

![[Pasted image 20250414100249.png]]

![[Pasted image 20250414100304.png]]

![[Pasted image 20250414100317.png]]



A function is represented in three main ways: **a table, a graph, a formula**

#### Table

![[Pasted image 20250413215444.png]]


However, we can not get a clear behavior of this function without graphing it.

#### Graphs

Given a function $f$, **we can provide a visual picture of it using a graph**

![[Pasted image 20250414081418.png]]

*Graph of the function represented in the table above*

From the plot, **we can visuallize of the graph**. It is often useful to connect dots in the graph, which represents the data in the table. Although we can't make any conclusions regarding the temperature value at any time it wasn't recorded, it is reasonable to assume it follows a "similar pattern"

![[Pasted image 20250414083250.png]]

*Connecting the points, note that this is only an interpretation of the pattern of the graph*

#### Algebraic formulas

Sometimes *(actually a lot of times)*, we're given the function in the form of an explicit formula, e.g. $$\exp(x) = \sum_{i=0}^\infty \frac{x^n}{n!}$$
##### Relation to graphs

Given an algebraic formula for $f(x)$, the **graph of $f(x)$** is the **set of points $(x, f(x))$** . Thus, **it is helpful to graph $f(x)$ by listing out some points on $\mathbb{R}^2$**  .


##### Zeros and y-intercept

If there is a point $x$ where $f(x) = 0$, then $x$ is called a **zero** of $f(x)$. If $x = 0$ is in the domain of $f(x)$ , then the point $f(0)$ is called the **y-intercept** of $f(x)$ . If $x = 0$ is **NOT in the domain of $f(x)$**, then $f(x)$ has no intercept.

Similarly, for any given point $c$,  
$$
\begin{cases}
c \in D(f) \Rightarrow \exists! f(c) \\
c \notin D(f) \Rightarrow \nexists f(c)
\end{cases}
$$

We can verify this via the **vertical line test**

> [!definition] Definition: Vertical Line Test:
> Given a function $f$, any **vertical line** can **only intersect with its graph at most once. Otherwise, $f$ is not a function**

![[Pasted image 20250414111314.png]]

##### Example

> Find $\mathbb{0}(x^3 - 5x^2 + 6x)$ 

> We solve the equation: $$\begin{matrix}x^3 - 5x^2 + 6x = 0 \\~\\ x(x^2 -5x + 6) = 0 \\~\\ x(x - 2)(x - 3 ) = 0 \\~\\ \begin{cases}x = 0 \\x - 2 = 0 \\ x - 3 = 0 \end{cases} \Rightarrow \begin{cases}x = 0 \\ x = 2 \\ x = 3\end{cases}\end{matrix}$$


### Increasing and decreasing functions

> [!definition] Definition: Increasing function
> A function $f$ is **increasing on the interval $I$** if: $$\forall x_1, x_2 \in I, x_1 < x_2 \Leftrightarrow f(x_1) \leq f(x_2)$$

> [!definition] Definition: Strictly Increasing functions
> A function $f$ is **strictly increasing on the interval $I$** if: $$\forall x_1, x_2 \in I, x_1 < x_2 \Leftrightarrow f(x_1) < f(x_2)$$

> [!definition] Definition: Decreasing Functions
> A function $f$ is **decreasing on the interval $I$** if: $$\forall x_1, x_2 \in I, x_1 < x_2 \Leftrightarrow f(x_1) \geq f(x_2)$$

> [!definition] Definition: Strictly Decreasing Functions
> A function $f$ is **decreasing on the interval $I$** if: $$\forall x_1, x_2 \in I, x_1 < x_2 \Leftrightarrow f(x_1) > f(x_2)$$

![[Pasted image 20250414151654.png]]

### Combining functions

We can combine functions using basic mathematical notation *(though like no one does this in practice)*

$$
\begin{matrix}
(f \pm g)(x) = f(x) \pm g(x) \\
(f \cdot g)(x) = f(x)g(x) \\
\left(\frac{f}{g}\right)(x) = \frac{f(x)}{g(x)}
\end{matrix}
$$

We can also define the **composition operator:**

$$
(f \circ g)(x) = f(g(x))
$$

#### Example

> Given $f(x) = x^2 + 3, g(x) = 2x - 5$, find $\left(\frac{f}{g}\right)(x)$

> $$\left(\frac{f}{g}\right)(x) = \frac{f(x)}{g(x)} = \frac{x^2 + 3}{2x - 5}$$
> $$D\left(\frac{f}{g}\right) = \left\{x | g(x) \neq 0\right\} = \left\{x | 2x - 5 \neq 0\right\} = \left\{x | x \neq \frac{5}{2}\right\} = \mathbb{R} \textbackslash \left\{ \frac{5}{2}\right\} $$

### Symmetry of Functions

Certain functions have symmetry property on their graphs, which help us understand more about the function.

![[Pasted image 20250414155519.png]]

> [!definition] Definition: Even and Odd functions
> An **even function** $f(x)$ is a function $f$ that satisfies $f(-x) = f(x) \forall x: x, -x \in D(f)$. It is **symmetric around the y-axis**.
> 
> An **odd function** $f(x)$ is a function $f$ that satisfies $f(-x) = -f(x) \forall x: x, -x \in D(f)$. It is **symmetric around the origin**

We also consider the **absolute value** $|x|$ :$$|x| = \begin{cases} -x &\text{if $x$ < 0}\\ x &\text{if $x \geq 0$}\end{cases}$$

![[Pasted image 20250414161618.png]]



#### Example 1

> Example: is $f(x) = 4x^3 - 5x$ even, odd, or neither?

> We consider $$f(-x) = -4x^3 + 5x = -f(x)$$
> therefore it is an odd function.


#### Example 2

> Given the function $|x + 2| - 4$, find its domain and range

> The domain of this function is $x \in \mathbb{R}$ 
> The range of this function is $[-4, \infty)$ 


### Exercises

#### 1-6) Determine whether each of the following relations is a function, and their domain and range.


| Relation                             | Domain                        | Range                        | Is a function |
| ------------------------------------ | ----------------------------- | ---------------------------- | ------------- |
| ![[Pasted image 20250414163803.png]] | $\{-3, -2, -1, 0, 1, 2, 3\}$  | $\{0, 1, 4, 9\}$             | Yes           |
| ![[Pasted image 20250414163853.png]] | $\{-3, -2, -1, 0, 1, 2, 3\}$  | $\{-8, -2, -1,0, 1, 8\}$     | Yes           |
| ![[Pasted image 20250414171622.png]] | $\{-3, -2, -1, 0, 1, 2, 3\}$  | $\{-3, -2, -1, 0, 1, 2, 3\}$ | Yes           |
| ![[Pasted image 20250414171714.png]] | $\{1, 2, 3, 4, 5, 6, 7\}$     | $\{1\}$                      | Yes           |
| ![[Pasted image 20250414171745.png]] | $\{3, 5, 8, 10, 15, 21, 33\}$ | $\{0, 1, 2, 3\}$             | Yes           |
| ![[Pasted image 20250414171835.png]] | $\{-7, -2, 0, 1, 3, 6\}$      | $\{-2, -1, 1, 4, 5, 11\}$    | No            |

#### 7-13) For the following functions, evaluate them at the following points


| Point | Value   |
| ----- | ------- |
| a)    | $0$     |
| b)    | $1$     |
| c)    | $3$     |
| d)    | $-x$    |
| e)    | $a$     |
| f)    | $a + h$ |


| No.  | Function               | a          | b           | c             | d                | e               | f                                |
| ---- | ---------------------- | ---------- | ----------- | ------------- | ---------------- | --------------- | -------------------------------- |
| $7$  | $5x - 2$               | $-2$       | $3$         | $13$          | $-5x-2$          | $5a-2$          | $5a+5h-2$                        |
| $8$  | $4x^2 -3x + 1$         | $1$        | $2$         | $40$          | $4x^2 + 3x + 1$  | $4a^2 - 3a + 1$ | $4a^2 + 8ah + 4h^2 -3a - 3h + 1$ |
| $9$  | $\frac{2}{x}$          | $\nexists$ | $2$         | $\frac{2}{3}$ | $\frac{2}{-x}$   | $\frac{2}{a}$   | $\frac{2}{a + h}$                |
| $10$ | $\|x - 7\| + 8$        | $15$       | $14$        | $12$          | $\|x + 7\| + 8$  | $\|a - 7\| + 8$ | $\|a + h - 7\| + 8$              |
| $11$ | $\sqrt{6x + 5}$        | $\sqrt{5}$ | $\sqrt{11}$ | $\sqrt{23}$   | $\sqrt{-6x + 5}$ | $\sqrt{6a + 5}$ | $\sqrt{6a + 6h + 5}$             |
| $12$ | $\frac{x - 2}{3x + 7}$ |            |             |               |                  |                 |                                  |
| $13$ |                        |            |             |               |                  |                 |                                  |

