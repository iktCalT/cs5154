# Introduction

Although almost people tested softwares. Few people took software testing courses before.

Professor worked hard to make this class self-contented.

Ask every thing to this email: cs5154-staff@cornell.edu

## Office hours

- Mon, Wed 3:00–4:00pm, Gates 442A
- [Course Website](https://www.cs.cornell.edu/courses/cs5154/2026fa)

## Software testing example

For example: this is an inefficient way of implementing findQuotient. But the question is not about efficiency, is about "is it correct"?
![example](./static/01-example.png)

Before answering this question, let's think about:

### What does correctness mean

It means, under the specification, the software must desired behavior to all inputs (inputs are limited by specification).
![what does correctness mean](./static/01-correctness_meaning.png)

### Formal verification

If we want to use formal verification to prove it, things will become very complicated:
![formal verification](./static/01-formal_verification.png)

Even for this simple program, the formal verification is complicated. Verification is important, but I don't want to do that.

#### Testing vs formal verification

![testing vs verification](./static/01-testing_vs_verification.png)

Other than testing, there are other methods to analyze the correctness of a program:

- Testing
- Fuzzing test
- Peer review
- Runtime verification
- Static/Dynamic analysis
- Formal verification
- ...

### Call back

The problem of the example is that: -> when x is greater than 0, while y is 0, then `findQuotient` will never ends.

## Software testing

![software testing](./static/01-software_testing.png)

## Themes

![course organization](./static/01-course_organization.png)

*Read slides for details of these themes.
