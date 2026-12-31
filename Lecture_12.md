# Lecture 12

[Slides](./slides/06-2-LogicCoverage-Active.pdf)

Recall: predicates ans clauses
![alt text](image-105.png)
What is "?" part? Technically, it is a predicate, but we will just ignore it. So, in this class, when we are asked the predicates in a code, don't include "?".

CoC:
![alt text](image-106.png)
Notice that CoC is expensive. So, we need to find other looser criteria.

## Find a substitute

Goal: test each clause **independently**.

Independent: we want to test a clause when it can determine the true of false of the whole predicate (we will choose the values of other clauses to make it happen). We call it "active" clause.
![alt text](image-107.png)

"Making c_i active": choose a set of minor clauses to make the major clause(c_i) active (determines predicate).
![alt text](image-108.png)

![alt text](image-109.png)
![alt text](image-110.png)

### Major clause example

![alt text](image-111.png)
For A or B: A is a major clause if and only if B is false; For A and B: A is a major clause if and only if B is true.

![alt text](image-112.png)
For A xor B and A iff B: A is a major clause for any B. => ***If I want to test A independently, I can choose any value for B.***

## Active clause coverage

![alt text](image-113.png)

![alt text](image-114.png)
If there are n clauses, we need 2*n TRs for ACC. Just multiply by 2 (no tricks here!).

Why ACC is important: **ACC is a form of Multiple Condition Decision Coverage (MCDC)**, MCDC is so important that FAA imposes it in safety-critical softwares.

> [!Note]
> We are still talking about major clauses, we haven't talked about minor clauses. With different treatment to minor clauses, we will have a set of ACCs.

### ACC example

(Notice the following is NOT a truth table)
![alt text](image-115.png)

## What if the predicate become more and more complex

We don't want to write a truth table to find the minor clauses:

![alt text](image-116.png)

![alt text](image-117.png)

With this algorithm, we don't need to write a truth table.

### Example algorithm for finding minor clauses

![alt text](image-118.png)
Choose a set of b and c that makes $p_a$ true (bc is FF or TF or FT), then this set of b and c is a condition that makes major clause a an active clause.

![alt text](image-119.png)

## Homework

![alt text](image-120.png)

### Exercise

#### Exercise 1

![alt text](image-121.png)
$p_a = p_{a=true} \oplus p_{a=false} = (true \lor b) \oplus (false \lor b) = true \oplus b = !b$

#### Exercise 2

![alt text](image-122.png)
$p_a = p_{a=true} \oplus p_{a=false} = (true \iff b) \oplus (false \iff b) = b \oplus !b = true$

So, no matter what b is, a is an active clause (a always determines the predicate).

## Problems with ACC

![alt text](image-123.png)

![alt text](image-124.png)
Depend on your answer to this question, you the subsumption relation will change.

### Interpretations of this ambiguity

![alt text](image-125.png)

### Option 1 - GACC

![alt text](image-126.png)

#### Problem of GACC

![alt text](image-127.png)
In this example, a is an active clause for any b. So, if we choose a=T, b=T and a=F, b=F, it satisfies GACC (a chooses T and F, and b makes a a determinative clause)! But it doesn't satisfy predicate coverage.

### Option 2 - RACC

![alt text](image-128.png)
