# Foundation

## Announcement

Get Textbook?

## What's a bug?

- Unintended things happen
- Something influences user's experience

Bugs exist even if you cannot tell from the output.

## Terminology

- **Fault**: static defect in the code
- **Error**: incorrect internal state caused by a fault
- **Failure**: observed behavior ≠ expected behavior

**Status**: value of all variables and program counter (PC)

### Example

```java
double avg(double[] nums) {
  int n = nums.length; double sum = 0; int i = 0;
  while (i<n)
    sum = sum + nums[i];
    i = i + 1;
  double avg = sum / n;
  return avg;
}
```

#### Faults

There are 2 faults in the code above:

1. Parenthesis
2. n == 0

#### Errors

1. If input is not an empty array, the value of `i` is wrong, and PC never goes down.
2. If input is an empty array, the value of `avg` is wrong.

#### Failure

1. Due to missing braces, the program never ends (if input is not empty)
2. If input is empty, actually, it can generate correct answer (unexpectedly, thanks to missing braces)

### QA

Is there any failure without fault or error? Short answer, yes. But it's in another level. Not covered in this class.

## Severe result due to failures caused by software fault

See slides.

## Tests

*In software testing, we write tests to find faults before those faults find the users.*

### What is a test

It consists of:

- **Test Case Values**: input data needed to execute the code under test
- **Expected Results**: output that is produced if the code is correct
- **Test Oracle**: decides if observed output match expected output

### Why some "well-tested" software fails

A software is well-tested if it can answer these questions:

- Are the tests effective for finding faults?
- Can testing guarantee the absence of failures?
- Is the software really “well tested”?
- Has the testing been done with the right goals?

### A test is effective if it…

1. (R)eaches program location(s) that may contain a fault (if the PC never goes the the line with fault, you cannot find it)
2. (I)nfects the program state after executing a faulty location
3. (P)ropagates the infected state into incorrect output
4. (R)eveals part of the incorrect output to the test oracle (If there is a failure in your software, but your test don't detect it. Failure still exists, it's just we didn't detect it).

This is called RIPR model.

![RIPR model](./static/02-ripr_model.png)

### How to know is a software well-tested?

Testers use **coverage criteria** to measure how well-tested software is. e.g. path/line/statement/branch/condition coverage

#### Pros and cons of converge criteria

![pros](./static/02-coverage_criteria_pros.png)
![cons](./static/02-coverage_criteria_cons.png)
So, this course is not designed based on coverage criteria.

This coursed will be based on Model-driven test design (MDTD).

### How to create effective tests?

Common answer: a bunch of common cases and edge cases.

It is a good start, but not end.

1. Model into **control flow graph** (how to create a graph will be covered in the future)
2. Look at **all pairs of edges**
3. Test the paths (from entry to exit) that cover all these pairs of edges.

![Step 1](./static/02-step1.png)
![Step 2 and 3](./static/02-step23.png)
![Warp up](./static/02-warpup.png)

## MDTD model

![MDTD model](./static/02-model_driven_design.png)

## Levels of test thinking

Read slides.

## Next

Test automation
