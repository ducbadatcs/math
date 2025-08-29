# Appendix A: Basics of Mathematical Logic

## A.1: Mathematical Statements

Any mathematical argument proceeds in a sequence of *statements*. They are precise, concerning various
- objects (numbers, functions, sets, etc) 
- operations (addition, multiplication, etc)
- relations ($>$, $=$, etc)

The objects can be constants or variables, and statements are *either true or false.* e.g. $2 + 2 = 4$ is a true statement, and $2 + 2 = 5$ is false.

Not every combination of math symbols is a statement, for example $$= 2 ++ ==24-$$
is not a statement, we call them *ill-formed* or *ill-defined*. On the other hand, proper statements like $2 + 2 = 4$ are called *well-formed* or *well-defined*. Well-defined statements can be either true or false, ill-formed statements are neither (and are usually not considered statements). In example: $$\frac{0}{0} = 1$$
is not a statement, since division by zero is not defined. A logical argument shouldn't contain ill-formed statements. Writing ill-formed statements can be considered unprofessional.

One of the basic mathematical axioms is that every well-formed statement is either true or false. This is called the *Law of excluded middle*


> [!definition] Law of excluded middle
> Every well-formed statement is either true or false.

Thus, it suffices to show that if a statement is true, then it is not false, and if it is false, then it is not true. This is the principle under the *method of proof of contradiction*. This axiom is viable as long as we work with precise concepts, for which the truth / falsity of the statements can be proven in an objective and consistent manner. It can be mistaken to apply this mathematical logic to non-mathematical solutions. We can still go on, but this isn't math anymore.

A statement being true is far from being useful or efficient. For example:

> From this proposition it will follow, when arithmetical addition has been defined, that $$1 + 1 = 2$$ [...] the above proposition is occasionally useful. 
> - Principia Mathematica.


It may also appear that a statement may be false but useful. But in math, we only care about truth rather than usefulness or efficiency , the reason is that truth is objective, and we can deduce true statements from precise rules. Even if the steps aren't very useful or efficient, it is still possible for the final conclusion to be useful. 

Statements are different from *expressions*. Statements are true or false, expressions are a sequence of mathematical symbols which produces some mathematical object as its value. 

> [!definition] Expressions
> Expressions are a sequence of mathematical symbols, objects, operators, etc, that when evaluated creates another mathematical object.

Example: $1 + 3$, $A^TB$, $\phi(35)$, $\sum_{i=1}^{343} \sin(i)$


As with statements, expressions can also be ill-formed (e.g. $\frac{2}{0}$). One can make statements from expressions by using *properties* (such as the statement "$5$ is prime" where we used the property "is prime" on the mathematical object $5$). Statements are also allowed to contain English words.

We can also combine statements. Given statements $X$ and $Y$, you can combine them via the following methods, which creates another statement whose truth / falsity depends on $X$ and $Y$ as follows:

> [!definition] Combination of Statements.
> - **Conjunction:** The *conjunction of $X$ and $Y$* is a statement which is true if both statements $X$ and $Y$ are true, and false otherwise.
> - **Disjunction:** The *disjunction of $X$ and $Y$* is a statement which is true if at least one of $X$ or $Y$ is true, and false otherwise. 
> - **Negation:** The *negation of $X$* is a statement which is true if $X$ is false, and false otherwise.
> - **If and only if (abbreviated as `iff`):** The *"if and only if" statement of $X$ and $Y$* is a statement that is true if $X$ and $Y$ are both true or both false, and false otherwise.
