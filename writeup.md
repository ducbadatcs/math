# The dot product in $\mathbb{R}^n$ , geometrically explained

Throughout this article, I will use the notation $[\vec{a}, \vec{b}]$ to denote the notion "angle between $\vec{a}$ and $\vec{b}$"

## Definition

As you know, algebraically, in $\mathbb{R}^n$, the dot product looks something like this: 

$$
\vec{a} \cdot \vec{b} = \sum_{i=1}^n a_i b_i
$$

with $a_1, \dots, a_n, b_1, \dots, b_3$ being "components" of the two vectors. But, this formula alone is kind of meaningless. Sure, you can use it to calculate the cosine of the angle between two vectors:

$$
\cos ([\vec{a}, \vec{b}]) = \frac{\vec{a} \cdot \vec{b}}{\|\vec{a}\| \|\vec{b}\|} = \frac{\sum_{i=1}^n a_i b_i}{\sqrt{\sum_{i=1}^n a_i^2}\sqrt{\sum_{i=1}^n b_i^2}}
$$

Now, strangely, I've never seen anyone asking why this is how it looks, and how does this value makes sense as a cosine (in the sense that its value lies between $-1$ and $1$)? Why are we dividing by the *length* of $\vec{a}$ and $\vec{b}$ divided? For the first equation, it be established by the [Cauchy-Schwarz inequality](https://en.wikipedia.org/wiki/Cauchy%E2%80%93Schwarz_inequality) if you expand everything algebraically. 

(and for a refresher, the *length*, also called the *norm* of $\vec{a}$, and $\displaystyle{\|\vec{a}\| = \sqrt{\sum_{i=1}^n a_i^2}}$ )

. Sure, but why does the formula look like that? Why *cosine* anyway? Don't worry, we'll go slowly.



## Angle between 2 vectors

### Motivation

First, we'll need to make sense on what an *angle between two vectors* even mean. One way you can consider it is that you draw them out, and use a measuring device. to calculate it. Sure, but you have two issues: 

1. It's fine if two vectors make some nice angle with each other, like $\frac{\pi}{3}$ or something. But what if the angle is something a lot different? A weird property is that since angles are real numbers, most of them are *transcendental*, and that essentially means you have no really good way of writing them down without losing accuracy.
2. How do you do that kind of measure in spaces with a lot of dimensions? Try deviating one way to measure angles in $\mathbb{R}^{17}$  geometrically. I'll wait.

If you can answer those two questions without any advanced trigonometry, then I applaud you. But otherwise, let's continue. Because no matter what way you use to calculate the angle between two vectors, the consensus is that it is something akin to a *relation between two vectors*.  Now what do I mean by *relation*? The essence  is simple, in this case, you will have two vectors and a certain value that says *something* about what they mean to each other. And that *something* here is the angle between those two, which we will represent by a real number.  It's the same essence as saying that "a relation between $3$ and $2$ is that their sum is $5$", and in the same way you will want to say "a relation between $(0, 1)$ and $(1, 0)$ is that their *angle* is $\frac{\pi}{2}$ radians or $90$ degrees". And if that doesn't make sense, let's try to have some examples. 

Take two vectors. If they have the same direction, you'd expect their angle is $0$ radians, and if they are opposites, the angle is $\pi$ radians. Two perpendicular vectors should have an angle of $\frac{\pi}{2}$ radians. But the problems is that the possible angles are diverse, not every pair of vector is in the same direction, opposites, or perpendicular. We only really need these cases for now, and once we have a better notion of what *the angle between two vectors* (or the *cosine* of *that value*, if it matters) is supposed to *be*, then we can go back two these examples and prove that they are indeed consistent with that. 

---

We have a function here, so let's consider its domain and range. For domain, it's simply pairs of vectors in $\mathbb{R}^n$. For range, it's trickier. Well, normally, for an angle, we would like to admit a value in $[0, 2\pi)$ or $[-\pi, \pi]$ or even $\mathbb{R}$. However, the problem with angles is that if you add or remove $2\pi$ from the angle, it remains *functionally* the same (of course not the exact same, but in all the elementary trigonometric functions, $f \in \{\sin, \cos, \tan, \cot, \sec, \csc\}$, they all satisfy $f = f(x \pm k2\pi)$ for integer $k$). Even then, the question on which interval range we should pick is tricky, should it be $[-\pi, \pi))$ or $[0, 2\pi)$ or something else entirely? Not to mention, it involves numbers like $\pi$, which is very complicated to deal with (it is one of those tricky *transcendental* numbers). 

Well, all those angles we mentioned earlier are in *radians*, so what if we use *degrees*? Or even *[gradians](https://en.wikipedia.org/wiki/Gradian)*? It doesn't matter. Those units are basically convertible to each other anyway (since the way to convert between them are by basically multiplying with some constants). And, no matter which one of them you use, you will notice that the angle between two vectors with the same direction $0$, and the angle between two vectors of opposite directions is twice that of the angle between two perpendicular vectors, and twice of *that* angle are back to the angle two vectors of the same direction again (modulo something like the equivalent of $2\pi$ radians)[^1].  And more importantly, since it's consistent that *the angle between two vectors of opposite directions is twice that of the angle between two perpendicular vectors* is a consistent fact no matter the angle unit, would it be better for us to somehow find a way to *represent that relation between these angles*? If $a$ angle units are used to represent two perpendicular vectors, then $2a$ is the angle between two opposite vectors. But that relation doesn't have much value, since it's still angles and we still are caught up in the problem of units above. 

This is where *trigonometric functions* come into play. They take an angle of any unit (default is radians) and  turns it into a real number in the range $[-1, 1]$ (and can be turned back, but the result is limited in an interval). We will focus on two of the elementary trigonometric functions, $\sin$ and $\cos$, because other elementary trigonometric functions are defined as some sort of algebraic operations over them. In fact, unlike the angles defined above, the interval $[-1, 1]$ is clearly a lot easier to work with, and it's consistent between units. So instead of using the angle itself, we use either the sine or cosine of that angle, and go back to the angle via their inverses $\arcsin$ and $\arccos$.  But now, which one? 

Let's start with a little diagram.

### A test of $\sin$ and $\cos$

![graph](https://i.ibb.co/0yXpWVMM/geogebra-export.png)

The art itself is in 2D space, but the idea remains universal. This four-arrow structure is easily constructible in all dimensions.

We have four vectors $\vec{a} = \overrightarrow{OA}, \vec{b} = \overrightarrow{OB}, \vec{c} = \overrightarrow{OC}, \vec{d} = \overrightarrow{OD}$, all with equal length and $\vec{a} \perp \vec{b}, \vec{b} \perp \vec{c}, \vec{c} \perp \vec{d}$ which also has $\vec{d} \perp \vec{a}$; and $\vec{a} = -\vec{c}$ and $\vec{b} = -\vec{d}$.  

Let's start by measuring the angle the vector $\vec{a}$ makes with itself, which is $0$. Taking $\sin(0)$, we get $0$, and taking $\cos(0)$, we get  $1$. What about $\vec{a}$ and $\vec{c}$, two opposites? The angle is $\pi$, and $\sin(\pi) = 0$ with $\cos(\pi) = -1$. Now, this is where it starts getting interesting. The problem, is the sine function can't be used to know if two vectors are pointing in the same or opposite direction, since its values on the angles referring to pointing the same and opposite direction is the same. This is in direct contrast to the cosine, which shows that if two vectors point in the same direction, and if they point in the opposite directions, then their cosine values are also direct opposites. One vote for cosine.

(Note that the $\sin$ and $\cos$ above are used with radian-angles, as by default)

The other test is the perpendicular test. We have four vectors $\vec{a} \perp \vec{b} \perp \vec{c} \perp \vec{d}$, so their angles are either $\frac{\pi}{2}$ or $-\frac{\pi}{2}$, depending on you look. And surprisingly, $\sin$ makes a difference here: $\sin \left(\frac{\pi}{2}\right) = 1$ and $\sin \left(-\frac{\pi}{2}\right) = -1$ and cosine does not differentiate: $\cos\left(\frac{\pi}{2}\right) = \cos\left(-\frac{\pi}{2}\right) = 0$ which means that for two perpendicular vectors, the sine of their angle depends on the individual direction they point to, while the cosine simply means $0$. The split is actually important here, because if you work on lines instead of vectors, then lines' have direction vectors that can point in two directions simultaneously; and any line perpendicular to the original line would be perpendicular to both of them; so it doesn't matter what "type of perpendicular" you have to worry about when using cosine. So, another important vote for cosine.

### Law of cosines

And that's why we pick the cosine. In fact, another special relation is that the "closer" two vectors appear, the larger the value of the cosine of their angle is, a nice little treat. But that still doesn't explain what $\cos ([\vec{a}, \vec{b}])$ means. And luckily, there IS a way to calculate the cosine of this angle, without even needing to calculate the angle itself. How? The law of cosines. But first, we need to make some claims.  

First, the law of cosines only apply to *two* dimensions. Sure, you can go higher, but that means you have to consider if any set of three points forms a plane. But for all $n$, the answer is always true.

#### Lemma: Any set of three non-colinear points in $\mathbb{R}^n, n \geq 2$  belongs to a plane.

We have to define what a plane is in this one. Here, I'll use the definition that a *plane* is the span of 2 linearly independent vectors and translated by some other vector (which can be zero, which means no translation). In other words, a *plane* is the set of points $x = (x_1, x_2, \dots, x_n)$ that satisfies:  

$$
\begin{bmatrix}x_1 \\ x_2 \\ \vdots \\ x_n\end{bmatrix} = \begin{bmatrix}e_1 \\ e_2 \\ \vdots \\e_n\end{bmatrix} + t\begin{bmatrix}v_1 \\ v_2 \\ \vdots \\ v_n\end{bmatrix} + s\begin{bmatrix}w_1 \\ w_2 \\ \vdots \\w_n \end{bmatrix} \forall t, s \in \mathbb{R} \\~\\
\equiv \vec{x} = \vec{e} + t\vec{v} + s\vec{w}, \ \forall t, s \in \mathbb{R}
$$

With $n = 1$ or $n = 2$, the definition is that every point already belongs to the Euclidean line $\mathbb{R}^1$ or the Euclidean plane $\mathbb{E}^2$ (equivalent to $\mathbb{R}^2$). With $n \geq 3$, we note that if we define a plane as above, then for any three points $A, B, C$ we substitute $\vec{e} = A, \vec{v} = \overrightarrow{AB}, \vec{w} = \overrightarrow{AC}$ (in coordinates), and it would satisfy the formula above. 

With the plane present, we move on the *law of cosines.*

#### Law of cosines

|![enter image description here](https://upload.wikimedia.org/wikipedia/commons/thumb/4/49/Triangle_with_notations_2.svg/500px-Triangle_with_notations_2.svg.png)|
|:-:|
|*image from Wikipedia*|

The Law of Cosines does not involve any vector algebra, it's proof consists entirely of elementary geometry, so we can use it freely here. 


The [Law of Cosines](https://en.wikipedia.org/wiki/Law_of_cosines) states that: 

$$
a^2 = b^2 + c^2 -2bc \cos \alpha \\~\\
\implies \left\|\overrightarrow{BC}\right\|^2 = \left\|\overrightarrow{AB}\right\|^2 + \left\|\overrightarrow{AC}\right\|^2 - 2\left\|\overrightarrow{AB}\right\| \left\|\overrightarrow{AC}\right\| \cos \alpha
$$

Let $\vec{b} = \overrightarrow{AC}, \vec{c} = \overrightarrow{AB}$. We have that $\overrightarrow{BC} = \vec{b} - \vec{c}$ and therefore 

$$
\|\vec{b} - \vec{c}\|^2 = \|\vec{c}\|^2 +\|\vec{b}\|^2  - 2\|\vec{b}\|\|\vec{c}\| \cos ([\vec{b}, \vec{c}]) \\~\\
\implies \cos ([\vec{b}, \vec{c}]) = \frac{\|\vec{c}\|^2 +\|\vec{b}\|^2 - \|\vec{b} - \vec{c}\|^2}{2\|\vec{b}\|\|\vec{c}\| }
$$

Let $\vec{b} = [b_1, b_2, \dots, b_n], \vec{c} = [c_1, c_2, \dots, c_n]$. We have that.

$$
\displaystyle{\cos ([\vec{b}, \vec{c}]) = \frac{\sum_{i=1}^n c_i^2 + \sum_{i=1}^n b_i^2 - \sum_{i=1}^n (b_i - c_i)^2}{2 \sqrt{\sum_{i=1}^n b_i^2} \sqrt{\sum_{i=1}^n c_i^2}}}
$$

We simplify the numerator:

$$
\begin{aligned}
\sum_{i=1}^n c_i^2 + \sum_{i=1}^n b_i^2 - \sum_{i=1}^n (b_i - c_i)^2
\\~\\ = \sum_{i=1}^n (c_i^2 + b_i^2 - (b_i - c_i)^2) 
\\~\\ = \sum_{i=1}^n (c_i^2 + b_i^2 - (b_i^2 + c_i^2 - 2b_ic_i))
\\~\\ = \sum_{i=1}^n (2b_ic_i)
\end{aligned}
$$

[^1]: If you have different thoughts about what an angle *really should mean* , then you can look into [inner product spaces](https://en.wikipedia.org/wiki/Inner_product_space), which defines angles via the *inner product* of vectors divided by the product of their lengths, the formula akin to the one at the beginning of the article.