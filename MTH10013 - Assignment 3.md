
# Exercise 1

Since $A$ is a $4 \times 6$ matrix, it appears that $A\mathbf{x} = \mathbf{0}$ if and only if $\mathbf{x}$ is a $6 \times 1$ matrix with six entries $x_1, x_2, \dots, x_6$.

Consider the equation. We have:

$$
A \mathbf{x} = 0 \implies \begin{cases}x_1 -5x_2 + 5x_3 -3x_5 + 9x_6= 0 \\ x_3 - 9x_6 = 0 \\ x_5 + 6x_6 = 0 \end{cases}
$$
We have $x_3 - 9x_6 = 0 \implies x_3 = 9x_6$ and $x_5 + 6x_6 = 0 \implies x_5 = -6x_6$. Apply them to the first equation, we obtain $x_1 - 5x_2 + 5 \times 9x_6 - 3 \times (-6) x_6 + 9x_6 = 0 \implies x_1 - 5x_2 + 72x_6  = 0$  

Therefore, we can write:

$$
\begin{cases}
x_1 = 5x_2 - 72x_6 \\
x_2 = x_2 \\
x_3 = 9x_6 \\
x_4 = x_4 \\
x_5 = -6x_6 \\
x_6 = x_6
\end{cases}
$$

and the solution is: 
$$\mathbf{x} = \begin{bmatrix}x_1 \\ x_2 \\ x_3 \\ x_4 \\ x_5 \\ x_6 \end{bmatrix} = x_2 \begin{bmatrix}5 \\ 1 \\ 0 \\ 0 \\ 0 \\ 0\end{bmatrix} + x_4 \begin{bmatrix}0 \\ 0 \\ 0 \\ 1 \\0 \\ 0\end{bmatrix} + x_6 \begin{bmatrix}-72 \\ 0 \\ 9 \\ 0 \\ -6 \\ 1\end{bmatrix}$$

# Exercise 2

We have: $$-6x_2 + 6x_3 = 0 \implies -6x_2 = -6x_3 \implies x_2 = x_3$$
and $$-9x_1 - 9x_2 - 18x_3 = 0 \implies -9x_1 - 27x_3 = 0 \implies 9x_1 = -27x_3 \implies x_1 = -3x_3$$
Since we have $x_2 = x_3$ and $x_1 = -3x_3$, substitute them on the first equation: 

$$3x_1 + 3x_2 + 6x_3 = 0 \implies -9x_3 + 3x_3 + 6x_3 = 0 \implies 0 = 0$$ which always holds. 

Therefore, we write: $$\begin{cases}x_1 = -3x_3 \\ x_2 = x_3 \\ x_3 = x_3\end{cases}$$ and therefore the solution set is $$\mathbf{x} = x_3 \begin{bmatrix}-3 \\ 1 \\ 1\end{bmatrix}$$
and therefore we take answer C.

# Exercise 3

a. C is true, all others are false.
b. C is true, all others are false.
c.  B is true, all others are false.
d. C is true, all others are false.
e. B is true, all others are false.

# Exercise 4

The answer is A.

# Exercise 5

We have $$u = (-5 - 0, 4 - 2) = (-5, 2) \implies \|u\| = \sqrt{(-5)^2 + 2^2} = \sqrt{29}$$
and $$v = (-2 - 3, 2 - 0) = (-5, 2) \implies \|v\| = \sqrt{(-5)^2 + 2^2} = \sqrt{29}$$
We also have $u = v$ since their coordinates are equal. Therefore, the answer is B.

# Exercise 6

The answer is D.

# Exercise 7

We have $u = (4 - 0, 3 - (-4)) = (4, 7)$ and $v = (7 - 3, -1 - (-8)) = (4, 7)$

a. $\|u\| = \sqrt{4^2 + 7^2} = \sqrt{65}$
b. $\|v\|  = \sqrt{4^2 + 7^2} = \sqrt{65}$
c. Yes.

# Exercise 8.

The correct sketch is A. 

$\|v\| = \sqrt{(-7)^2 + (-6)^2} = \sqrt{49 + 36} = \sqrt{85}$

# Exercise 9.

The unit vector that has the same direction as $v$ is $$\frac{v}{\|v\|} = \frac{5\mathbf{i} - 12\mathbf{j}}{\sqrt{5^2 + (-12)^2}} = \frac{5}{13}\mathbf{i} - \frac{12}{13}\mathbf{j}$$
# Exercise 10

We have:  $$v = \|v\|(\mathbf{i}\cos \theta + \mathbf{j} \sin \theta) = 8(\mathbf{i} \cos 30^\circ + \mathbf{j} \sin 30 ^\circ) = 4\sqrt{3} \mathbf{i} + 4 \mathbf{j}$$
and the answer is B.