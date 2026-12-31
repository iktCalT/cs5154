# Lecture 14 - Applying Logic Coverage to Source Code & Syntax-Based Coverage and Mutation Testing

Slides [6-3](./slides/06-3-LogicCoverage-Source.pdf) and [7-1](./slides/7-1-MutationTesting.pdf)

![alt text](image-142.png)

![alt text](image-143.png)

## Don't transform

Slides [6-3](./slides/06-3-LogicCoverage-Source.pdf)

### Why not think in this way?

Transform a predicate in this way:
![alt text](image-144.png)
and use PC (or BC):
![alt text](image-145.png)

- Maintenance becomes harder
- Reachability can become harder to compute
- Branch coverage become expensive
- They are not exactly same:\
  CACC on untransformed code requires 4 tests\
  PC on transformed code requires 5 tests. -> more expensive

### Why not think in this way 2?

![alt text](image-146.png)

- We move the complexity into the assignments. CACC asks more. So, this transformation won't make our life easier.

### Conclusion

*"Circumventing logic criteria via program transformations is unsafe"*
![alt text](image-147.png)

## Side effects in predicates

![alt text](image-148.png)

In normal case (i.e. A and B are not function): T F T is impossible for 3 clauses in A && (B || A)

But if B is a function that may change A, it is possible.

=> Try not to write code in this way!

## Summary

![alt text](image-149.png)

## Syntax-Based Coverage and Mutation Testing

Slides: [7-1](./slides/7-1-MutationTesting.pdf)

