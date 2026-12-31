# Lecture 24

Final quiz

- More attention on uncovered questions
- Focus on quiz feedbacks

Final homework: based mostly on this lecture.

This lecture: how to find more bugs during testing

-> Fuzzing, probability based test, symbolic execution, AI

## Fine grained tests

![alt text](image-231.png)
Levels of granularity: Unit tests (method level) -> Integration tests (module level) -> E2E tests (system level)

## Example

![alt text](image-232.png)
This is a private method, testing it is hard.

## Inline tests

![alt text](image-233.png)

![alt text](image-234.png)
A finer level: Inline tests. -> It is a statement that allows you to provide arbitrary input and tests oracles.

```java
z = x + y; // statement to be tested

itest().given(x, 1).given(y, 2).checkEq(z, 3); // inline test
```

Scope: it tests exactly previous line before it.

![alt text](image-235.png)

### group()

`group()` evaluates the previous condition (in `if` or `while` statements)
![alt text](image-236.png)
![alt text](image-237.png)

### Pros and cons

Pros:

- You don't need to worry about reachability and controllability.
- You can test private methods easily.
- Get immediate feedback.
- Can self-document code and improve comprehension.
- Compared with assert, it allows arbitrary inputs.

(and we have IDEs to hide these inline tests if we want!)

Cons:

- We don't know if the input is valid
- It cannot choose return type.

![alt text](image-238.png)

## Block tests

![alt text](image-239.png)
Inline test(statement level) -> Block test(fragment level) -> Unit test -> ...

![alt text](image-240.png)

```java
{
  blocktest().given(x, 1).given(y, 2).checkEq(w, 9);
  
  z = x + y;
  w = z * z; // z = 9, pass
}

z += 1; // z = 10, but don't test this line.
```

![alt text](image-242.png)
Scope of block test? It tests from this line all the way to the end of this scope.

Or, we can use `blocktest().end();`

```java
blocktest().given(x, 1).given(y, 2).checkEq(w, 9);
  
z = x + y;
w = z * z; // z = 9, pass

blocktest().end();
```

![alt text](image-241.png)
It can even choose control flow (e.g. which branch of if statement to go into).

It can check return type.

![alt text](image-243.png)
