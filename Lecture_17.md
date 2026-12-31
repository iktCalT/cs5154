# Lecture 17 - Mutation Testing Recap and Regression Test Selection

## Recap: Strongly and weakly killing mutants

![alt text](image-158.png)

![alt text](image-159.png)

### Exercise

![alt text](image-160.png)

1. A = 2, B = 1
2. B < A (cannot be B <= A. Because if A == B, it cannot strongly or weakly kill the mutant)
3. Reachability: True (always)\
   Infection: A != B\
   Propagation: A < B (the slide is incorrect! (B < A) = false includes B == A)

Q: if weakly killing won't propagate, why would I need weakly killing?

1. If you cannot even weakly kill a mutant, we don't need to think about strongly killing it!
2. If a mutant cannot be killed weakly, it is a signal of equivalent mutant.

### Why does mutation testing work

![alt text](image-161.png)

![alt text](image-162.png)

### Subsumption

Mutation **subsumes** other (ISP, graph-based, and logic-based) criteria by including specific mutation operators

![alt text](image-163.png)
It is the strongest test criteria, but also most expensive.

## Regression Test

Why regression test selection? => When testing become expensive, companies would not like to use it. Regression test selection is used to save money (make regression testing cheaper)!

![alt text](image-164.png)

### Example: CI

![alt text](image-165.png)
Problem: Regression testing can be very slow\
Solution: Techniques to speed up regression testing

The cost of test is not only high, and also growing:
![alt text](image-166.png)

## Goals

![alt text](image-167.png)

1. Detect regression faults
2. Reduce cost

## Techniques

![alt text](image-168.png)

## Regression Test Selection (RTS)

RTS is a method to speed up regression tests.

![alt text](image-169.png)
Only the test related to the changes needs to be rerun.

The only problem here is: how do I know the mapping is correct.
