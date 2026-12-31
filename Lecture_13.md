# Lecture 13

Slides: [6-2](./slides/06-2-LogicCoverage-Active.pdf) and [6-3](./slides/06-3-LogicCoverage-Source.pdf)

### Example

![alt text](image-129.png)

If RACC is so good, why we need GACC? -> *RACC often leads to infeasible test requirements* -> can be solved with GACC and CACC.

![alt text](image-132.png)

## CACC

![alt text](image-133.png)

RACC > CACC > GACC

## GACC vs RACC

![alt text](image-130.png)
RACC: for clause a, you are only allowed to pick [1, 5], [2, 6], or [3, 7]

![alt text](image-131.png)
CACC: for clause a, you are allowed to pick [1, 5], [1, 6], [1, 7], [2, 5], [2, 6], [2, 7], [3, 5], [3, 6], or [3, 7]

Does CACC subsume CC? -> Yes, because ***you have to go through all clauses for CACC***.

Same for RACC, GACC. All 3 ACCs [subsume](#subsumption) CC.
![alt text](image-134.png)

## Infeasibility

![alt text](image-135.png)

## Subsumption

![alt text](image-136.png)
CoC => RACC => CACC => GACC => CC\
CoC => RACC => CACC => PC

## Why does CoC/RACC/CACC subsume PC?

The only problem is infeasibility (for other cases, it is obvious that CoC/RACC/CACC can subsume PC), e.g. `a or true` or `a or !a`.

For RACC and CACC, we know it requires the predicate must can be true or false. So, for those examples, RACC and CACC cannot be fulfilled, and PC is also unfulfillable.

For CoC, we just think it is more strict than RACC and CACC.

![alt text](image-137.png)
How to get $p_b$?
=> Use normal steps and apply a xor b = (!a and b) or (a and !b)

![alt text](image-138.png)
To fullfil RACC

- For a: [1, 5] or [2, 6] or [3, 7]
- For b: [2, 4]
- For c: [3, 4]

Smallest number of tests: 4 => [2, 3, 4, 6] (or [2, 3, 4, 7])

## A subtle exercise

p = (a and b) or (a and !b)

a always determines p, but b never determines p.

Why would someone write code like this?

## Applying Logic Coverage to Source Code

![alt text](image-139.png)

![alt text](image-140.png)

### Practice

![alt text](image-141.png)

Answer:

1. y
2. x > 0
3. x == 25
