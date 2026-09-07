# Foundation

## Announcement

Get Textbook?

## What's a bug?

- Unintended things happen
- Something influences user's experience

Bugs exist even if you cannot tell from the output.

### Example 1

![example](./static/02-example.png)
In this example, you may say the bug is "i starts with 1" or "when the first element of x is 0, then count is less than expected".

While, the first statement above is talking about "fault", the second statement is talking about "failure". So, let's introduce some terminologies of this course. (Don't simply use "bug" to describe the problem in software testing.)

## Terminology

- **Fault**: static defect in the code
- **Error**: incorrect internal **state** caused by a fault
- **Failure**: observed behavior ≠ expected behavior

The **state** in the definition of **error** means: value of all variables and program counter (PC)

### Example 2

Identify the fault, error, and failure of the following program:

![example 2](./static/02-example_2.png)

#### Faults

There are 2 faults in the code above:

1. Missing curly braces
2. Does not consider n == 0 case

Note: If we don't put braces back, and input an empty array, the program will **unexpectedly** end normally, but this doesn't mean the program has only 1 fault. The fault still exists, it's just not reflected in the result.

#### Errors

1. Due to the missing-curly-braces fault, if input is not an empty array, the value of `i` is wrong (never increments), and PC never goes down.
2. Due to the not-consider-n-is-zero fault, if input is an empty array, the value of `avg` is wrong (assuming we have already fixed the missing-curly-braces fault).

#### Failure

1. Due to missing braces, the program never ends (if input is not empty)
2. If input is empty, and assume we add the missing braces back, then it will encounter "divide by zero" and crash!

### Why is terminology important

![why is terminology important](./static/02-why_terminology_important.png)

### QA

Is there any failure without fault or error? -> Short answer, yes. But it's in another level. Out of the scope of this class.

## Severe result due to failures caused by software fault

Read slides.

## Tests

*In software testing, we write tests to find faults before those faults find the users.*

### What is a test

It consists of:

- **Test Case Values**: input data needed to execute the code under test
- **Expected Results**: output that is produced if the code is correct
- **Test Oracle**: decides if observed output match expected output

### Why some "well-tested" software fails

A software is well-tested if it can answer these questions (if they fail, it means they cannot answer some of these questions):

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
Only when there is an overlap between observed final program state and incorrect final state, can we find out fault/failure with out test case.

In the following example, [0, 2, 7] is a effective test, because it reaches fault, infects program state, as propagates to the final program state, and the observed final state has overlap with incorrect final state, so that the fault can be revealed by oracles.

#### Example 3

![example 3](./static/02-example_3.png)
How do you test this program?

-> Common answer: test a bunch of common cases and test edge cases.

It is a good start, but not end.

### How to know is a software well-tested?

Testers use **coverage criteria** to measure how well-tested software is.

There are hundreds of coverage criteria, like path/line/statement/branch/condition/... coverage

#### Pros and cons of converge criteria

![pros](./static/02-coverage_criteria_pros.png)
![cons](./static/02-coverage_criteria_cons.png)

- *“We cannot solve our problems with the same thinking that we used when we created them”* -- Albert Einstein (?) -- Yogi Bera (?)
- *“It is difficult to create effective tests if we only look at code. We need a higher level of abstraction”* -- Offutt and Ammann

So, this course is not designed based on coverage criteria. It will be based on ***model-driven test design (MDTD)***.

### How to create effective tests?

Steps of creating MDTD:

1. Model into **control flow graph** (how to create a graph will be covered in the future)
2. Look at **all pairs of edges**
3. Test the paths (from entry to exit) that cover all these pairs of edges.

![Step 1](./static/02-step1.png)
![Step 2 and 3](./static/02-step23.png)
![Warp up](./static/02-warpup.png)

## MDTD model

![MDTD model](./static/02-model_driven_design.png)

## Levels of test thinking

![level 0 thinking](./static/02-level_0.png)
![level 1 thinking](./static/02-level_1.png)
![level 2 thinking](./static/02-level_2.png)
![level 3 thinking](./static/02-level_3.png)
![level 4 thinking](./static/02-level_4.png)

## Summary

![summary](./static/02-summary.png)

## Next

Test automation
