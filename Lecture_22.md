# Lecture 22 - Test-Case Prioritization (TCP)

![alt text](image-230.png)
Can we replace RTS with TSR? No, safety reason.

TSR is not so safe.

## Test-Case Prioritization (TCP)

![alt text](image-203.png)

Why it speeds up testing?
![alt text](image-204.png)

1. People won't wait for long until start debugging.
2. You can set your CI: as long as a test fails, stop testing.

## TCP algorithms

![alt text](image-205.png)

## Greedy TCP

![alt text](image-206.png)

## Adaptive Random TCP

![alt text](image-207.png)

1. Randomly choose a test (T_x)
2. Order other tests based on Jaccard distance between T_x

How to break ties? (random or other)

Example:
![alt text](image-208.png)

> Notice that even though T2 and T1 are identical (in coverage), we still need to run T2. (This is not TSR).

## How to evaluate TCP

For a 5-test case, these tests have 5! = 120 orders. How do we know one order is better than another? -> Let's create some faults/mutants and run tests in these orders, see which order can find out faults faster.
![alt text](image-209.png)

### Average Percentage of Faults Detected (APFD)

In another word, we need to find out a order with highest APFD:

![alt text](image-210.png)

#### APFD example

![alt text](image-211.png)

The meaning of $1+3+3+3+1+2+2+5+5+5$: The test first kills mutant 1 is A (the first test); the test that first kills mutant 2 is C (3rd test); the test that first kills mutant 3 is C (3rd test)

Q: what if a mutant cannot be killed by any test? -> TCP only cares about mutants can be killed.

![alt text](image-212.png)

$1 - \frac{1+1+1+1+1+1+1+2+2+2}{10*5} + \frac{1}{2*10} = 1 - \frac{13}{50} + \frac{1}{10} = \frac{42}{50} = 84\%$

Obviously, the second one ([C, E, B, A, D]) is better than the first one ([A, B, C, D, E]), because it finds faults faster (has higher APFD).

## Cost of TCP

We just need to choose correct TCP once and use it repeatedly.

So, although running itself is very costly (need mutation test on different orders, and need to record when a mutant is killed.), its cost is ignored (only need to run once).

## Summary

![alt text](image-213.png)

- Test parallelization: [placeholder]
- Test mocking: some program may be heavy(e.g. GUI), we can instead write a small program that mocks the heavy program.
- Test slicing: [placeholder]
- Optimizing test placement
- Machine-learning based RTS, TCP, etc.
