# Lecture 11

Why we care about logic coverage:
![alt text](image-11.png)

## Example

![alt text](image-12.png)

## Steps of Logic-based MDTD

![alt text](image-13.png)

Here are two words we need to understand: predicates and clauses

### First attempt to define predicates and clauses

![alt text](image-14.png)

![alt text](image-83.png)
In this example, according to the definition above, `i != null` is a clause and also a predicate. (Although in real life, we don't want to call it a clause. Because people are unwilling to call a predicate a clause.) In this class, it is **both a clause and a predicate.**

![alt text](image-15.png)
Predicate: $(a < b) \lor f (z) \land D \land (m >= n*o)$

4 Clauses: (a < b), f(z), D, m >= n*o

### A more precise definition

![alt text](image-84.png)

## Abbreviations

![alt text](image-85.png)

## Steps

![alt text](image-86.png)
What concept have we learned in this course that can help us here? => coverage criteria

## Coverage criteria

![alt text](image-87.png)

### Go back to previous example

[Example](#example)

This example fulfills predicate coverage (PC), it also satisfies clause coverage (CC).

Notice: PC and CC are in the design phase, so, even if the second clause is short circuited (short circuit happen at implementation level), we think CC is still fulfilled.

## Example 2

![alt text](image-88.png)

PC:

- 1, 2, T, 2, 1, 1 => True
- 1, 2, F, 2, 1, 1 => False

![alt text](image-89.png)

CC:

- 1, 2, T, 2, 1, 1 => T, T, T
- 2, 1, F, 0, 1, 1 => F, F, F

## More on PC and CC

![alt text](image-90.png)
Does CC subsume PC?
No, e.g. short circuit, or a oxr b

e.g. predicate is a xor b, a and b are clauses. Then (a=true, b=true) and (a=false, b=false) is a test set that fulfills CC, but it doesn't fulfill PC.

Does PC subsume CC?
No, e.g. a or b

## We need a stronger coverage criteria

Combinatorial Coverage (CoC)

![alt text](image-91.png)

This is the CoC of previous example:
![alt text](image-92.png)

CoC is a stronger coverage criteria than CC and PC. And CoC subsumes CC. Does CoC subsume PC?

-> Yes, although we can find a example predicate is (a && !a), which will always be evaluate to true. But in this case, we cannot find a test that fulfills PC!

### But

But CoC is expensive:
![alt text](image-93.png)

## We need a criteria is not as costly as CoC

![alt text](image-94.png)
