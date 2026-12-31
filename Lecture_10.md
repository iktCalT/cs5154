# Lecture 10

## Applying Graph-Based Coverage to Source Code

### Rules

#### Rule 8: switch

![alt text](image-1.png)

#### Rule 9: exceptions

This is why in last lecture, [Rule 6](./Lecture_9.md/#rule-6-for) we say the structure is not complete.
![alt text](image-2.png)
> [!important]
> `s = br.readLine();` will also throw exception

Q: exceptions? Notice: IOException, NullPtrException, ... hundreds of exception. In real world practice, you need to check API of all functions/methods to check if there are any exceptions. (In the exam, professor will tell us what exception will be thrown).

Q: what if we call a function that will thrown exceptions but never catch it? -> it will go out of the control of current function (ask AI).

Q: rule of recursion. -> will not be covered in this class.

#### Rule 10: putting rules 1-9 together

![alt text](image-5.png)

## Review: Implementing Graph-based MDTD

![alt text](image-6.png)

### Review: the example of lecture 2

[Example in lecture 2](./Lecture_2.md/#how-to-create-effective-tests):

![alt text](image-7.png)
Now, we can say that the example in lecture 2 is a good design.

### Example of EPC doesn't subsume PPC

![alt text](image-8.png)

## Subsumption

CPC => all other
EPC => EC => NC
PPC => EC => NC
![alt text](image-9.png)

## Summary

![alt text](image-10.png)
[Resource (probably down)](https://cs.gmu.edu:8443/offutt/coverage/GraphCoverage).
