# Lecture 9

Slides: 5.2 and 5.3

## Touring

![alt text](image-62.png)

[1, 2, 3, 4, 3, 5, 6] does NOT tour [1, 2, 3, 5, 6], because subpath should be contiguous.

![alt text](image-63.png)
But, what if [1, 2, 3, 5, 6] is not feasible, i.e. 3->5 can only pass when 4 is visited.

### Touring with Sidetrips

Tour With Sidetrips: A test path p tours subpath q with sidetrips if and only if every edge in q is also in p in the same order
![alt text](image-64.png)

### Touring with Detours

Some times, even Touring with Sidetrips is infeasible, there is a weaker constraint: touring with detours

Tour With Detours : A test path p tours subpath q with detours if and only if every node in q is also in p in the same order

![alt text](image-65.png)

![alt text](image-66.png)

### Best-effort Touring

![alt text](image-67.png)

### Prime Path Coverage (PPC)

![alt text](image-68.png)

#### Does PPC subsume EPC?

![alt text](image-69.png)
EPC requirements: {[123], [122], [223], [222]}
PPC requirements: {[123], [22]}

A test set covers PPC: {[123], [1223]} -> this test set misses the [222] requirement of EPC. So, PPC does NOT subsume EPC!

![alt text](image-70.png)

### Does EPC subsume PPC?

No. It is easy to find a counter example if you have 2 sequential `if-statements`.

### Lecture 8 summary

![alt text](image-71.png)

## Lecture 9 - Applying Graph-Based Coverage to Source Code

![alt text](image-72.png)
![alt text](image-73.png)

We need to bunch a sequence of statements together to prevent number of test cases exploding
![alt text](image-74.png)

### Rules

These rules make our life easier:
![alt text](image-75.png)

***Make sure you know these rules very well!***

#### Rule 1: if-else statement

![alt text](image-76.png)
When the program ends, we reach the terminal node (node 4). There is no statement in node 4.

#### Rule 2: if-then

![alt text](image-77.png)

#### Rule 3: if-with-return

We can combine print(x) and return together. (But notice, if print is a io print, then it may raise error, in this case, they cannot be combined).
![alt text](image-78.png)

#### Rule 4: while

![alt text](image-79.png)
Node 1 and 2 cannot be bunched together, otherwise, you reset x to 0 after each loop.

#### Rule 5: do-while

![alt text](image-80.png)

#### Rule 6: for

![alt text](image-81.png)
> [!important]
> The graph above is incomplete!
> Because function f(x,y) should have inner graph! We should add it to our graph.

Why don't we merge 3 and 4?

1. y = f(x, y) is a function, you may want to separate it. If it is not a function with inner structure, we can merge it.
2. Because one is explicit statement, one is implicit control flow.
3. Actually, you can merge, this rule is only one possible solution

#### Rule 7: break and continue

![alt text](image-82.png)
