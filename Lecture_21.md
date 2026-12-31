# Lecture 21 - Test-Suite Minimization and Test-Case Prioritization

## 3 properties we care

- **Precision**
- **Safety**
- **End-to-end time**

Paper "Predictive Test Selection" is focused on how to be fast.

## Test-suite minimization

"Test-suite reduction (TSR)" and "test-suite minimization (TSM)" are interchangeable.

The idea of TSR:
![alt text](image-190.png)

[Replace the following image with the one with scribbles]
![alt text](image-191.png)

### TSR vs RTS

![alt text](image-192.png)

## TSR process

![alt text](image-193.png)

You can view this table as dependencies or test requirements. Just remember that C here can be modules, classes, statements, methods, branches, etc.

Q: is it a good idea to choose T2 and T4 as TSR?

No, although they cover all Classes, they don't cover all mutants (M2 is missing). -> Their FDLoss is 25% (we hope this loss to be 0)

Size: the number of tests in test suite / the number of tests in original tests

FDLoss: 

- mut(O): mutations killed by original tests
- mut(R): mutations killed by reduction suite
- "\\" means set difference A\b is A-B

### Practice

![alt text](image-194.png)
What if we choose T0 and T2? -> Size = 2/5 = 40%; FDLoss = 1/4 = 25%.

### TSR algorithm

TSR is essentially the set cover problem (NP-Complete) 

- https://math.mit.edu/~goemans/18434S06/setcover-tamara.pdf
- https://web.math.princeton.edu/~nalon/PDFS/aaabnproc2.pdf

So we approximate algorithms:

- Greedy (total vs additional)
- GRE
- GE
- HGS
- ILP (integer linear programming)

We will talk about Greedy and GRE.

## Greedy (total)

![alt text](image-195.png)

For example:
![alt text](image-196.png)
Choose: [T0, T1, T2, T4] (Size = 80%)

### Practice greedy (total)

![alt text](image-197.png)

1. [T1, T2, T3, T4]
2. FDLoss = 0%
3. Yes, T1

### Summary greedy (total)

Greedy (total) is not a good algorithm, because it introduces redundancy (it is not minimal test suite).

## Greedy (additional)

![alt text](image-198.png)

![alt text](image-199.png)

1. Choose T0
2. Consider uncovered elements (C2, C3, C4 tie -> randomly choose one)
3. Choose T3
4. Consider uncovered elements (C4)
5. Choose T4

### Practice greedy (additional)

![alt text](image-200.png)
[T1, T2, T3, T4] (same as greedy (total)) -> also has redundant tests.

## GRE

![alt text](image-201.png)
Choose essential tests first, then use greedy (additional) if there are uncovered tests.

Example:

1. Choose T4 (essential)
2. Consider only C1 and C2
3. Choose randomly (T1 or T2)

### Practice GRE

![alt text](image-202.png)
[T2, T4, T3]

1. Essential: T2 and T4
2. Consider only M2 and M5 -> additional greedy -> choose T3

### Summary GRE

GRE can reduce redundancy, but it is not perfect, we can still construct a case where GRE has redundancy.
