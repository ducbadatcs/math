w
For the latex use in this document, see https://www.cs.put.poznan.pl/ksiek/latexmath.html

# 2. The Natural Numbers

We will come back to the problem of numbers, *rigorously* . So we begin at the very beginning, *how does one actually DEFINE the natural numbers?*

We will set aside the advanced things about algebra here, and try to reprove EVERYTHING. 

## 2.1. The Peano Axioms

### The five axioms

We propose a standard definition of the natural numbers.

> [!definition] Informal definition of the natural numbers
> We define a **natural number** if it belongs in the set $\mathbb{N} = \set{0, 1, 2, 3, \ldots}$

This gives a trivial solution to defining the natural numbers: they are elements of the set $\mathbb{N}$ above. While it is intuitive, it is not acceptable, and raises questions:

- **How do you keep counting without wrapping back to $0$?**
- **How do you add, subtract, multiply, divide numbers?**

We will live subtraction and division undefined for now, as they don't fit the place of the naturals (e.g. $2 - 4 = -2$ and $3 / 5 = \frac{3}{5}$ which both don't fit the normal "natural" numbers)

For any natural number, we use **two fundamental concepts: the number $0$ and the Successor $S(n)$ for any natural number $n$**

> [!definition] Informal Definition of $S(n)$
> $S(n)$ is the next natural number after $n$, so we can define it as $n + 1$

We begin the first two axioms.



> [!definition] Definition: First two of Peano's axioms for natural numbers
> 1. The number $0$ is a natural number $$0 \in \mathbb{N}$$
> 2. For all natural number $n$, $S(n)$ is a natural number. $$\forall n \in \mathbb{N}: S(n) \in \mathbb{N}$$


Thus we can define $1$ as $S(0)$, $2$ as $S(1) = S(S(0))$, $3 = S(2) = S(S(1)) = S(S(S(0))), \ldots$

> [!proof] Proof: $3$ is a natural number
> We have:
> - $1$ is a natural number because $1 = S(0)$ and $0$ is a natural number
> - $2$ is a natural number because $2 = S(1)$ and $1$ is a natural number
> - $3$ is a natural number because $3 = S(2)$ and $2$ is a natural number

However, we have not completely pinned down the behavior of $\mathbb{N}$. Consider the following example:

> [!example] A flawed number system
> Consider a number system $F_3$ where $$1 = S(0), 2 = S(1), 0 = S(2) = 3?$$ This is obviously wrong. However, it corresponds to the 2 axioms above. 
> 
> We note that this is happening due to the warp-around and the fact that in that system, $0$ is a successor to a number. $[0 = S(2)]$. 

To prevent this, we impose another axiom.


> [!definition] Definition: Third Peano axiom of the natural numbers
> 3. $0$ is NOT a successor to any natural number. In other words, for every natural number, its successor is not $0$. Or, there is no natural number which successor is $0$ $$\nexists n \in \mathbb{N}: 0 = S(n) \Leftrightarrow \forall n \in \mathbb{N}: S(n) \neq 0$$

Thus we can prove

> [!proof] Proof that $3 \neq 0$:
> We have $3 = S(2)$, which means it can't be zero, as $S(n)$ can not be zero for any $n$


These axioms, however, are still not strict enough. Consider this numbering system:

> [!example] Yet another flawed number system
> Consider the following number system: $$1 = S(0), 2 = S(1), 3 = S(2), 4 = S(3) = S(4) = S(5) = \ldots$$
> Or the following: $$1 = S(0), 2 = S(1), 3 = S(2), 4 = S(3), 1 = S(4), \ldots$$

They satisfy all 3 axioms above. There are many times to prohibit this behavior, but easiest is to use the following axiom:



> [!definition] Definition: Fourth Peano axiom of the natural numbers
> 4. Different natural numbers have different successors. $$\forall n, m \in N: [n \neq m \Leftrightarrow S(n) \neq S(m)] \implies [n = m \Leftrightarrow S(n) = S(m)]$$

and now we can finally proof:

> [!proof] Proof that $5 \neq 2$
> We have $5 = 2 \Leftrightarrow S(4) = S(1) \Leftrightarrow 4 = 1 \Leftrightarrow S(3) = S(0) \Leftrightarrow 3 = 0 = S(2)$. This is invalid because by the third axiom, we have by the [[#Third axiom]] that $0$ can not be the successor of any natural number.


However, this is still not enough. For example, if we define an alternative set $\mathbb{N}_a$  $$N_a = \set{0, 0.5, 1,1.5, \ldots}$$

then it would still satisfy the axioms above. Luckily, we have one final solution:

> [!definition] Definition: Fifth Peano Axiom of the natural numbers
> Let $P(n)$ be a property for a natural number $n$. If $P(0)$ is true and $P(S(n))$ is true if $P(n)$ is true, then $P(n)$ is true for all natural number $n$. $$\forall n \in \mathbb{N}, P: \begin{rcases}P(0) \\ P(n) \implies P(S(n))\end{rcases} \implies \forall n \in \mathbb{N}: P(n)$$

We are a little vague on what "property" means, but we can assume it means something like "$x$ is even". 

> [!commentary] Commentary: about the Fifth Axiom and properties
> The Fifth Axiom not just refers to variables, but *properties of these variables.* It is therefore of a different nature than the other four. Now, it should be called an "axiom schema" than an axiom itself, because it can be used to produce infinitely many axioms.

> [!summary] The Peano Axioms of Natural Numbers
> 1. The number $0$ is a natural number $$0 \in \mathbb{N}$$
> 2. For all natural number $n$, $S(n)$ is a natural number. $$\forall n \in \mathbb{N}: S(n) \in \mathbb{N}$$
> 3. $0$ is NOT a successor to any natural number. In other words, for every natural number, its successor is not $0$. Or, there is no natural number which successor is $0$ $$\nexists n \in \mathbb{N}: 0 = S(n) \Leftrightarrow \forall n \in \mathbb{N}: S(n) \neq 0$$
> 4. Different natural numbers have different successors. If two natural numbers have the same successor, they are equal. $$\forall n, m \in N: [n \neq m \Leftrightarrow S(n) \neq S(m)] \implies [n = m \Leftrightarrow S(n) = S(m)]$$
> 5. Let $P(n)$ be a property for a natural number $n$. If $P(0)$ is true and $P(S(n))$ is true if $P(n)$ is true, then $P(n)$ is true for all natural number $n$. $$\forall n \in \mathbb{N}, P: \begin{rcases}P(0) \\ P(n) \implies P(S(n))\end{rcases} \implies \forall n \in \mathbb{N}: P(n)$$

With

> [!commentary] The Equality Relations
> Note that the five axioms above doesn't contain the **equality relations**, which are not considered part of Peano axioms in modern contexts. 
 > > [!definition] Definition: Equality Relations
 > > 6. For every natural number $n: n = n$. $$\forall n \in \mathbb{N}: n = n$$
 > > 7. For all natural numbers $a, b: a = b \implies b = a$: $$\forall a, b \in \mathbb{N}: a = b \implies b = a$$
 > > 8.  all natural numbers $a, b, c: a = b \implies a = c$: $$\forall a, b, c, \in \mathbb{N}: a = b, b = c \implies a = c$$
 > > 9. $b$ is a natural number and $a = b$, then $a$ is a natural number. $$a = b, b \in \mathbb{N} \implies a \in \mathbb{N}$$


With these axioms considered, we can informally define a set $\mathbb{N}$ that satisfies all the axioms above as the **natural numbers.** 

Now, there is a possibility that there are multiple such sets $N$. e.g. using numbers in different base systems. However, these systems are equivalent, in the sense that they are **isomorphic**, since there are one-to-one mappings between these data points.

> [!commentary] (informal) Size of the set of natural numbers
> While every natural number is finite, the set of the natural numbers is infinite


> "Historically, the realization that numbers could be treated axiomatically is very recent, not much more than a hundred years old. Before then, numbers were generally understood to be in-extricably connected to some external concept, such as counting the cardinality of a set, measuring the length of a line segment, or the mass of a physical object, etc. This worked reasonably well, until one was forced to move from one number system to another; for instance, under- standing numbers in terms of counting beads, for instance, is great for conceptualizing the numbers $3$ and $5$, but doesn’t work so well for $−3$ or $\frac{1}{3}$ or $√2$ or $3 + 4i$; thus each great advance in the theory of numbers - negative numbers, irrational numbers, complex numbers, even the number zero - led to a lot of unnecessary philosophical anguish". - Analysis I


With the axioms defined, we can define sequences. Suppose we want to build a sequence $a_0, a_1, a_2, \ldots$ of number by first defining the base value $a_0 = c$, and then let $a_1 = f_0(a_0), a_2 = f_1(a_1), \ldots, a_{n + 1} = f_n(a_n)$

Recursive definitions are powerful, thus we use them to define addition and multiplication.

## 2.2: Addition

### Addition

We usually define addition $a + b$ as incrementing $a$ $b$ times, which is one increment more than $b-1$ increments of a, which is one more than $b-2$ increments, etc.

We define addition as follows.

> [!definition] Definition: Addition
> Let $m$ and $n$ be natural numbers. We define addition as follows:  $$\begin{matrix}\forall m \in \mathbb{N}: m + 0 = m \\ \forall m, n \in \mathbb{N}: S(n) + m = S(n + m)\end{matrix}$$

Thus we have: $$\forall m\in \mathbb{N}: \begin{cases}0 + m = m\\ 1 + m = S(0) + m = S(0 + m) = S(m) \\ 2 + m = S(1) + m + S(1 + m) = S(S(m)) \\ \ldots\end{cases}$$

We first note the proof

> [!proof] Lemma: Sum of two natural numbers is a natural number
> Using induction, for natural number $m$: $$0 + m = m \in \mathbb{N}$$. Now assume $n + m$ is a natural number for some $n = k$. With $n = S(k)$: $$S(k) + m = S(k + m)$$ which is a natural number since $k + m$ is a natural number. Therefore, $n + m$ is a natural number for natural numbers $m$ and $n$.


Note that by this definition, the addition operator has not been proven to commute yet. We prove the commutativity as follows:

> [!proof] Lemma: Adding by zero: $\forall m \in \mathbb{N}: m + 0 = m$
> Using induction, we prove that for $m = 0$: $$m + 0 = 0 + 0 = 0 = m$$ which is correct. Now assume the statement is correct for $m = k: k + 0 = k$, and we wish to prove it for $m = S(k)$. We have: $$\begin{matrix}m + 0 = S(k) + 0 = S(k + 0) = S(k) = m\end{matrix}$$ Q.E.D

> [!proof] Lemma: For all natural numbers $m, n: n + S(m) = S(n + m)$
> For $n = 0$: $$n + S(m) = 0 + S(m) = S(0 + m) = S(n + m)$$ Assume the statement being accurate for $n = k: k + S(m) = S(k + m)$, consider the statement for $n = S(k)$: $$n + S(m) = S(k) + S(m) = S(k + S(m)) = S(S(k + m)) = S(S(k) + m) = S(n + m)$$ Q.E.D


> [!proof] Proof of commutativity of integer addition: $\forall m, n \in \mathbb{N}: m + n = n + m$
> Given integer $m$ and $n$, we prove the base case $n = 0$: $$m + 0 = 0 + m = m$$ 
> Now we assume the statement is correct with some $n = k: k + m = m + k$, and wish to prove its correctness with $n = S(k)$. We have $$\begin{matrix}m + n = m + S(k) = S(m + k) = S(k + m) = S(k) + m = n + m\end{matrix}$$ Q.E.D

With that, we can make one further corollary on addition

> [!commentary] The Successor function, redefined via addition
> We can now redefine the Successor function $S(n)$ as $$S(n) = 1 + n = n + 1$$


We can also prove that addition, as defined and have properties above, is also associative. See [[#Exercise 2.2.1]]

> [!proof] Cancellation Law: $\forall a, b, c \in \mathbb{N}: a + b = a + c \implies b = c$
> We prove via induction on $a$. With base case $a = 0$: $$a + b = a + c = 0 + b =0 + c =b = c$$ Assume the statement is correct for $a = k: k + b = k + c \implies b = c$. We prove the statement for $a = S(k):$  $$\begin{matrix}a + b = a + c  \Leftrightarrow  S(k) + b = S(k ) + c \Leftrightarrow S(k + b) = S(k + c)  \Leftrightarrow k + b = k + c \implies b = c\end{matrix}$$


> [!Definition] Positivity
> A natural number $n$ is positive **if and only if it is not equal to $0$** $$\forall n \in \mathbb{N}: \text{$n$ is positive} \Leftrightarrow n \neq 0$$

> [!Commentary] 
> Thus for all natural number $n$, due to the third axiom, $S(n)$ is always positive. 

This can be used to prove that

> [!commentary] Uniqueness of the Successor
> For all positive natural numbers $a$, the number $b$ such that $S(b) = a$ is unique. See [[#Exercise 2.2.2]]



> [!proof] For natural numbers $a$ and $b$, the sum $a + b$ is positive if $a$ and $b$ are not both zero
> Using induction, for base case $b = 0$, we have if $a$ is positive, then $a + b = a + 0 = a$ is also positive. If we assume $a + k$ is positive for some $k$, then $a + S(k) = S(a + k)$ is positive as well (since $S(a + k)$ is always positive). Thus if $a$ is positive, $a + b$ is positive for all $b$, and therefore can not be zero. Same argument applies to $b$, and therefore, $a + b = 0 \Leftrightarrow a = 0, b = 0$  



### Ordering

> [!definition] Order of natural numbers
> Let $m$ and $n$ be natural number. We said that $m \geq n$ if there exists a natural number $a$ such that $n + a = m$. We also say that $m > n$ if said number $a$ is larger than $0$. $$\begin{matrix}\forall m, n \in \mathbb{N}: m \geq n \lor n \leq m \Leftrightarrow \exists a \in \mathbb{N}: m = n + a \\ \forall m, n \in \mathbb{N}: m > n \lor n < m \Leftrightarrow \begin{cases}n \leq m \lor m \geq n \\ m \neq n\end{cases} \end{matrix}$$

> [!commentary] Order of a natural number and its successor
> Since $\forall a \in \mathbb{N}: S(a) = a + 1 \implies \forall a \in \mathbb{N}: a < S(a)$

> [!Commentary] Smallest positive natural number (informal?)
> $1$ is therefore the smallest positive natural number, since every natural number $n \geq 0$, and every positive number is different to $0$, thus we take the smallest value possible: $1$. Thus: $$\forall n \in \mathbb{N}: n \text{ positive } \Leftrightarrow n \geq 1$$

 > [!definition] Properties of natural numbers
> 1. Order is reflexive. $$\forall a \in \mathbb{N}, a \geq a$$
> 2. Order is transitive. $$\forall a, b, c, \in \mathbb{N}: a \geq b \land b \geq c \implies a \geq c$$
> 3. Order is anti-symmetric. $$\forall a, b \in \mathbb{N}: a \geq b \land b \geq a \implies a = b$$
> 4. Addition preserves order. $$\forall a, b, c \in \mathbb{N}: a \geq b \Leftrightarrow a + c \geq b + c$$
> 5. $$a < b \Leftrightarrow S(a) \leq b$$
> 6. $$a < b \Leftrightarrow \exists d > 0: b = a + d$$

For proof, see [[#Exercise 2.2.3]]

We also have the **trichotomy of order**:

> [!definition] Trichotomy of order of natural numbers
> For any natural number $a, b$, exactly one of the following is true: $a < b, a = b, a > b$ 

For proof see [[#Exercise 2.2.4]]

> [!definition] Strong Principle of Induction
> Let $m_0$ be a natural number and $P$ be a property ertaining to an arbitrary natural number $m$. Suppose that for all $m \geq m_0$, we have that $P(a)$ is true for all natural numbers $m_0 \leq a < m$ then $P(m)$ is true, then $P(m)$ is true for all natural numbers $m \geq m_0$. In particular, $P(m_0)$ is vacuously true.

For proof see [[#Exercise 2.2.5]]

#### Ordering: Extra properties

We also have the extra properties:

> [!proof] If $a \geq b$ and $c \geq d$, then $a + c \geq b + d$: $$a \geq b \land c \geq d \implies a + c \geq b + d$$
> Since $a \geq b$ and $c \geq d$, there exists natural numbers $e, f$ such that $a = b + e$ and $c = d + f$. Then $$a + c = b + e + d + f = b + d + e + f$$. Thus, there is a natural number $e + f$ such that $a + c = b + d + e + f$. Therefore $a + c \geq b + d$
> > [!commentary] Equivalently
> > You can equivalently proof the similar statements: $$\begin{matrix}a > b \land c > d \implies a + c > b + d \\ a < b \land c< d \implies a + c < b + d \\ a = b \land c = d \implies a + c = b + d \end{matrix}$$ 

We also have the generalization of that statement above.

> [!proof] Given two sets of natural numbers $a_1, a_2, \ldots, a_n$ and $b_1, b_2, \ldots, b_n$. If $\forall i, 1 \leq i \leq n: b_i \geq a_i$, then $$\sum_{i=1}^n b_i \geq \sum_{i=1}^n a_i$$, where the notation $$\sum_{i=1}^n a_i$$ is defined as $a_1 + a_2 + \ldots + a_n$
> Since for all $1 \leq i \leq n, b_i \geq a_i \implies \exists d_i \in \mathbb{N}: b_i = a_i + d_i$. Then $$\sum_{i=1}^n b_i = \sum_{i=1}^n a_i + \sum_{i=1}^n d_i$$ which means $\sum_{i=1}^n b_i$ is the sum of $\sum_{i=1}^n a_i$ with a natural number. Therefore $\sum_{i=1}^n b_i \geq \sum_{i=1}^n a_i$


> [!proof] Lemma: $0 \leq b$ for all natural numbers $b$
> This is because there exists a natural number $b$ so that $0 + b = b$, therefore $0 \leq b$

> [!proof] Lemma: $S(n)$ is the smallest natural number larger than $n$
> To prove this, assume that there is an natural number $a$ such that $n < a < S(n)$. Then $a = n + c$ and $S(a) = n + d$ for natural numbers $c, d \neq 0$. Since $S(a) = a + 1$, we have: $$S(a) = a + 1 = n + d = a + c + d$$ and therefore $c + d = 1$. Since $c$ and $d$ are both positive, we have $c \geq 1$ and $d \geq 1$, thus $c + d = 1 \geq 2$, which is impossible. Thus, we have no integers $a$ for any $n$ that $n < a < S(n)$
### Exercises

#### Exercise 2.2.1 

> [!exercise] Prove the associativity of integer addition: $\forall a, b, c \in \mathbb{N}: (a + b) + c = a + (b + c)$ 
> 

> [!solution]
> Consider the base case $c = 0$ first, we have: $$(a + b) + 0 = a + b = a + (b + 0)$$ because $b = b + 0$. Assume the statement is true for $c = k: (a + b) + k = a + (b + k)$, we need to prove the statement for $c = S(k)$. We have: $$(a + b) + S(k) = S((a+b) + k) = S(a + (b + k)) = a + S(b + k) = a + (b + S(k))$$ Q.E.D

#### Exercise 2.2.2

> [!exercise] Prove that for all positive natural number $a$, there exists exactly one natural number $b$ such that $S(b) = a$: $\forall a \text{ positive } \Leftrightarrow \exists! b: S(b) = a$

>[!solution]
>We use the Cancellation Law. Assume that there are two natural numbers $b$ and $c$ such that $S(b) = S(c) = a$. Then $$S(b) = S(c) = a \Leftrightarrow 1 + b = 1+c = a \Leftrightarrow b = c$$
>Thus the value $b$ such that $S(b) = a$ is unique.



 #### Exercise 2.2.3
> [!exercise] Prove all the following properties of order:
> 

> [!solution] 1. $a \geq a$
> Since $a + 0 = a$ and $0 \in \mathbb{N}$, $a \geq a$

> [!solution] 2. $a \geq b \land b\geq c \implies a\geq c$
> Since $a \geq b$ and $b \geq c$, there exists natural numbers $d$ and $e$ such that $a = b + d$ and $b = c + e$. Then $$a = b + d = c + e + d$$ and since $e + d$ is a natural number, therefore there is a natural number $e + d$ such that $a = c + e + d$, thus $a \geq c$

> [!solution] 3. $a \geq b \land b \geq a \implies a = b$
>  Since $a \geq b$ and $b \geq a$, there exists natural numbers $c$ and $d$ such that $a = b + c$ and $b = a + d$. Then $$a = b + c = a + d + c = a + 0$$ By the cancellation law, $c + d = 0$, and therefore $c = d = 0$. Therefore, $a = b + 0 \Leftrightarrow a = b$

> [!solution] 4. $a \geq b \iff a + c \geq b + c$
>  Since $a \geq b$, there exists a natural number $d$ such that $a = b + d$. Then $a + c = b + d + c = b + c + d$. Since there is a natural number $d$ such that $a + c = b + c + d \implies a + c \geq b + c$. Now, if $a + c \geq b + c$, there exists a natural number $e$ such that $a + c = b + c + e \implies a = b + e$ (by the cancellation law), therefore the exists a natural number $e$ so that $a = b + e \implies a \geq b$

> [!solution] 5. $a < b \iff S(a) \leq b$
> We prove this via contradiction. Assume that there are two natural numbers $a, b$ such that $a < b$ and $S(a) > b$. Then there exists positive natural numbers $c, d$ such that $b = a + c$ and $S(a) = b + d$. Then $$S(a) = b + d = a + c + d \geq a + 1 + 1 = a + 2$$ but $S(a) = a + 1$, thus leading to $1 \geq 2$, which is a paradox. Thus, $a < b$ if $S(a) \leq b$. The equivalent statement can be simply proven by recognizing that if $b \geq S(a)$ then $b \geq S(a) > a$ 

> [!solution] 6. $a < b \iff \exists d > 0: b = a + d$
> If $a < b$, then there exists a natural number $d$ such that $b = a + d$. Since $a < b \implies a \neq b \implies a + d \neq a + 0 \implies d \neq 0 \implies d \text{ is positive}$. On the other hand, if $b = a + d$ and $d > 0$, then $$b = a + d > a + 0 = a$$ (since $a + d \neq a + 0$ and $a + d \geq a + 0 = a$) 

#### Exercise 2.2.4

> [!exercise] Proof of trichotomy of order: $$\forall a, b \in \mathbb{N}: a < b \oplus a = b \oplus a > b$$
> 

>[!solution]
>First, we show that more than one of the statements can be true at the same time. If $a < b$ or $a > b$ then $a \neq b$, and therefore it invalidates $a = b$ (and if the equality is true, it automatically invalidates the other 2). If $a < b$ or $a > b$, then $a = b$, a contradiction
> 
 Now we show that one of them hold at any given moment. We keep $b$ fix and induct on $a$. When $a = 0$, we have $0 \leq b$ for all $b$ (since $\exists b \in \mathbb{N}: 0 + b = b \implies 0 \leq b$) so we have either $0 = b$ or $0 < b$, which proves the base case. Now suppose we have proven the proposition for $a$, and now we prove it for $S(a)$. If $a \geq b$ then $S(a) > a \geq b$. If $a < b$, then either $S(a) = b$ or $S(a) < b$, and either case we're done


#### Exercise 2.2.5

> [!exercise] Proof of the property of strong induction: If $m_0$ is a natural number, and $P(m)$ is a property on the naturals, that if for all natural numbers $a: m_0 \leq a < m: P(a) \implies P(m)$, then $P(m)$ is true for all natural numbers $m \geq n$

> [!solution]
> Define $Q(n)$ as the property that $P(m)$ holds for all $m_0 \leq m < n$ and that $Q(n)$ is true for all $n \leq m_0$. For the base case, we note that $0 \leq m_0$ for all integer $m_0$, therefore $Q(0)$ is true. Now, assume that $Q(k)$ is true for an integer $k$: $$\forall a \in \mathbb{N}, [m_0 \leq a < k: P(a)] \implies P(k)$$, and we wish to prove that $Q(n)$ is true for $n = S(k)$. Using the trichotomy of order, we have $S(k) \leq m_0$ or $S(k) > m_0$. If $S(k) \leq m_0$, then the statement $Q(S(k))$ is vacuously true. Otherwise: if $S(k) > m_0$, then either $k = m_0$ or $k > m_0$. If $k = m_0$, then the statement $Q(k)$ is automatically true ($Q(m_0)$ is true), otherwise, we note: $$Q(k): \forall a \in \mathbb{N}, m_0 \leq a < k: P(a) \implies P(k)$$, therefore the property $P$ is true for all natural numbers between $m_0$ and $k$. We finally note: $$\forall a \in \mathbb{N}, m_0 \leq a < S(k): P(a) \implies P(S(k)) \implies Q(S(k))$$ Q.E.D

 #### Exercise 2.2.6

> [!exercise] Prove the property of backwards induction: If $P(n)$ is true, and if $P(S(m))$ is true means $P(m)$ is true, then $P(m)$ is true for all natural numbers $n \leq m$ 

>[!solution]
>Define $Q(n)$ as the statement that "$P(m)$ holds for all $m \leq n$". Consider $Q(0)$, we note that $P(0)$ is true, and also holds for all $m \leq 0 \implies m = 0$, therefore $Q(0)$ is true. Now assume $Q(n)$ holds for $n = k$, that is, $P(n)$ holds true for all natural numbers lower or equal to $k$: $$\forall m \in \mathbb{N}, m \leq k: P(k)$$ Consider $Q(S(k))$: $$\forall m \in \mathbb{N}, m \leq S(k): P(m)$$ For all natural numbers $m \leq S(k)$, either $m \leq k \implies P(m)$ or $m = S(k)$. If we assume that $P(S(k))$ holds, then $P(S(k)) \implies P(n)$. This means that $P$ holds for all natural numbers from $1$ to $k$ and $S(k)$, $$\forall m \in \mathbb{N}, 1 \leq m \leq S(k): P(m) \implies Q(S(k))$$ therefore the statement holds

#### Exercise 2.2.7

> [!exercise] Prove the principle of induction starting from base case $n$: If $P(n)$ is true and $P(m)$ is true means $P(S(m))$ is true, then $P(m)$ is true for all natural numbers $m \geq n$.

>[!solution]
>Since $m \geq n \implies \exists a \in \mathbb{N}: m = a + n$, the problem statement is equivalent to:
> > Prove $P(a + n)$ is true for all natural numbers $a$
> 
> Let $Q(a)$ be the proposition that $P(a + n)$ is true. We can rewrite the statement in the problem as: 
> 
> We have the base case $Q(0)$ is always true (since $P(0 + n) = P(n)$ is true). Now assume that $Q(k)$ is true for some $a= k$, that is, $P(k + n)$ is true. Then $P(S(k + n)) = P(S(k) + n) = Q(S(k))$  is true, and therefore $Q(S(k))$ is true. Therefore, $Q(k)$ is true for all natural numbers $k$, Q.E.D

## 2.3: Multiplication

### Multiplication

We now allow ourselves to fully utilize the properties of addition and ordering. E.g. we can write $a + b + c = c + b + a$ and consider that statement automatically true.

> [!Definition] Multiplication
> Multiplication between natural numbers is defined as follows: $0 \times m = 0$, and $S(n \times m) = (n \times m) + m$

We can prove that the product of two natural numbers is a natural number.

> [!proof] Proof that the product of two natural numbers is a natural number.
> For a natural number $m$, We note that $0 \times m = 0$ is a natural number. Now, for a natural number $k$, assume that $k \times m$ is a natural number, then $S(k) \times m = k \times m + m$ is a natural number since it's a sum of two natural numbers. Thus we conclude that $n \times m$ is a natural number for natural numbers $m, n$.

> [!commentary] We can define multiplication inductively as: 
> $$a \times m = \underbrace{m + m + \ldots + m}_\text{$a$ times}$$
> We can prove this statement:
> > [!proof] Proof of the non-recursive definition of multiplication
> > We take two natural numbers $m, n$. Now, for the base case, we have $$0 \times m = 0 = \underbrace{m + m + \ldots + m}_\text{0 times}$$, and now assume that $k \times m = \underbrace{m + m + \ldots + m}_\text{k times}$. We have: $$\begin{matrix}S(k) \times m = \underbrace{m + m + \ldots + m}_\text{S(k) times} \\= \underbrace{m + m + \ldots + m}_\text{k + 1 times} \\= \underbrace{m + m + \ldots + m}_\text{k times} + \underbrace{m + m + \ldots + m}_\text{1 time} = k \times m + m\end{matrix}$$ which is always true due to the definition of the multiplication


> [!proof] Lemma: $\forall n \in \mathbb{N}: n \times 0 = 0$
> We proof this using induction. We note that $0 \times 0 = 0$. Assume that $k \times 0 = 0$ for a natural number $k$. We have: $$S(k) \times 0 = (k \times 0) + 0 = 0 + 0 = 0$$ and therefore $n \times 0 = 0$ for all natural numbers $n$

> [!Proof] Lemma: $\forall n \in \mathbb{N}: n \times 1 = n$
> We prove this using induction, note that $0 \times 1 = 0$. Assume that the statement $n\times 1 = n$ is true for some $n = k$, that is $k \times 1 = k$ for a natural number $k$. We prove the statement for $n = S(k)$: $$S(k) \times 1 = (k \times 1) + 1 = k + 1$$, which is always true for all $k$ => Q.E.D

We now use this to proof that multiplication is commutative in [[#Exercise 2.3.1]]

With that proven, we can now abbreviate the multiplication $n \times m$  as $nm$ and use the convention that multiplication takes precedence over addition (so e.g. $3 \times 5 + 2 = 15 + 2 = 17$ ).

> [!definition] Natural numbers have no zero divisors
> Let $m, n$ be natural numbers, then $m \times n = 0$ if at least one of $m, n$ is equal to zero. In particular, if both $n$ and $m$ is positive, then $nm$ is positive.

Proof: [[#Exercise 2.3.2]]

We can also prof that multiplication is distributive.

> [!proof] Proof that multiplication is distributive: $$\forall a, b, c \in \mathbb{N}: a(b + c) = ab + ac$$
> Proof: we induct on $c$. For base case $c = 0$: $$a(b + c) = ab = ab + 0 = ab + a\times 0$$ Now assume that the hypothesis is correct for $c = k$: $$a(b + k) = ab + ak$$ we have for $c = S(k)$: $$a(b + S(k)) = a \times S(b + k) = S(b + k) \times a = (b + k)a + a = ba + ka + a$$ and $$ab + aS(k) = ba + S(k)a = ba + ka + a$$ thus $$a(b + c) = ab + ac$$


Using this, we can also prove that multiplication is associative in [[#Exercise 2.3.3]]

> [!proof] Multiplication preserves order: $$\forall a, b, c \in \mathbb{N}: c > 0 \implies (a < b \Leftrightarrow ac < bc)$$
> Since $a < b$, we have $b = a + d$ for some positive $d$, therefore $$bc = (a + d)c = ac + dc$$ Since $d$ and $c$ are both positive, $dc$ is positive, and $bc$ is therefore the sum of $ac$ and a positive number, therefore $ac < bc$.
> > [!commentary] 
> > In the case $a > b$, a similar argument can be used to show $ac > bc$.

We can also apply the cancellation law: 

> [!proof] Cancellation Law: if $c$ is a nonzero natural number, then for natural numbers $a$ and $b$: $$ac = bc \implies a = b$$
> If $c = 1$, one obtains:
> $$a \times 1 = b \times 1 = a = b$$ which is true. Now assume the statement holds for $c = k: ak = bk \implies a = b$. Let $c = S(k)$:
> $$\begin{matrix}aS(k) = bS(k) \\\implies S(k)a = S(k)b \\\implies ak + a = bk + b \\\implies a = b \end{matrix}$$
> where we note that the last equality is due to applying the cancellation law for addition and the hypothesis $ak = bk$. Thus $ac = bc \implies a = b$ for $c > 0$.

Now we can also derive a *number-theoretic division*, which is: 

> [!definition] Given a natural number $n$ and positive natural number $q$, there exists natural numbers $m$ and $r$ such that $0 \leq r < q$ and $n = mq + r$

For proof see [[#Exercise 2.3.5]]

We can also define exponentiation:

> [!definition] Exponentiation
> Given two natural numbers $m, n$, we define $m^n$ as $1$ if $n = 0$ and $$m^{S(n)} = m^n \times m$$

Thus we have $x^1 = x$, $x^2 = x \times x$, $\ldots$ 

### Exercises

#### Exercise 2.3.1

> [!exercise] Proof that multiplication is commutative: $$\forall m, n \in \mathbb{N}: n \times m = m \times n$$

>[!solution]
>We have for $n = 0$: $$0 \times m = m \times 0 = 0$$ Now assume that $m \times n = n \times m$ for some natural number $n$. We need to proof that $m \times S(k) = S(k) \times m$ for natural numbers $m, k$. We have $$S(k) \times m = (k \times m) + m $$
> We seek to evaluate $m \times S(k)$ for some $k$. Using the inductive definition above, one obtains: $$\begin{matrix}m \times S(k) = \underbrace{S(k) + S(k) + \ldots + S(k)}_\text{$m$ times} \\ = \underbrace{S(k) + S(k) + \ldots + S(k)}_\text{$m$ times} \\ = \underbrace{k + 1 + k + 1 + \ldots + k + 1}_\text{$m$ times} \\ = \underbrace{k + k + \ldots + k}_\text{$m$ times} + \underbrace{1 + 1 + \ldots + 1}_\text{$m$ times} \\= m \times k + m \times 1  \\ = k\times m + m = S(k) \times m\end{matrix}$$ where we use the fact that $k \times m = m\times k$ per the assumption and $m \times 1 = m$ as the above. Thus the statement is true for all natural numbers $m, n$.

#### Exercise 2.3.2

> [!exercise] Proof that the product of two natural numbers is zero if and only if at least one of them is zero: $$\forall m, n \in \mathbb{N}: m \times n = 0 \iff m = 0 \lor n = 0$$

>[!solution]
>For either $m$ or $n$ equal to zero, we have: $mn = m \times 0 = 0$ or $mn = 0 \times n = 0$. Therefore, we need to prove that $mn$ is positive for positive natural numbers $m, n$. We note that since $m$ is positive, $m = S(k)$ for some value $k$ (proven in [[#Exercise 2.2.2]]), then we have $$mn = S(k) \times n = k \times n + n \geq n$$ (since it is the result of a natural number added to $n$). Since $n$ is positive, it follows that the value $mn$ is also positive, Q.E.D

#### Exercise 2.3.3

> [!exercise] Prove that multiplication is associative: $$\forall a, b, c \in \mathbb{N}: (a \times b) \times c = a \times (b \times c)$$

>[!solution]
>We induct on $c$. If $c = 0$, we have: $$(a \times b) \times 0 = a \times (b \times 0) = 0$$ Now assume the statement is true for $c = k$, that is $(a \times b) \times k = a \times (b \times k)$. Let $c = S(k)$, we obtain: $$(a \times b) \times S(k) = S(k) \times (a \times b) = (k \times (a\times b)) + (a \times b)$$ and $$\begin{matrix}a \times (b \times S(k)) \\= a \times (S(k) \times b) \\= a \times (k \times b + b) \\= a \times (k \times b) + a \times b \\=  a \times (b \times k) + a \times b \\= (a \times b) \times k + a \times b =\end{matrix}$$ and the two values are equal because $(a \times b) \times k = a \times (b \times k)$. Therefore Q.E.D

#### Exercise 2.3.4

> [!exercise] Proof that $$\forall a, b \in \mathbb{N}: (a + b)^2 = a^2 + 2ab + b^2$$

>[!solution] 
>We obtain:
> $$\begin{matrix}(a + b)^2 \\= (a + b)(a + b) \\= a(a + b) + b(a + b) \\= a^2 + ab + ab + b^2 \\= a^2 + 2ab + b^2\end{matrix}$$ Q.E.D

#### Exercise 2.3.5

> [!exercise] Proof of number-theoretic natural number division: for all natural numbers $n$ and positive numbers $q$ there exists natural numbers $m$ and $r: 0 \leq r < q$ such that $$n = mq + r$$

>[!solution]
>We induct on $n$. With $n = 0$, we have: $n = 0q + 0$, therefore we have $m = 0$ and $r = 0$. Now, assume the hypothesis is true with $n = k$, that is, there exists natural numbers $m$ and $r$ such that $0 \leq r < q$ and $k = mq + r$. We have: $$S(k) = k + 1 = mq + r + 1 = mq + S(r)$$ Since $r < q$, we have either $S(r) < q$ or $S(r) = q$. If $S(r) < q$, we can conclude the process since it still results in two values $m' = m, r' = S(r)$ satisfying the original hypothesis. Otherwise if $S(r) = q$: $$S(k) = mq + S(r) = mq + q = S(m) \times q + 0$$ and therefore there exists 2 values satisfying the conditions: $m' = S(m), r' = 0$, Q.E.D


# 3. Set Theory

## 3.1. Fundamentals

### Definition of sets

We define some axioms for sets.

> [!definition] (Informal) set
> We define a set $A$ to be any unordered collection of objects.

For an object $x$, it either lies inside the set (which is noted as $x \in A$ ) or not in it ($x \not\in A$). For example, if $A = \set{1, 2, 3}$, then $3 \in A$ and $5 \not\in A$.

However, this definition alone won't let us do much. 

> [!definition] First axiom of set theory
> A set is also an object, which means it can also lie inside other sets.

e.g. if $A = \set{1}$ and $B  = \set{\set{1}, 2}$, then $A \in B$.

> [!commentary] Natural numbers in Pure Set Theory
> In pure set theory, all objects are sets. We can identify the natural numbers in this system as well, e.g. we denote the nuber $0$ with the empty set $\set{}$, and the number $1$ as the set containing the set equivalent to the number zero $1 = \set{0} = \set{\set{}}$. We can generalize back to the Peano axioms and have that $$0 = \set{} = \emptyset$$ and $$S(n) = \Set{i \mid 1 \leq i \leq n}$$
> But natural numbers are more useful to be described as "cardinalities" of sets, rather than being sets themselves.

We then want to consider set equality, that is, when are two sets $A$ and $B$ equal? We can formalize this with an axiom:

> [!definition] Second axiom of set theory
> Two sets $A$ and $B$ are equal if for all elements of $A$, they belong to $B$ and vice versa. $$A = B \iff (\forall x \in A: x \in B) \land (\forall y \in B: y \in A)$$

Example: $\set{1, 2, 3} = \set{2, 3, 1}$

We turn into the issue of which objects are sets. This is similar to how we defined natural numbers: starting from $0$ and use the increment function $S(n)$. We do the same for sets, starting from the empty set:

> [!definition] Third axiom of set theory
> The empty set $\emptyset$ is a set that contains no elements, i.e. nothing belongs inside of it. $$\nexists x: x \in \emptyset$$

If a set is not equal to the empty set, it is called *non-empty*. We note that:

> [!proof] Lemma 3.1.5: Proof that every non-empty set has an element: $$A \neq \emptyset \implies \exists x: x \in A$$
> We prove by contradiction. If $A$ has no elements, there would be no object $x$ inside of $A$, and therefore $x \in A \iff x \in \emptyset$ (which is always false) and therefore $A = \emptyset$.

Using this lemma, we say that if we are given a set $A$, then we are allowed to "choose" an element of $A$. We can also choose an finite number of elements from a finite number of non-empty sets, this is called *finite-choice:* 

$$
\exists (x_1, x_2, \ldots, x_n) \in \bigcup_{i=1}^n A_i: \forall i, 1 \leq i \leq n: x_i \in A_i
$$

But in order to pick from infinitely many sets, we need the *axiom of choice*, which we will explain later.

> [!commentary] The empty set v.s. the number $0$
> Note that the empty set is not necessarily the same as the number $0$, since one is a set, another is simply a number. However, the cardinality of the empty set is $0$.

However, we only managed to define the empty set. Thus, we have a fourth axiom.

> [!definition] Fourth axiom of set theory
> If $a$ is an object, then there exists a *singleton set* $\set{a}$ that only contains $a$, that is: $y \in \set{a} \iff y = a$ . There's also a *pair set* $\set{a, b}$ that only contain two objects $a$ and $b$, and $y \in \set{a, b} \iff (y = a) \lor (y = b)$



> [!commentary] Generalized Fourth Axiom
> However, we can also define sets of larger sizes. Given $n$ objects $a_1, a_2, \ldots, a_n$, we can define a set $\set{a_1, a_2, \ldots, a_n}$ that has $$y \in \set{a_1, a_2, \ldots, a_n} \iff \exists i, 1 \leq i \leq n: y = a_i$$

> [!commentary] The sets of the empty set
> Since $\emptyset$ is a set, and therefore an object, there exist the singleton set $\set{\emptyset}$ and the pair set $\set{\emptyset,\set{\emptyset}}$. Note that they are all different.

We can also build large sets via the union.

### The subset, the union, the intersection, and the difference

Repeatedly applying the union allows us to define sets with $n$ elements, for an arbitrary natural number $n$. However, the idea of applying the operator $n$ times has yet to be defined.

That being said, we note that some sets are larger than others. We define the concept of a *subset*


> [!definition] The Subset
> Given a set $A$, we say that a set $B$ is a *subset* of $A$ if for all elements that are in $B$, they are also in $A$, and denote this as $A \subseteq B$: $$A \subseteq B \iff \forall x \in A: x \in B$$

> [!commentary] The subset relation 
> We can therefore apply this on a single element. Given sets $A, B$ and an element $x \in A$ and $A \subseteq B$, then $x \in B$. 
> 
> Otherwise, if $A \subseteq B$ and $x \not\in B$, then $x \not\in A$

> [!definition] The proper subset
> We also say that the set $A$ is a proper subset of $B$ if $A \subseteq B$ and $A \neq B$ and denote this as $A \subset B$. $$A \subset B \iff A \subseteq B \land A \neq B$$


In example: $\set{1, 2, 4} \subseteq \set{1, 2, 3, 4, 5}$ 

Also, we note

> [!proof] Proof that for all set $A$: $A \subseteq A$ and $\emptyset \subseteq A$. 
> We have that for all elements of $A$, they are already in $A$. This means that a set $A$ is always a subset of itself. 
> 
> We can prove that $\emptyset \subseteq A$ because $\forall x \in \emptyset$, the statement would be false if there exists one value of which that doesn't belong in $A$. But since the empty set has no elements, it suffices to say that all "elements" of the empty set would be in $A$. Therefore $\emptyset \subseteq A$

We also say that sets are *partially ordered* by the relation of inclusion, that is, if $A \subseteq B$ and $B \subseteq C$, then $A \subseteq C$. However, the partial order comes form the fact that there are sets that can't be "compared via this operator", e.g. $\set{1}$ and $\set{0}$ in which neither is the subset of the other. Meanwhile, an 

> [!proof] $$A \subseteq B \land B \subseteq C \implies A \subseteq C$$
> If $A = \emptyset$, then the hypothesis $A \subseteq C$ is already true. Otherwise, there exists an element $x \in A$. Since $A \subseteq B, x \in B$, and $x \in B \implies x \in C$. This applies for all elements $x \in A$, therefore $A \subseteq C$. 
> > [!commentary] 
> > This relation also applies to the strong subset relation $\subset$, and the equality relation $=$

We also note that 

> [!proof] If $A \subseteq B$ and $B \subseteq A$, then $A = B$.
> We note that this relation means that every element of $A$ is in $B$ and every element of $B$ is in $A$, which indeed corresponds to the definition of the set equality.


> [!commentary] About the less-than-or-equal relation $\leq$ and the subset relation $\subseteq$
> Note that they corresponds to different types of objects, and so can not be used accordingly. 

> [!commentary] The subset relation $\subseteq$ and the element-in-set $\in$ relation 
> Similarly, these relations are different. For example: $$\begin{matrix}2 \in \set{1, 2} \\ \set{2} \subset \set{1, 2}\end{matrix}$$ One applies to the object $2$, the other applies to the set $\set{2}$

We also can create subsets via the following:

> [!definition] Axiom of specification
> Let $A$ be a set and $P(x)$ be a property pertaining to $x$ for each $x \in A$. Then there exists a subset $\set{x \in A \mid P(x)}$ that $$y \in \set{x \in A \mid P(x)} \iff y \in A, P(y)$$


With this, we establish the union

> [!definition] The Union
> For two sets $A$ and $B$, there exists an union of $A$ and $B$ as the set containing all elements belonging to either set. $$A \cup B = \set{x \mid x \in A \lor x \in B}$$ In other words, for any object $x$:
> $$x \in A \cup B \iff x \in A \lor x \in B$$

> [!commentary] Property of an element in an union
> We note that due to the definition above, we have that: $$x \in A \implies \forall B: x \in A \cup B$$
> for a set $A$.


Repeatedly applying the union allows us to define sets with $n$ elements, for an arbitrary natural number $n$. However, the idea of applying the operator $n$ times has yet to be defined.

---


We can also define the set intersection.


> [!definition] Intersection of two sets
> Given two sets $A$ and $B$, we define their intersection $A \cap B$ as the set containing elements from both of them, in other words: $$A \cap B = \set{x \mid x \in A \land x \in B}$$ and $$x \in A \cap B \iff x \in A \land x \in B$$

> [!commentary] Relation of the intersection
> Similar to the union, we have the following property: $$x \not\in A \implies \forall B: x \not\in A \cap B$$

> [!commentary] The intersection of two sets is a subset of both sets
> Consider two sets $A$ and $B$ and their intersection. Since all the elements of the intersection would be contained in either set, the intersection is a subset of both sets.

We also have



> [!proof] If $A \cap B = \emptyset$ and $A \cap C = \emptyset$ then $A \cap (B \cup C) = \emptyset$
> This is proven simply by noting that if $\forall x: (x \in B \lor x \in C \implies x \notin A) \implies \forall x: x \in (B \cup C) \implies x \notin A \implies A \cap (B \cup C) = \emptyset$

For example: $\set{1, 2} \cap \set{2, 3} = \set{2}$

Two sets $A, B$ are *disjoint* if their intersection is empty: $A \cap B = \emptyset$, which is different from being distinct $A \neq B$. For example: $\set{1, 2} \neq \set{2, 3}$ and $\set{1, 2} \cap \set{2, 3} = \set{2} \neq \emptyset$, while $\emptyset \cap \emptyset = \emptyset$ (since the empty set has no elements) and $\emptyset = \emptyset$. Thus it suffices to prove that two sets are disjoint if any element in one set can not be in the other.


> [!definition] The difference
> Given two sets $A$ and $B$, we define the set $A \backslash B$ as the set whose elements are in $A$ and not in $B$. In other words: $$A \backslash B = \set{x \mid x \in A \land x \not\in B}$$

We immediately have the following: 

> [!proof] A set's difference with itself is the empty set: $$X \backslash X = \emptyset$$
> We note that $$X \backslash X = \set{x \mid x \in X \land x \notin X} = \emptyset$$
### Axiom of Replacement and Axiom of Infinity

We define the *axiom of replacement*

> [!definition] Axiom of Replacement
> Let $A$ be a set. For each element $x \in A$, suppose we have a statement $P(x, y)$ that is true for at most one value of $y$. Then there exists a set $B = \set{y \mid P(x, y), \forall x \in A}$ where $$z \in B \iff \exists x \in A: P(x, z)$$

For example: $$\set{n \in \set{1, 2, 3, 4, 5} \mid n < 3} = \set{1, 2}$$

Since the condition of $P$ says that there is at most one $y$ that satisfies the $P(x, y)$  statement, if we apply the special condition $y = f(x)$ for some $f$, then we obtain a set of the form $$\set{f(x) \mid x \in A}$$
for a given set $A$. We also can combine the axioms to create a set of a more generalized form: $$\set{f(x) \mid x \in A, P(x)}$$

---

We now formalize the set of natural numbers

> [!definition] Axiom of Infinity
> There exists a set $\mathbb{N}$ that satisfies the Peano axioms.



### Summary: The set theory axioms

> [!definition] The set axioms
> We establish the following axioms:
> 1. *Sets are objects*: Sets are objects, and sets can contain other sets.
> 2. *Equality of sets*: Two sets are equal if and only if every element of one set is an element of the other. $$A = B \iff (\forall x \in A: x \in B) \land (\forall y \in B: y \in A)$$
> 3. *The empty set*: There exists a set $\emptyset$ with no elements, called the *empty set*. In other words, no object belongs to the empty set. $$\exists \emptyset: \nexists x: x \in \emptyset$$
> 4. *The singleton set and pair set*: 
> 	1. For any object $a$, there exists a set containing only $a$: $$\forall a: \exists \set{a}: \begin{cases}a \in \set{a} \\ \forall x \neq a: x \not\in \set{a}\end{cases}$$
> 	2. For any two objects $a, b$, there exists a set containing both of them. $$\forall a, b: \exists \set{a, b}: \begin{cases}a \in \set{a, b} \\ b \in \set{a, b} \\ \forall x: x \neq a \land x \neq b \implies x \not\in \set{a, b}\end{cases}$$
> 5. *Subsets*: Given two sets $A, B$, we say that $A$ is a subset of $B$ and denote $A \subseteq B$ if and only if every element of $A$ is in $B$. $$A \subseteq B \iff \forall x \in A: x \in B$$
> 	1. We also call $A$ a *proper subset* of $B$ if $A \subseteq B$ and $A \neq B$
> 6. *The union*: Given two sets $A, B$, the union $A \cup B$ is defined as the set whose elements is either in $A$ or in $B$. $$A \cup B = \set{x \mid x \in A \lor x \in B}$$
> 7. *The intersection*: Given two sets $A, B$, the intersection $A \cap B$ is defined as the set of elements that are in *both* sets. $$A \cap B = \set{x | x \in A \land x \in B}$$
> 8. *The difference*: Given two sets $A, B$, the difference $A \backslash B$ is defined as the set of elements that are in $A$ but not in $B$. $$A \backslash B = \set{x | x \in A \land x \not\in B}$$
> 9. *Axiom of specification:* Let $A$ be a set for all $x \in A$, there is a statement $P(x)$ for each $x$ that is either true or false. Then there exists a set $$\set{x \in A \mid P(x)}$$ such that $$y \in \set{x \in A \mid P(x)} \iff y \in A \land P(y)$$
> 10. *Axiom of replacement*: Let $A$ be a set and for all elements $x \in A$ there is a statement $P(x, y)$ such that there is at most one $y$ for which $P(x, y)$ is true, then there exists a set $\set{y \mid P(x, y) \forall x \in A}$ such that $$\forall z \in \set{y \mid P(x, y) \forall x \in A} : P(x, z)$$
> 	1. This can also be abbreviated that given a mapping $y = f(x) \forall x \in A$, then there exists a set of the type $\set{f(x) \mid x \in A}$  
> 11. *Axiom of infinity*: There exists a set $\mathbb{N}$ whose elements are called natural numbers, satisfying the Peano axioms in [[#2.1. The Peano Axioms]]

#### Extra: The ZF axioms

Note that the theory above is somewhat consistent with the more formal $ZF$ axioms of set theory. The $ZF$ axioms are as follows:

> [!definition] ZF axioms
> 1. *Extensionality:* Two sets are the same if their elements are the same. $$\forall A, B: (z \in A \iff z \in B) \implies A = B$$
> 2. *Regularity:* Every set $X$ contains a member $Y$ such that $X$ and $Y$ are disjoint. $$\forall X: X \neq \emptyset \implies \exists y: y \in X \land y \cap X = \emptyset$$
> 3. *Schema of specification:* Every set $Z$ has a subset $Y$ whose elements $x$ satisfy a formula $\phi(x, z, w_1, w_2, \dots, w_n)$. $$\forall Z, \underset{1 \leq i \leq n}{\forall w_i} : \exists Y, \forall x \in Y \Rightarrow x \in Z \land \phi(x, w_1, w_2, \ldots, w_n, z)$$
> 	1. This axiom can be used to construct the empty set. Given a set $A$, we construct the empty set as follows: $$\emptyset = \set{x \in A \land x\notin A}$$ where the relation $x \notin A$ is defined as $\neg(x \in A)
> 4. *Pairing:* If $X$ and $Y$ are sets, then there exists a set that contain $X$ and $Y$ as elements. $$\forall X, Y: \exists Z, X \in Z \land Y \in Z$$
> 5. *Union:* For a set of sets $F$, there exists a sets $A$ containing every element that is a member of a set in $F$. $$\forall F: \exists A, \forall x: (x \in A \iff \exists Y \in F: x \in Y \land Y \in F)$$ or equivalently: $$\forall F, \exists A: \forall Y, \forall x: x \in Y\land Y\in F \implies x\in A$$
> 6. *Replacement:* The image of a set under any function is a set. (and no I refuse to explain this) $$\begin{matrix}\forall A, \underset{1 \leq i \leq n}{\forall w_i}: (\forall x \in A \implies \exists! y: \phi(x, y, A, w_1, w_2, \dots w_n)) \\\implies \exists B: \forall x \in A, \exists y, y \in B \land \phi(x, y, A, w_1, w_2, \dots w_n)\end{matrix}$$
> 7. *Infinity:* Let $S(A) = A \cup \set{A}$ for a given set $A$. Then there exists a set $N$ such that: $$\exists N: (\emptyset \in N) \land (\forall x \in N: S(x) \in N)$$ This axiom also implies the existence of infinite sets.
> 8. *Powerset:* For any set $A$, there exists a set $\mathcal{P}(A)$ that contains all subsets of $A$. $$\forall A: \exists \mathcal{P}(A): \forall X \subseteq A \implies X \in \mathcal{P}(A)$$

and a ninth added axiom, called the *axiom of choice* , that in essence, adds well orders to sets. 

#### Axiom of Choice

We can assume a binary relation $R(x, y)$ is a statement on two variables $x, y$ that is either true, or false and satisfies the following axioms: 

> [!definition] Total orders
> A total-order $R$ is a statement $R(x, y)$ on some set $X$ that holds the following properties: 
> 1. *Reflexivity:* $\forall x \in X: R(x, x)$
> 2. *Transitivity:* $\forall a, b, c \in X: R(a, b) \land R(b, c) \implies R(a, c)$
> 3. *Antisymmetric:* $\forall a, b \in X: R(a, b) \land R(b, a) \implies a = b$
> 4. *Strongly connected:* $\forall a, b \in X: R(a, b) \lor R(b, a)$

> [!definition] Well-order
> Given the definition of the total order above, then a well-order on a set $X$ is the property that every non empty subset has a minimum element. 

Symbollically:

$$\forall X:\emptyset\notin X \implies   \exists R:\forall S \subseteq X: \exists s \in S: \forall a \in S, R(s, a)$$

### Properties of set operations

We establish the following rules.

> [!definition] De Morgan Laws 
> Let $A, B, C$ be sets and $X$ be a set that contain $A, B, C$ as subsets. Then:
> 1. $A \cup \emptyset = A$ and $A \cap \emptyset = \emptyset$
> 2. $A \cup X = X$ and $A \cap X = A$
> 3. $A \cap A = A$ and $A \cup A = A$
> 4. $A \cup B = B \cup A$ and $A \cap B = B \cap A$
> 5. $(A \cup B) \cup C = A \cup (B \cup C)$ and $A \cap (B \cap C) = (A \cap B) \cap C$
> 6. $A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$ and $A \cup (B \cap C) = (A \cup B) \cap (A \cup C)$
> 7. $A \cup (X \backslash A) = X$ and $A \cap (X \backslash A) = \emptyset$
> 8. $X \backslash (A \cup B) = (X \backslash A) \cap (X \backslash B)$ and $X \backslash (A \cap B) = (X \backslash A) \cup (X \backslash B)$

For proof, see [[#Exercise 3.1.6]]
### Exercises

#### Exercise 3.1.1

> [!exercise] Let $a, b, c, d$ be objects such that $\set{a, b} = \set{c, d}$. Show that at least one of $a = c \land b = d$ and $a = d \land b = c$ holds

>[!solution]
>If $\set{a, b} = \set{c, d}$, then $a \in \set{c, d}$, which means either $a = c$ and $a = d$. Without loss of generality, assume $a = c$. Since $b \in \set{c, d}$, then either $b = c$ or $b = d$. 
> 
> If $b =c$, we have $a = b = c$ and either $d \neq c \implies d \not\in \set{a, b}$ (since $\set{a, b} = \set{c, c} = \set{c}$) which is invalid (since it would indicate $\set{a, b} \neq \set{c, d}$), or $d = c$, in which case $d \in \set{a, b} = \set{c}$, which makes the statement valid as $a = b = c=  d$. 
> 
> If $b \neq c$, then $b = d$ since $b \in \set{c, d}$. We can similarly prove other cases.

#### Exercise 3.1.2

> [!exercise] Prove that $\emptyset$, $\set{\emptyset}$, $\set{\set{\emptyset}}$ and $\set{\emptyset, \set{\emptyset}}$ are all distinct.

>[!solution]
>Let $A = \emptyset$ and $B = \set{\emptyset} = \set{A}$. Then the four sets corresponds to $A$, $B$, $\set{B}$ and $\set{A, B}$. We immediately have that $A \neq B \land A \neq \set{B} \land A\neq \set{A, B}$ since $A$ is the empty set and all the other set has elements. We have that $B \neq \set{B}$ since $B$ is a set and $\set{B} \not\subseteq B \implies B \neq \set{B}$. Similarly, $B \neq \set{A, B}$ since $B \not\in B$. Finally, we have $\set{B} \neq \set{A, B}$ since $A \not\in \set{B}$.
>  

#### Exercise 3.1.3

> [!exercise] Prove that $\set{a, b} = \set{ a} \cup \set{b}$ (other properties see [[#Exercise 3.1.6]])

> [!solution]
> $$\set{a} \cup \set{b} = \set{x \mid x \in \set{a} \lor x \in \set{b}} = \set{x \mid x = a \lor x = b} = \set{a, b}$$
> 


#### Exercise 3.1.4

> [!exercise] Prove that $A \subseteq B \land B \subseteq C \implies A \subseteq C$, $A \subset B \land B \subset C \implies A \subset C$ and $A \subseteq B \land B \subseteq A \implies A = B$

>[!solution]
>We prove the first statement. Let $x \in A$, then $A \subseteq B \implies x \in B$, and $B \subseteq C \implies x \in C$. Therefore $$\forall x \in A: x \in C$$ and therefore $A \subseteq C$. We prove similarly for the $\subset$ relation in the second statement.
> 
> For the third statement, note that: $$A \subseteq B \land B \subseteq A \implies (\forall x \in A: x \in B) \land (\forall y \in B: y \in A) \implies A = b$$

#### Exercise 3.1.5

> [!exercise] Show that for sets $A, B$, the statements $A \subseteq B$, $A \cup B = B$ and $A \cap B = A$ are logically equivalent.

>[!solution] 
>If $A \subseteq B$, then by [[#Exercise 3.1.6]] we have $A \cup B = B$ and $A \cap B = A$. 
> 
> If $A \cap B = A$ then $A = A \cap B \subseteq B$ and therefore $A \cup B = B$.
> 
> If $A \cup B = B$  then $A \subseteq A \cup B = B$ and therefore $A \cap B = A$

For proof of the latter two statements see [[#Exercise 3.1.7]]
#### Exercise 3.1.6

> [!exercise] Proof the properties in [[#Properties of set operations]]

We prove the sequence out of order.

> [!solution] 1. If $A \subseteq X$, then $A \cap X = A$ and $A \cup X = X$.
> We have: $$A \cap X = \set{x \mid x \in A \land x \in X}$$ But since every element that is in $A$ would already be in $X$ (because $A \subseteq X$), therefore the condition $x \in A \land x \in X$ would be equivalent to $x \in A$, and therefore $$A \cap X = \set{x \mid x \in A \land x \in X} = \set{x \mid x \in A} = A$$ Similarly, for the union: $$A \cup X = \set{x \mid x \in A \lor x \in X} = \set{x \mid x \in X} = X$$

> [!solution] 2. $A \cup \emptyset = A$ and $A \cap \emptyset = \emptyset$
> This immediately follows the statement above, noting that $\emptyset \subseteq A$ for all sets $A$.

> [!solution] 3. $A \cup A = A$ and $A \cap A = A$
> We note that for all sets $A$: $A \subseteq A$. Therefore this also follows from the statement above.

> [!solution] 4. $A \cup B = B \cup A$ and $A \cap B = B \cap A$
> We note that $$A \cup B = \set{x \mid x \in A \lor x \in B} = \set{x \mid x \in B \lor x \in A} = B \cup A$$ and $$A \cap B = \set{x \mid x \in A \land x \in B} = \set{x \mid x \in B \land x \in A} = B \cap A$$

> [!solution] 5. Proof that $(A \cup B) \cup C = A \cup (B \cup C)$ and $(A \cap B) \cap C = A \cap (B \cap C)$
> Consider $x \in (A \cup B) \cup C$. Then either $x \in C$ or $x \in (A\cup B)$. We have if $x \in C$ then: $$x \in C \implies x \in (B \cup C) \implies x \in A \cup (B \cup C)$$ Otherwise $$x \in (A \cup B) \implies x \in A \lor x \in B$$ If $x \in A \implies x \in A \cup (B \cup C)$ and $$x \in B \implies x \in B \cup C \implies x \in A \cup (B \cup C)$$
> 
> For the latter statement, let $x \in (A \cap B) \cap C$. Then $$\begin{matrix}x \in (A \cap B) \cap C \implies x \in (A \cap B) \land x \in C \\ \implies x \in A, B, C  \implies x \in B \cap C \\ \implies x \in A \cap (B \cap C)\end{matrix}$$

> [!solution] 6. Proof that $$A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$$ and $$A \cup (B \cap C) = (A \cup B) \cap (A \cup C)$$
> Let $x \in A \cap (B \cup C) \implies x \in A \land x \in (B \cup C)$ Since $x \in B \cup C \implies x \in B \lor x \in C$, if $x \in B$ we have: $$x \in B \land x \in A \implies x \in (A \cap B) \implies x \in (A \cap B) \cup (A \cap C)$$ and similarly for $x \in C$.
> 
> For the latter statement, let $x \in A \cup (B \cap C) \implies x \in A \lor (x \in B \land x \in C)$. If $x \in A$ then $$\begin{matrix}x \in A \implies x \in A \cup B \land x \in A \cup C \\ \implies x \in (A \cup B) \cap (A \cup C) \end{matrix}$$

> [!solution] 7. If $A \subseteq X$, then $A \cup (X \backslash A) = X$ and $A \cap (X \backslash A) = \emptyset$ 
> We have:$$A \cup (X \backslash A) = \set{x \mid (x \in A \land x \in X) \lor (x \in X \land x \not\in A)} = \set{x \mid x \in X} = X$$ because the condition $x \in A \lor x \not\in A$ always hold. We also have $$A \cap (X \backslash A) = \set{x \mid (x \in A) \land (x \in X \land x \not\in A)} = \emptyset$$ because the condition $x \in A \land x \not\in A$ is always false.

> [!solution] 8. If $A \subseteq X$ and $B \subseteq X$, then $X \backslash (A \cup B) = (X \backslash A) \cap (X \backslash B)$ and $X \backslash (A \cap B) = (X \backslash A) \cup (X \backslash B)$
> We have that if $x \in X \backslash (A \cup B)$, then $x \not\in (A \cup B) \implies x \not\in A \land x \not\in B$. Since $x \not\in A \implies x \in X \backslash A$ and $x \not\in B \implies x \in X \backslash B$, we have $$x \in (X \backslash A) \land x \in (X \backslash B) \implies x \in (X \backslash A) \cap (X \backslash B)$$
> 
> For the latter statement, let $x \in (X \backslash A) \cup (X \backslash B) \implies x \in (X \backslash A) \lor x \in (X \backslash B)$. If $x \in (X \backslash A)$ then: $$x \in (X \backslash A) \implies x \in X \land x \not\in A \implies x \in X, x \not\in A \cap B \implies x \in X \backslash (A \cap B)$$ and $$x \in (X \backslash B) \implies x \in X \land x \not\in B \implies x \in X, x \not\in A \cap B \implies x \in X \backslash (A \cap B)$$
> Therefore $X \backslash (A \cap B) = (X \backslash A) \cup (X \backslash B)$

#### Exercise 3.1.7 

> [!exercise] Prove that $A \cap B \subseteq A$ and $A \cap B \subseteq B$, and $C \subseteq A \land C \subseteq B \iff C \subseteq A \cap B$. Similarly, prove that $A \subseteq A \cup B$ and $B \subseteq A \cup B$ and therefore $A \subseteq C \land B \subseteq C \iff (A \cup B) \subseteq C$

>[!solution] 
>We note that $A \cap B$ is the set whose elements are in both $A$ and $B$, therefore it follows by definition that $\forall x \in A \cap B: x \in A \implies A \cap B \subseteq A$. Similarly, $A \cap B \subseteq B$.
> 
> For the latter statement, we have: $$(C \subseteq A) \land (C \subseteq B) \implies \forall x \in C: x \in A \land x \in B \implies \forall x \in C: x \in A \cap B \implies C \subseteq A \cap B$$ and for the reverse statement, we note that $$C \subseteq A \cap B \subseteq A\land C \subseteq A \cap B \subseteq B$$
> 
> Similarly, $A \cup B$ is the set that contains elements of both $A$ and $B$, and therefore it contains all elements of $A$ which means $A \subseteq A \cup B$ and $B \subseteq A \cup B$
> 
> Finally, we have: $$A \subseteq C \land B \subseteq C \implies \forall x: \in A \lor x \in B: x \in C \implies \forall x \in (A \cup B): x \in C \implies A \cup B \subseteq C$$ For the other statement, we note that $A \subseteq A \cup B \subseteq C$ and $B \subseteq A \cup B \subseteq C$, Q.E.D

#### Exercise 3.1.8

> [!exercise] Prove that $A \cap (A \cup B) = A$ and $A \cup (A \cap B) = A$
 
>[!solution]
>By [[#Exercise 3.1.6]], we have $A \subseteq A \cup B \implies A \cap (A \cup B) = A$ and $A \cap B \subseteq A \implies A \cup (A \cap B) = A$

#### Exercise 3.1.9 

> [!exercise] Proof that if $A \cup B = X$ and $A \cap B = \emptyset$ then $A = X \backslash B$ and $B = X \backslash A$ 

>[!solution]
>We have that $X = A \cup B = \set{x \mid x \in A \lor x \in B}$ and therefore every element $x \in X$ is either in $A$ or $B$. We have: $$\forall x \in A \implies x \in X, x \notin B \implies x \in X \backslash B$$ and therefore $A \subseteq X \backslash B$. We also have $$x \in X \backslash B \implies x \in \set{x \mid (x \in A \lor x \in B) \land x\notin B} \implies x \in {x \mid x \in A} \implies x \in A$$ and therefore $X \backslash B \subseteq A$. Since $A \subseteq X \backslash B$ and $X \backslash B \subseteq A$, $A = X \backslash B$. The statement $B = X \backslash A$ can be proven similarly.

#### Exercise 3.1.10

> [!exercise] Proof that $A \backslash B, A \cap B, B \backslash A$ are disjoint and their union is $A \cup B$

> [!solution]
>We have $$(A \backslash B) \cap (A \cap B) = \set{x \mid x \in A \land x \notin B \land x \in B} = \emptyset$$ and $$(B \backslash A) \cap (A \cap B) = \set{x \mid x \in B \land x \notin A \land x \in A} = \emptyset$$ and $$(A \backslash B) \cap (B \backslash A) = \set{x \mid x \in A \land x \in B \land x \notin A \land x \notin B} = \emptyset$$ 
> 
> For the union, we note that $$(A \backslash B) \cup (A \cap B) = \set{x \mid x \in A \lor (x \in B \lor x \notin B)} = \set{x \mid x \in A} = A$$ and therefore $$\begin{matrix}(A \backslash B) \cup (A \cap B) \cup (B \backslash A) \\= A \cup B \backslash A = \set{x \mid (x \in A) \lor (x \in B \land x \notin A)} = \set{x \mid x \in A \lor x \in B} = A \cup B\end{matrix}$$

#### Exercise 3.1.11

> [!exercise] Show that the axiom of replacement implies the axiom of specification.

>[!solution]
>See [Axiom schema of replacement - Wikipedia](https://en.wikipedia.org/wiki/Axiom_schema_of_replacement#Separation)
> 
> Let $P$ be the property $P(x)$ that is either true or false for all $x \in A$. If there are no elements $x \in A$ that satisfies $P(x)$, then the set $\set{y \mid P(x, y) \forall x \in A}$ is the empty set, which also satisfies the set required in the Axiom of Separation. ($y \in \emptyset \implies P(y)$, but there are no elements in the empty set, therefore the statement is vacuously true). Otherwise, let $a \in A$ such that $P(a)$ is true and let $$Q(x, y) = (x = y \land P(x)) 
> \lor (y = a \land \neg P(x))$$ which means the statement $Q(x, y)$ is true if and only if $P(x)$ is true and $y = x$, or $P(x)$ is false and $y = a$. Let $f(x)$ be a function that makes $Q(x, f(x))$ true, and due to the above we note that $$f(x) = \begin{cases}x &\text{if $P(x)$ is true} \\ a &\text{otherwise}\end{cases}$$ and therefor $f(x)$ is unique (it is a function). By the implication of the Axiom of Replacement, it is possible to then construct the set $$\set{f(x) \mid x \in A} = \set{a} \cup \set{x \mid x \in A, P(x)}$$ which contains some value of $x$ from the original set $A$, and the value $a$. Then we can remove it by defining the relation $$R(y, z) = P(y) \land z \neq a \land z = y$$ and we note that this relation is true if and only if $z = y \neq a$. We once again apply this relation to the set. Given an element $z$: $$z \in (y : R(y, z)\set{a} \cup \set{x \mid x \in A, P(x)}) \implies z \in \set{x \mid x \in A, P(x)}$$
> and therefore the AoR can be converted to the AoS. Therefore AoR $\implies$ AoS

#### Exercise 3.1.12

> [!exercise] Let $A' \subseteq A$ and $B' \subseteq B$, show that 
> a. $A' \cup B' \subseteq A \cup B$ and $A' \cap B' \subseteq A \cap B$
> b. Give a counterexample to $A' \backslash B' \subseteq A \backslash B$ and change the statement to the $\subseteq$ so that it's true?

> [!solution] a. $A' \cup B' \subseteq A \cup B \land A' \cap B' \land A \cap B$
> We have that $$x \in A' \cup B' \implies x \in A' \lor x \in B' \implies x \in A \lor x \in B \implies x \in A \cup B$$ and $$x \in A' \cap B' \implies x \in A' \land x \in B' \implies x \in A \land x \in B \implies X \in A \cap B$$

> [!solution] b. Give a counterexample to $A'\backslash B' \subseteq A \backslash B$
> Let $A' = A = B = \set{1}$ and $B' = \emptyset$. Then $$A'\backslash B' = \set{1} \not\subseteq A \backslash B = \emptyset$$


## 3.2: Russell's Paradox.

### Axiom of Universal Specification

The axioms in the statements above allows constructions of sets, whose elements have a certain property, for instance $\set{a \mid a \in \mathbb{R}, a < 100}$ . However, the axioms are dangerous. 

> [!warning] Danger: Axiom of universal specification
> Let $P(x)$ be a property that is either true or false for all mathematical objects $x$. Then there exists a set $\set{x \mid P(x)}$ such that: $$y \in \set{x \mid P(x)} \iff P(y)$$

> [!commentary] About this "axiom"
> This axiom could be seen as an extension of the *axiom of specification*, if we apply the property $P(x)$ in a *universal set* that contains all mathematical objects $\mathbb{U}$: $$\forall x: x \in \mathbb{U}$$. But this set is problematic, as we will see.

The above "axiom" means that every property $P(x)$ can be associated with a set. The set of things are beautiful, the set of things are blue, etc.

This give rise to a paradox discovered by Bertrand Russell: 

### Russell's Paradox

> [!definition] Russell's Paradox
> Let $P(x)$ be the statement: $$P(x): \text{$x$ is a set  $\land \ x \notin x$}$$. Let $\mathbb{S}$ be the set of all sets, that is: $$\mathbb{S} = \set{x \mid \text{$x$ is a set}}$$ Use the universal specification axiom above to create the following set: $$\Omega = \set{x \mid \text{x is a set $\land x \notin x$}}$$ Does $\Omega$ contain itself?

If $\Omega$ contains itself, then $P(\Omega)$ is false and $\Omega$ contains itself. Otherwise, if it doesn't, then $P(\Omega)$ is true and $\Omega$ contains itself. In either case, this is a paradoxical as it led to contradicting outcomes.

The problem with axioms like this is that it creates sets too "large" (i.e. we also talk about the set of all objects). Since sets are objects and allowed to contain objects, which means they are allowed to contain themselves. To prevent this, we invent a hierarchy system, where the lowest are non-set objects, then sets made up of these objects (primitive sets), then sets made of primitive objects and primtive sets, and so forth. At every hierarchy, a set is only allowed to contain items that have lower hierarchy, thus we don't construct a set that contained itself. We simply define this with an axiom.

> [!definition] Axiom of Regularity
> If $A$ is a non-empty set, then there is at least one element $x$ in $A$ such that $x$ is not a set or is disjoint from $A$: 
> $$\forall A: \exists x \in A, \text{$x$ is not a set} \lor \ x \cap A = \emptyset$$

and therefore a particular result is that sets aren't allowed to contain themselves.

### Exercises

#### Exercise 3.2.1

> [!exercise] Show that the Axiom of Universal Specification indicates the existence of the empty set, the singleton and pair sets, the pairwise union, as well as implying the axiom of replacement and axiom of specification, if it is assumed to be true.

> [!solution]
> We note that AoUS, we can "translate" the condition $P(x)$ into a set $\set{x \mid P(x)}$ or back. Thus it suffices to define the singleton set $\set{a}$ as the set based on the condition $P(x): x = a$. Then we can define: 
> - The pairwise union: Based on the condition $P(x): x \in A \lor x \in B$ as per definition
> - The pair set: by the condition $P(x): x = a \lor x = b$
> - The empty set: by the condition $P(x): x = a \land x \neq a$
> - The Axiom of Replacement: $P(y): x \in A \land Q(x, y)$ where $Q(x, y)$ is the condition satisfying at most one value $y$ exists so that $Q(x, y)$ is true
> - The Axiom of Specification: $P(x): x \in A \land Q(x)$ 

However, this axiom would led to flawed assumptions.

#### Exercise 3.2.2

> [!exercise] Use the Axiom of Regularity to show that if $A$ is a set, then $A \notin A$. Furthermore, if $A, B$ are two sets, show that either $A \notin B$ or $B \notin A$ or both.
> 

> [!proof] If $A$ is a set, then $A \notin A$
> Consider the set $\set{A}$. We note that there exist at most one element in the set would be disjoint to the set itself. Since the only element is $A$, it follows that $A \cap \set{A} = \emptyset$ And therefore $A \notin A$

> [!proof] If $A$ and $B$ are two sets, show that $A \notin B$ or $B \notin A$ or both.
> We prove by contradiction. If $A \in B \land B \in A \implies A \in A$, which is invalid as proven above.

> [!commentary] 
> Thus, for all sets $A$, there always exists a mathematical object that is not in $A$, i.e. $A$ itself. Thus we can always add more element to a set $A$ via the union $A \cup \set{A}$

#### Exercise 3.2.3

> [!exercise] Show that the axiom of universal specification is equivalent to an axiom postulating the existence of a "universal set" $\mathbb{U}$ that contains all mathematical objects and conversely, if such an universal set exists, then the axiom is true.
> Let $P(x)$ be true for all $x$, then therefore the set $\set{x \mid P(x)}$ contains all objects and therefore act as the existence of such an "universal set".
> 
> On the other hand, if such a set exists, we note that we can use the Axiom of Specification on the set: $$\set{x \mid P(x)} = \set{x \mid x \in \mathbb{U}, P(x)}$$ and be able to construct the set based on the condition $P(x)$ as proven. 


## 3.3 Functions

### Definition

We need the notion of a function between sets. A function $f: X \to Y$ can be defined as the operation that takes a value in $X$ and returns a value in $Y$. Formally, we define it as such:

> [!definition] Functions
> Let $X, Y$ be sets, and $P(x, y)$ be a property pertaining to objects $x \in X, y \in Y$ such that $\forall x \in X: \exists! y \in Y, P(x, y)$. Then we define the *function* $f: X \to Y$ defined by $P$ on the *domain* $X$ and *codomain* $Y$ to be the object that if given input $x \in X$, then return the unique object $y = f(x) \in Y$ for which $P(x, f(x))$ is true. Thus we obtain for $P(x, y)$: $$\forall x \in X: P(x, y) \implies \exists f: X \to Y, P(x, y) \iff y = f(x)$$

Example: Let $X = Y = \mathbb{N}$ and the property $P(x, y): y = S(x)$. Thus for each $x$, there is only one $y$ so that the property is true. 

A way to *explicitly* define a function is to state its domain, codomain (if applicable) and how to generate the output $f(x)$ from a given $x$ in the domain. For instance, $f(x) = S(x)$ in the example above. In other cases, we only define $f(x)$ via the relation on how $f(x)$ links to the input  $x$ , and note that the definition is invalid if we know that for every input there is exactly only one output that satisfies the problem. 

Note that the relation can be used to the create the same output from multiple inputs. Consider the relation $P(x, y): y = 1$, which satisfies the requirement that the output is unique for each input, and therefore generates the same output $1$ for all inputs.

Somewhat informally, to compute $f(S)$, we take every element of $S$ and apply it to the function $f$ to create a set.

> [!commentary] The parathenses
> Now parantheses means various different things, depending on the context. e.g. $(a + c) \times b$ means the parentheses is used to imply order of operations, while $f(a)$ implies a function.

> [!commentary] Functions aren't exactly sets
> We do not require functions to be sets, nor sets to be functions.

### Equality of Functions

> [!definition] Equality of functions
> Two functions $f: A \to B$ and $g: C \to D$ are equal if their domains and codomains are equal ($A = C \land B = D$) and for all values in their range, the values of the functions are equal. ($\forall x \in A: f(x) = g(x)$, further more $x \in C$ since $A = C$). Therefore: 
> $$f: A \to B = g: C \to D \implies A = C \land B = D \land \forall x \in A: f(x) = g(x)$$

> [!commentary] Equality of functions on different domains
> If two functions have different domains or different codomains, they are by definition, different. However, if functions agree on their values on a common domain or different codomain if their values agree. For example $f(x) = x$ and $g(x) = x^2$ has: $$f(x) = g(x) \forall x \in \set{0, 1}$$

> [!commentary] The function from the empty set
> There is only one function from the empty set $\emptyset$ to any set $X$. This is because if there are two functions $f: \emptyset \to X$ and $g: \emptyset \to X$, then their domains and codomains are the same and:
> $$\forall x \in \emptyset: f(x) = g(x)$$ which is vacuously true.

> [!commentary] Equality of functions and the Axioms of Equality
> It isn't obvious that equality would be compatible with the axioms of equality, although we have proof. There are at least three ways to address this issue. One, is we define the equality of functions to be an axiom rather than a definition. Another is to provide a more explicit function of a function such that it becomes a theorem rather than a definition: e.g. one define a function $f: X \to Y$ as an ordered triple $(X, Y, G)$ consisting of a domain set $X$, a codomain set $Y$ and a *graph* $G = \set{(x, f(x)) \mid x \in X}$ that satisfies the vertical line test (that is $\nexists x: \exists y \neq z: (x, y) \in G \land (x, z) \in G$) 

### Composition of functions

> [!definition] Let $f: X \to Y$ and $g: Y \to Z$ be functions such that the codomain of $f$ is the same as the domain of $g$. Then we define the composition $g \circ f$ of the two functions to be: $$\forall x \in X: (g \circ f)(x) = g(f(x))$$ 
> If the codomain of $f$ is different than the domain of $g$, the composition $g \circ f$ is undefined.
> It is easy to see that this obeys the axiom of substitution.

We also note that composition is not commutative. E.g. if $f(n) = 2n + 3$ and $g(n) = n^2$, then $f \circ g = 2n^2 + 3 \neq g \circ f = (2n + 3)^2$ . However, it is associative.

> [!proof] Composition is associative.
> Let $X, Y, Z, W$ be sets and there exists the functions $f: Z \to W, g: Y \to Z, h: X \to Y$. Then we have $(f \circ g) \circ h = f \circ (g \circ h)$. First we note that they share the same domain and codomain ($X$ and $W$ respectively). Then we note that: $$\forall x \in X: f \circ (g \circ h)(x) = f(g(h(x))) = (f \circ g)(h(x)) = (f \circ g) \circ h(x)$$ and therefore they are equal.

We now describe some special types of functions.

### One-to-one, onto, and invertible (injective, surjective, and bijective) functions

> [!definition] One-to-one/injective functions
> A function is *one-to-one* (or *injective*) if distinct values of $x$ map to different values of $y$. $$f: X \to Y \text{ is one-to-one } \iff \forall a, b \in X: a \neq b \implies f(a) \neq f(b)$$ or equivalently $$f: X \to Y \text{ is one-to-one } \iff \forall a, b \in X: f(a) = f(b) \implies a = b$$

e.g. The function $f(x): x \to S(x), x \in \mathbb{N}$ is one-to-one.

If a function is not one-to-one, which means there exists inputs $x \neq y$ such that $f(x) = f(y)$. In this case, we say the function is not one-to-one.

> [!definition] Onto/Surjective functions
> A function $f: X \to Y$ is *onto* (or *surjective*) if for every output $y \in Y$, we have that $y = f(x)$ for some $x \in X$. $$f: X \to Y \text{ is surjective } \iff \forall y \in Y: \exists x \in X, y = f(x)$$
> 

For example, the function $f: \mathbb{Z} \to \mathbb{Z}, f(x) = x^2$ is not surjective since the negative numbers aren't squares of any number. However, we can define an equivalent of function $f: \mathbb{Z} \to A, f(x) = x^2$ where $A = \set{n^2 \mid n \in \mathbb{Z}}$ is surjective, since there are corresponding values of $x$ so that $f(x) = y$ for all $y \in A$ .

> [!definition] Bijective functions
> A function is bijective if it is injective and surjective

For example, the function $f(n) = S(n)$ in the set $\mathbb{N}^*$ is bijective (where $\mathbb{N}^* = \mathbb{N} \backslash \set{0}$)

> [!definition] Inverse of a function
For a bijective function $f: X \to Y$, since for every $y \in Y$ there is only one value $x \in X$ such that $f(x) = y$, there exists an inverse function $f^{-1}$ such that $$f(x) = y \iff f^{-1}(y) = x$$

> [!commentary] One-to-one definition of bijective functions:
> We also note that any function $f: X \to Y$ with the following property $$\forall y \in Y: \exists! x \in X, f(x) = y$$ is bijective. We note that it is surjective (any $y$ has a corresponding value $x$), and injective (uniqueness of existence. This ensures that distinct outputs map to distinct inputs)


### Exercises

#### Exercise 3.3.1

> [!exercise] Show that the definition of equality is reflexive, symmetric and transitive. As well as verifying the axioms of equality to elements of the domain and codomain of the following functions (of course these statements are immediate by the Axioms of Equality, so we cba doing this)

#### Exercise 3.3.2

> [!exercise] Let $f: X \to Y$ and $g: Y \to Z$ be functions. Show that if $f$ and $g$ are both injective, then $g \circ f$ is injective, and show that if $f$ and $g$ is surjective, then $g \circ f$ is surjective.

>[!solution] 
>We note that if $f$ and $g$ is injective then: $$\forall x, y \in X: x \neq y \implies f(x) \neq f(y) \implies g(f(x)) \neq g(f(y)) \implies (g \circ f)(x) \neq (g \circ f)(y)$$ and therefore the function $g \circ f$ is injective.
> 
> Similarly, we have that if $f$ and $g$ is surjective, then: $\forall z \in Z: \exists y \in Y, g(y) = z$ and $\forall y \in Y: \exists x \in X, f(x) = y$. Since we have $g(y) = z \land f(x) = y \implies z = g(f(x)) = (g \circ f)(x)$. Therefore. $\forall z \in Z: \exists x \in X, (g \circ f)(x) = z$ and therefore $(g \circ f)$ is also surjective

#### Exercise 3.3.3

> [!exercise] When is the empty function into a set $X$ injective? surjective? bijective?

>[!solution]
>A function is injective if in its domain set, two distinct values map to two different values in the codomain set. Since the empty set has no elements, therefore all functions from the empty set to any set is vacuously injective. 
> 
> A function is surjective if every value in the codomain is the result of applying the function to a value in the domain. Since the empty set has no values, nothing can ever come from applying any element-wise function to it, thus in order for the function to be surjective, the range set should also be empty. Otherwise, if the codomain set isn't empty, then there exists an element $x$ that isn't the result of directly applying the function, and therefore not surjective.
> 
> A function is bijective if it is injective and surjective. Therefore it is only bijective if the range set is empty.

#### Exercise 3.3.4

> [!exercise] Let $f: X \to Y$, $\widetilde{f}: X \to Y$, and $g: Y \to Z$, $\widetilde{g}: Y \to Z$  be functions. Show that if $g \circ f = g \circ \widetilde{f}$ and $g$ is injective, then $f = \widetilde{f}$? Is the statement true if $g$ is not injective? 

> [!solution] 
> Similarly, show that if $g \circ f = \widetilde{g} \circ f$ and $f$ is surjective, then $g = \widetilde{g}$. Is it true if $f$ is not surjective?
> For the first statement, we note that if $g$ is injective, that means $g(x) = g(y) \implies x = y$ and therefore: $$g \circ f = g \circ \widetilde{f} \implies \forall x \in X: g(f(x)) = g(\widetilde{f}(x)) \implies \forall x \in X: f(x) = \widetilde{f}(x) \implies f = \widetilde{f}$$
> 
> We note that if $g$ is not injective, then we can still have the function $g \circ f = g \circ \widetilde{f} \land f \neq \widetilde{f}$. Consider $a, b$ such that $f(1) = a, \widetilde{f}(1) = b, g(a) = g(b) = 0$. Then the statement fails if $g$ is not injective.
> 
> For the second statement, we have that $f$ is surjective, then $\forall y \in Y, \exists x \in X: f(x) = y$ and therefore $f(y)$. Then $$g \circ f = \widetilde{g} \circ f \implies \forall y \in Y: \exists x; y = f(x) \land g(f(x)) = \widetilde{g}(f(x)) \implies \forall y \in Y: g(y) = \widetilde{g}(y)$$
> 
> If $f$ is not surjective, we can still have $g \circ f = \widetilde{g} \circ f$. Let $a, b$ such that $f(1) = a, g(a) = g(b) = \widetilde{g}(a) = 0, \widetilde{g}(b) = 1$. Then $g \circ f = \widetilde{g} \circ f$ even though $g \neq \widetilde{g}$. Therefore the statement is untrue if $f$ is not surjective


#### Exercise 3.3.5

> [!exercise] Le $f: X \to Y$ and $g: Y \to Z$ be a functions. Show that if $g \circ f$ is injective, then $f$ is injective. Is it true that $g$ must also be injective? Show that if $g \circ f$ is surjective, then $g$ must be surjective. Is it true that $f$ must also be surjective?

>[!solution]
>Let $(g \circ f)(x)$ be  injective. If $f(x)$ is not injective, then there exists two values $a, b \in X$ such that $f(a) = f(b)$. Then $$f(a) = f(b) \implies (g \circ f)(a) = (g \circ f)(b)$$ and therefore $g \circ f$ is not injective. 
> 
> For the other statement, let $f(1) = a, f(2) = b$ and $g$ be defined as $g(a) = 0, g(b) = 1, g(c) = 0$. Then $(g \circ f)$ is injective over $\set{1, 2}$ without $g$ being injective itself. (and in essence, $g$ doesn't have to be injective, as long as the part relating to the image of $f$ is injective)
> 
> For the second question, if $g \circ f$ is surjective, if $g$ is NOT surjective, then there exists a value $z \in Z$ such that there are no values $y \in Y, g(y) = z$. Then the function $g \circ f$ is also non-surjective, since $$\nexists y \in Y, g(y) = z \implies \nexists x \in X: (g \circ f)(x) = z$$ and therefore it wouldn't be surjective.
> 
> Also, $f$ may not be surjective itself. For example, let $a, b$ and $f(1) = a, g(a) = g(b) = 0$. Then $f$ is not surjective, but $g \circ f$ is 

#### Exercise 3.3.6

> [!exercise] Let $f: X \to Y$ be a bijective function with inverse $f^{-1}: Y \to X$. Verify that $f^{-1}(f(x)) = x$ and $f(f^{-1}(y) = y$, and conclude that $f^{-1}$ is also invertible and its inverse is $f$. 
 
>[!solution]
>Let $x \in X, y = f(x) \implies f^{-1}(y) = x$. Then $$f^{-1}(f(x)) = f^{-1}(y) = x$$ and $$f(f^{-1}(y)) = f(x) = y$$
> and therefore $f$ is the inverse of $f^{-1}$

#### Exercise 3.3.7

> [!exercise] Let $f: X \to Y$ and $g: Y \to Z$ be functions. Show that if $f, g$ is bijective, then $g \circ f$ is bijective and $$(g \circ f)^{-1} = f^{-1} \circ g^{-1}$$

> [!solution]
> If $f$ and $g$ are bijective, then: $$(\forall z \in Z: \exists! y, g(y) = z) \land (\forall y \in Y: \exists! x, f(x) = y) \implies \forall z \in Z: \exists! x, g(f(x)) = (g \circ f)(x)$$ where the existence of $x$ and $y$ are due to the functions being surjective, and their uniqueness implied by the functions being injective. Therefore $g \circ f$ is bijective. 
> 
> Since $g \circ f$ is bijective, it has an inverse $(g \circ f)^-1$. Let $x \in X, (g \circ f)(x) = z \implies \exists! y: f(x) = y \land g(y) = z$. Then $(g \circ f)^{-1}(z) = x$ and $$(f^{-1} \circ g^{-1})(z) = f^{-1}(y) = x$$ and therefore $(g \circ f)^{-1} = f^{-1} \circ g^{-1}$


#### Exercise 3.3.8

> [!exercise] If $X \subseteq Y$, let $\iota_{x \to Y}: X \to Y$ be the *inclusion map from $X$ to $Y$*, defined by mapping $\forall x \in X, x \to x$. The map $x \to x$ is called the *identity map*

> [!solution] a. If $X \subseteq Y \subseteq Z$ then $\iota_{Y \to Z} \circ \iota_{X \to Y} = \iota_{X \to Z}$
> We note that the map applies to $x \in X$. We have $X \subseteq Y \subseteq Z \implies (x \in Y) \land (x \in Z)$. Then: $$\forall x \in X: (\iota_{Y \to Z} \circ \iota_{X \to Y})(x) = \iota_{Y \to Z}(x) = x = \iota_{X \to Z}$$ and therefore $\iota_{Y \to Z} \circ \iota_{X \to Y} = \iota_{X \to Z}$

> [!solution] b. Show that for any function $f: A \to B$, we have $$f \circ \iota_{A \to A} = \iota_{B \to B} \circ f$$
> > [!commentary] The $\iota$ from a set to itself
> > We note that for a set $A$: $\iota_{A \to A}$ is equivalent to the identity map $x \mapsto x$ of every element $x \in A$
> 
> Let $x \in A$. Consider $$(f \circ \iota_{A \to A})(x) = f(x) = (\iota_{B \to B} \circ f)(x)$$ and therefore $f \circ \iota_{A \to A} = \iota_{B \to B} \circ f$

> [!solution] c. Show that if $f: A \to B$ is a bijective function, then $f \circ f^{-1} = \iota_{B \to B}$ and $f^{-1} \circ f = \iota_{A \to A}$
> 
> Since $f$ is bijective, for every $a \in A$ there is a $b \in B$ such that $f(a) = b \land f^{-1}(b) = a$. Therefore: $$(f \circ f^{-1})(b) = f(a) = b = \iota_{B \to B}(b)$$ and $$(f^{-1} \circ f)(a) = f^{-1}(b) = a = \iota_{A \to A}(a)$$

> [!solution] d. Show that if $X, Y$ are disjoint sets, and given functions $f: X \to Z$ and $g: Y \to Z$, then there exists an unique function $h$ such that $h \circ \iota_{X \to X \cup Y} = f$ and $h \circ \iota_{Y \to X \cup Y} = g$  
> We have: $$\forall x \in X: (h \circ \iota_{X \to X \cup Y})(x) = h(\iota_{X \to X \cup Y}(x)) = h(x) = f(x)$$ and $$\forall y \in Y: (h \circ \iota_{Y \to X \cup Y})(y) = h(\iota_{Y \to X \cup Y}(y)) = h(y) = g(y)$$ 
> Thus we defined a function: 
> $$h(x) = \begin{cases}f(x) &\text{ if } x \in X \\ g(y) &\text{ if } y \in Y\end{cases}$$
> Since this definition is unique, the function is unique.

>[!solution] e. Show that the hypothesis that $X$ and $Y$ are disjoint can be dropped in (d) if one adds the additional hypothesis that $f(x) = g(x) \forall x \in X \cap Y$.
>If $f(x) = g(x) \forall x \in X \cap Y$, then we can define the disjoint sets $X$ and $Y \backslash X$ whose respective functions are $x \to f(x) \forall x \in X$ and $y \to g(y) \forall y \in Y$. This is then reduced to a statement the same as (d).

## 3.4: Image and Inverse Images.

### Definition

>[!definition]
>If $f: X \to Y$ is a function over a set $X$, we define an *image* of a subset $S \subseteq X$ as the set: $$f(S) = \set{f(x) \mid x \in S}$$

>[!commentary]
>If $S \subseteq X$, then $f(S) \subseteq f(X)$, since all elements in $f(S)$ are in $f(X)$.

> [!commentary] Bijective functions
> A function $f: X \mapsto Y$ is bijective if and only if $f(X) = Y$

> [!commentary]
> Note that the image of a set under a map can have smaller size than the original set if the function is not one-to-one over the set. 
> E.g: For the set $S = \set{-2, -1, 0, 1, 2}$ and the function $f(x) = x^2$, we have $f(S) = \set{0, 1, 4}$ which has smaller cardinality

We also define the *inverse image* of $f$ over a set $S$. 

>[!definition] Inverse image
>Given sets $X, Y$, a function $f: X \to Y$ and a subset $S \subseteq Y$, the *inverse image* of $S$ , notated as the set $f^{-1}(S)$, is the set that satisfies: $$f^{-1}(S) = \set{x \in X \mid f(x) \in S}$$
> >[!commentary] Property of the inverse image
> >If $f(x) \in S$ for some function $f$, some set $S$ and a value $x$, then $x \in f^{-1}(S)$ and vice versa. 
> >$$\forall x: f(x) \in S \iff x \in f^{-1}(S)$$

We prove the following relation:

>[!proof] Subset and images
>Let $f: X \to Y$ be a function and $f^{-1}$ be its inverse. Let $S, T \subseteq X$ and $U, V \subseteq Y$. We prove that $S \subseteq T \implies f(S) \subseteq f(T)$ and $U \subseteq V \implies f^{-1}(U) \subseteq f^{-1} f(V)$.
>
>For the first, we note that $f(S) = \set{f(x) \mid x \in S}$. Since $x \in S \implies x \in T$, we have $f(S) = \set{f(x) \mid x \in S} \subseteq \set{f(x) \mid x \in T} = f(T)$.
>
>For the second, we note that $f^{-1}(U) = \set{x \mid f(x) \in U}$. Since  

We also note the following:

> [!commentary] Inverse image of one element.
> Let $f: X \to Y$ be a function, and let $y \in Y$. We note that the singleton set $\set{y}$ would have the inverse image $$f^{-1}(\set{y}) = \set{x \mid f(x) \in \set{y}}$$
> But $f(x) \in \set{y} \implies f(x) = y$, and therefore $$f^{-1}(\set{y}) = \set{x \mid f(x) = y}$$

For example: let $f(x) = 2x$, then the forward image $f(\set{1, 2, 3}) = \set{2, 4, 6}$, but the inverse image $f^{-1}(\set{1, 2, 3}) = \set{1}$. Therefore, $f(f^{-1}(\set{1, 2, 3})) \neq \set{1, 2, 3}$ 

Consider sets $X, Y$. Since we consider functions are objects, we can consider sets of functions. In particular, we define a *set of all functions from $X$ to $Y$, or in particular*:

>[!definition] Axiom of power set
>Let $X, Y$ be two sets. Then there is a set $Y^X$ that contains all functions from $X$ to $Y$: $$\forall X, Y, \exists Y^X: Y^X = \set{f \mid f: X \to Y}$$

A consequence can be used to show that: 

>[!definition] The power set
>Given any set $X$, there exists a set $Z$ such that it contains all subsets of $X$. $$\forall X, \exists Z: Y \subseteq X \iff Y \in Z$$
>

>[!commentary]
>We can show that such a set $Z$ is unique for all sets $X$. Therefore, it is a *function* of a set $X$, and is written as $\mathcal{P}(X)$. See [[#Exercise 3.4.6]]

### Union and Intersection of multiple sets

>[!definition] The Union
>Let $A$ be a set whose elements are all sets. There exists a set $\bigcup A$ whose elements are elements contained in at least one element-set of $A$. $$\forall A: (\forall x: x \in A \implies \text{IS}(x)) \implies (\exists \bigcup A: x \in \bigcup A \iff \exists S \in A, x \in S)$$ where $\text{IS}(x)$ is the "$x$ is a set" statement

>[!commentary] Axiom of pairwise union
>The axiom of union and the axiom of pair set implies the axiom of pairwise union. See [[#Exercise 3.4.8]] for proof  

Another important consequence is that for a set $I$, and for all elements $x \in I$ we have a set $A_x$, then we can create the union set of the family $A_x$:

$$
\bigcup_{x \in I} A_x = \bigcup \set{A_x \mid x \in I}
$$

>[!commentary] Union of set families
>We note that for every element $x \in I$, the set $A_x$ is unique, then we can write it as a function $A(x) \forall x \in I$. In that case, we note that the set $\set{A(x) \mid x \in I}$ is the image of the function $A$ over $I$, so we have: $$\bigcup_{x \in I} A(x) = \bigcup \set{A(x) \mid x \in I} = \bigcup A(I)$$ The set $I$ is called the *index set* and $x$ are *labels*

>[!commentary]
>We note that we can use the same notion $A_x$ to define the same set as $A(x)$.

>[!commentary]
>In fact, this would allow us to define *sequences* of sets, simply take the index set as $\mathbb{N}$ and therefore the labels are $0, 1, 2, 3, \dots$. 

Likewise, we define the intersections of families of sets, as long as the index set is nonempty. 

>[!definition] Intersection of families of sets.
>Consider the index set $I$, with elements $\alpha$, and the set $A_\alpha \forall \alpha \in I$. We can define the intersection $\bigcap_{\alpha \in I} A_\alpha$ by first choosing some set $\beta \in I$ and set: 
>$$\bigcap_{\alpha \in I} A_\alpha = \set{x \in A_\beta \mid \forall \alpha \in I: x \in A_\alpha}$$

We note that the definition doesn't depend on the choice of $\beta$. (See [[#Exercise 3.4.9]])

>[!commentary] Intersection of a family of sets
>We note that due to the definition above, we have that $$y \in \bigcap_{\alpha \in I} A_\alpha \implies \forall \alpha \in I: y \in A_\alpha$$

We also note the following:

> [!commentary] Natural-number indexed union and intersection families. 
> Consider the family of sets $A_i$ with indexes $i \in \mathbb{N}$ ($i = 0, 1, 2, 3, \dots \implies A_i = A_1, A_2, A_3, \dots$). We can define the set $\set{1, 2, \dots n}$ for a natural number $n$, and define the following notations:
> $$\bigcup_{i=1}^n A_i = \bigcup_{i\in \set{1, 2, \dots n}} A_i$$
> $$\bigcap_{i=1}^n A_i = \bigcap_{i\in \set{1, 2, \dots n}} A_i$$

>[!proof] A set as an union.
>Given a set $S$, there exists an unique set whose elements are singleton sets of elements of $S$:
>$$\forall S: \exists! \set{\set{x} \mid x \in S}$$ Note that if there are two such sets, than they are equal. 
>
>Since such a construction is unique for every set $S$, we can define a function $C(S)$ for one such construction. One obtain: $$S = \bigcup_{X \in C(S)} X$$ This is because every element in $S$ exists in one of the $X$ 


### Exercises

#### Exercise 3.4.1

>[!exercise] Let $f: X \to Y$ be a bijective function and $f^{-1}: Y \to X$ be its inverse. Let $V$ be any subset of $Y$, prove that the forward image of $V$ under $f^{-1}$ is the same inverse image of $V$ under $f$, thus the fact that both sets are denoted by $f^{-1}(V)$ will not lead to any consistency

> [!solution] 
> The forward image of $V$ under $f^{-1}$ is: $$f^{-1}(V) = \set{f^{-1}(y) \mid y \in V}$$
> Since $f$ is bijective, for all $y \in V \subseteq Y$, there is a value $x \in X$ such that $f(x) = y \implies x = f^{-1}(y)$. Therefore, we have: $$f^{-1}(V) = \set{f^{-1}(y) \mid y \in V} = \set{x \mid x \in X, f(x) \in V}$$ which the inverse image of $f$ over $V$. Therefore the set $f^{-1}(V)$ can be defined with no inconsistencies.


#### Exercise 3.4.2

>[!exercise]
>Let $f: X \to Y$ be a function from a set $X$ to another set $Y$, let $S \subseteq X$ and $U \subseteq Y$. 
>a. What can be said about $f^{-1}(f(S))$ and $S$?
>b. What about $f(f^{-1}(U))$ and $U$?
>c. What about $f^{-1}(f(f^{-1}(U)))$ and $f^{-1}(U)$


>[!solution] a. What can be said about $f^{-1}(f(S))$ and $S$? 
>Let $x \in S \implies f(x) \in f(S)$. We have that: $$S = \set{x \mid x \in S, f(x) \in f(S)} \subseteq \set{x \mid f(x) \in f(S)} = f^{-1}(f(S))$$ with equality only if $f$ is injective

>[!solution] b. What about $f(f^{-1}(U))$ and $U$?
>Let $x \in f^{-1}(U) \implies f(x) \in U$. We have $$\forall x \in f^{-1}(U): f(x) \in U \implies \forall y \in f(f^{-1}(U)): y \in U \implies f(f^{-1}(U)) \subseteq U$$ with equality also only if $f$ is surjective over $U$ (every element in $U$ has at least one inverse).

Before we proceed to question (c), we can prove an interesting lemma. 

>[!proof] Lemma of the Right Inverse
>For a function $f: X \to Y$ and a subset $U \subseteq Y$, define the *right invertible subset* of $U$ as $$I(U) = \set{y \mid y \in U, f^{-1}(\set{y}) \neq \emptyset}$$ 
>We can proof that $I(U) = f(f^{-1}(U))$. We note that for $y \in U$, if $y$ has no inverse, then $\nexists f^{-1}(y) \implies \nexists f(f^{-1}(y))$. Otherwise, if $y$ has inverses, then for all those inverses $x \in f^{-1}(\set{y})$, their image is $y \in I(U)$ (by definition of $I(U)$)


>[!solution] c. What about $f^{-1}(f(f^{-1}(U)))$ and $f^{-1}(U)$?
>We have $f^{-1}(f(f^{-1}(U))) = f^{-1}(I(U))$ with $I(U)$ being the subset of invertible elements of $U$ as above. Since $f^{-1}(U)$ and $f^{-1}(I(U))$ both only contain values in $U$ that are invertible, therefore the two sets are equal.
>

#### Exercise 3.4.3

>[!exercise] Let $A, B$ be subsets of a set $X$, and let $f: X \to Y$ be a function. Show that $f(A \cap B) \subseteq f(A) \cap f(B), f(A) \backslash f(B) \subseteq f(A \backslash B), f(A \cup B) = f(A) \cup f(B)$. Can the first two statements be improved to the equality?
>

>[!solution] $f(A \cap B) \subseteq f(A) \cap f(B)$
>We have: 
>$$f(A \cap B) = \set{f(x) \mid x \in A \cap B}$$
>$$f(A) \cap f(B) = \set{f(x) \mid x \in A} \cap \set{f(x) \mid x \in B}$$
>Let $x \in A \cap B$. Since $x \in A \implies f(x) \in f(A)$ and $x \in B \implies f(x) \in f(B)$, we have $f(x) \in f(A) \cap f(B)$. Since all elements of $f(A \cap B)$ is in $f(A) \cap f(B)$, we have $f(A \cap B) \subseteq f(A) \cap f(B)$

>[!solution] $f(A) \backslash f(B) \subseteq f(A \backslash B)$
>Let $y \in f(A) \backslash f(B)$. Since $y \in f(A)$ and $y \notin f(B)$, there exists some $x \in A$ such that $y = f(x)$ (because $y \in f(A)$), and $x \notin B$ (since otherwise we would have $y = f(x) \in f(B))$. Thus $$\forall y \in f(A) \backslash f(B) : y \in f(A \backslash B) \implies f(A) \backslash f(B) \subseteq f(A \backslash B)$$

>[!solution] $f(A \cup B) = f(A) \cup f(B)$
>Let $$\begin{aligned}x \in A \cup B \implies f(x) \in f(A) \lor f(x) \in f(B) \\ \implies f(x) \in f(A) \cup f(B) \implies f(A \cup B) \subseteq f(A) \cup f(B)\end{aligned}$$. On the other hand, let $x \in X$ such that $f(x) \in f(A) \cup f(B)$, then either $f(x) \in f(A)$ or $f(x) \in f(B)$. WLOG assume $f(x) \in f(A) \implies x \in A \implies x \in A \cup B \implies f(x) \in f(A \cup B)$. Similarly $f(x) \in f(B) \implies f(x) \in f(A \cup B)$. Since $f(A \cup B)$ and $f(A) \cup f(B)$ are subsets of each other (every element of one set is proven to be in the other set), they are equal.

>[!solution] Can the first relation be upgraded to the equal relation?
>We note that in the first relation, $y \in f(A) \cap f(B) \implies y \in f(A) \land y \in f(B)$. Since $y = f(x)$ for some $x \in X$, we have $x \in A \land x \in B$ 
>

#### Exercise 3.4.4

>[!exericse] Let $f: X \to Y$ be a function from one set $X$ to another set $Y$, and let $U, V$ be subsets of $Y$. Show that $f^{-1}(U \cup V) = f^{-1}(U) \cup f^{-1}(V)$, $f^{-1}(U \cap V) = f^{-1}(U) \cap f^{-1}(V)$, $f^{-1}(U \backslash V) = f^{-1}(U) \backslash f^{-1}(V)$

>[!solution] $f^{-1}(U \cap V) = f^{-1}(U) \cap f^{-1}(V)$
>Let $y \in U \cap V \implies y \in U \land y \in V$. Since $y \in U \implies f^{-1}(\set{y}) \subseteq f^{-1}(U) \land f^{-1}(\set{y}) \subseteq f^{-1}(V) \implies f^{-1}(y) \subseteq f^{-1}(U) \cap f^{-1}(V)$

#### Exercise 3.4.6

##### (i)

>[!exercise]
>Prove that for all sets $X$, there exists a set $Z$ such that if $Y$ is a subset of $X$, then $Y \in Z$. $$\forall X, \exists Z: Y \subseteq X \iff Y \in Z$$

> [!solution]
> Consider the set $X^{\set{0, 1}}$. Let $Y$ be a subset of $X$, there exists a function $f: X \to \set{0, 1}$ defined as: $$f(x) = \begin{cases}0 &\text{ if } x \notin Y \\ 1 &\text{ if } x \in Y\end{cases}$$ and furthermore this function will always exist for any subset $Y$.
> 
> For such a function $f$, its inverse image $f^{-1}(\set{1})$ is precisely $Y$, since $$f^{-1}(\set{1}) = \set{x \mid x \in X, f(x) = 1} = \set{x \mid x \in X \land x \in Y} = \set{x \mid x \in Y} = Y$$ where $x \in X \land x \in Y \implies x \in Y$ because $Y \subseteq X$.
> 
> By the Axiom of Replacement, we consider the following set: $$\set{f^{-1}(\set{1}) \mid f \in X^{\set{0, 1}}}$$ By our construction above, each inverse image $f^{-1}(\set{1}) \in X^{\set{0, 1}}$ corresponds to a subset $Y \subseteq X$. Therefore, the set above is equivalent to: $$\set{Y \mid Y \subseteq X}$$ which exists.

> [!commentary] The power set
> We note that for every set $X$, the set $X^{\set{0, 1}}$ is unique, which means the inverse image set $\set{f^{-1}(\set{1}) \mid f \in X^{\set{0, 1}}}$ and the set $\set{Y \mid Y \subseteq X}$ is unique. Therefore, one considers the set of all subsets of a given set $X$ as a *function* of that set, notated as $\mathcal{P}(X)$

##### (ii)

>[!exercise]
>Show that the *axiom of power sets* (for all sets $X, Y$, there exist a set of functions $f: X \to Y$) can be deduced if we accepts the lemma at (i) as an axiom

> [!solution]
> We create the power set $\mathcal{P}(Y)$. For every function $f: X \to Y$, the image of $f$ is always a subset $Z \subseteq Y$ (we note that $f(X) = \set{f(x) \mid x \in X}$, and $\forall x \in X: f(x) \in Y$ , thus $Z \subseteq Y$). Since $Z \in \mathcal{P}(Y)$, we have that the set $\mathcal{P}(Y)$ contains all possible images of $X$ over all possible $f$. 

#### Exercise 3.4.8

>[!exercise] Show that the existence of the pairwise union $A \cup B$ can be deduced from the existence of the pair set $\set{a, b}$ and the Axiom of Union

>[!solution]
>Consider the pair set $\set{A, B}$ and the union $\bigcup \set{A, B}$. If $x \in \bigcup \set{A, B}$, then either $x \in A$ or $x \in B$, and vice versa. Therefore, there exists the pairwise union $A \cup B$ provided by the other axioms.

#### Exercise 3.4.9

>[!exercise]
>Show that if $\beta, \beta' \in I$, and there is a set $A_\alpha, \forall \alpha \in I$, then  $$\set{x \in A_\beta \mid \forall \alpha \in I: x \in A_\alpha} = \set{x \in A_{\beta'} \mid \forall \alpha \in I: x \in A_\alpha}$$ and therefore the definition of the family intersection of sets doesn't depend on choosing $\beta$

> [!solution]
> Let $$\begin{matrix}C = \set{x \in A_\beta \mid \forall \alpha \in I: x \in A_\alpha} \\ D = \set{x \in A_\beta' \mid \forall \alpha \in I: x \in A_\alpha} \\ S = \set{x \mid \forall \alpha \in I: x \in A_\alpha}\end{matrix}$$ We note that every element in $C$ or $D$ must be in $S$ (since $C$ is equivalent to $\set{x \in A_\beta \mid x \in S} \implies C \subseteq S$ and similarly $D \subseteq S$). However, every element in $S$ must also be in $C$ or $D$ (observe that all elements in $S$ are in all sets $A_\beta$, therefore the condition $x \in A_\beta$ is redundant), therefore $S \subseteq C$ and $S \subseteq D$. Since $C \subseteq S, S \subseteq C, D \subseteq S, S \subseteq D$, we have $C = D = S$
> 




