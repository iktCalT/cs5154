# Lecture 16

Mutation testing is EXTREMELY expensive.

If we change mutator configuration from "default" group to "all" group, the demo takes from 2 seconds to 51 seconds. And remember this demo is a very small piece of code.

We should be familiar with default group.

## First order and higher-order mutation testing

First order: change only one place at a time.

Higher order: modify multiple places at one time. It will increase significantly with the code size.

The mutation testing tools decide which to choose. And PITest **always** choose first-order mutation testing.

PITest has incremental analysis, which makes it faster for the latter mutation testing (the first won't be faster).

### Reading

Read "mutation-notes.pdf" and demo.

## Killing Mutants

![alt text](image-152.png)

![alt text](image-153.png)

## Criteria

Mutation Coverage (MC) : For each $m \isin M$, TR contains exactly one requirement, to kill m.
![alt text](image-154.png)

$Strength(MC) = \frac{\# {of} {killed} {mutants}}{\# {of} {all} {mutants} - \# {of} {equivalent} {mutants} - \# {of} {non-viable} {mutants} - \# {of} {uncovered} {mutants}}$

Actually, in most cases, don't minus number of uncovered mutants

## Strongly and weakly killing

RIPR model yields two variants of mutation coverage

![alt text](image-155.png)

![alt text](image-156.png)

### Example

![alt text](image-157.png)

If the mutant is changing line 3 from `X = 0 - X` to `X = 0`. If we choose `X=-6`, this mutant is weakly killed but not strongly killed.

So, we need a negative odd number to strongly kill this mutant.
