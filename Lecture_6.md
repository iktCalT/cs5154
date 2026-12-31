# Lecture 6 - Coverage Criteria and Input Space Partitioning

[Slides](./slides/04-3-ISP_Criteria.pdf)

![test requirement intro](./static/06-test_requirement_intro.png)

There are $2^6$ input combinations, however, for branch coverage, we only have **$2*6$ test requirements (TRs)**, moreover, to achieve coverage, we need no greater **2*6** tests, because one test can cover multiple test requirements.

For example, if the 6 `if-statement`s is sequential, we **only need 2 tests** (if these `if-statement`s are independent) to fulfill branch coverage!

```java
public void foo (int a, int b, int c, int d) {
  if (a > 6) { System.out.println("a>6"); }
  if (b > 60) { System.out.println("b>60"); }
  if (c > 600) { System.out.println("c>600"); }
  if (d > 6000) { System.out.println("d>6000"); }
  if (a > d) { System.out.println("a>d"); }
  if (b > c) { System.out.println("b>c"); }
}
```

- $2^6$ input combinations: one of them is `a > 6 && b > 60 && c > 600 && d > 6000 && a > d && b > c`.
- 12 test requirements for branch coverage: `a > 6`, `a <= 6`, `b > 60`, `b <= 60`, `c > 600`, `c <= 600`, `d > 6000`, `d <= 6000`, `a > d`, `a <= d`, `b > c`, `b <= c`
- At least 2 tests to achieve 100% branch coverage `a = 1 && b = 1 && c = 0 && d = 0` and `a = 7 && b = 61 && c = 601 && d = 6001`

It is hard to achieve 100% coverage level (infeasible test requirements, they will be covered in later lectures), sometimes we have to give up achieving 100% coverage level. Remember, what really matters is software quality:

![100% coverage](./static/06-100_coverage_1.png)
![100% coverage 2](./static/06-100_coverage_2.png)
![infeasible test requirements](./static/06-infeasible_test_requirement.png)

## Coverage subsumption

Are CCs all equal? e.g. statement coverage vs branch coverage
![are CCs all equal?](./static/06-are_ccs_equal.png)

=> There is difference between the "strengths" of test requirements:
![subsumption](./static/06-subsumption.png)

## Combine different characteristics

We talked about partitioning input space based on characters. Now we have a lot of partitions, each one is based on exactly one character, and each one is dividing the input space

1. With nothing left out
2. Without overlapping

The questions is: how to combine these partitions together?

### All Combinations Coverage (ACoC) Criterion

![ACoC](./static/06-acoc.png)

![ACoC example](./static/06-acoc_example.png)
> The values above are just for illustration. It is a bad idea to choose these values, because boundary values just need to test once. You should make the test value more spread, so you can test more conditions.

ACoC is expensive and strict. But a lot of TRs are not very useful. For example, in the following example, ACoC has 64 TRs, but only 8 of them have all inputs greater than 0 (usually, it is when people write bugs).
![ACoC drawback](./static/06-acoc_drawback.png)

### Each Choice Coverage (ECC) Criterion

![ECC](./static/06-ecc.png)

In this example (note, it is not the `triang` example)
![ECC example](./static/06-ecc-example.png)

It needs only 3 tests to fullfil this criteria. But it doesn't say you can only use 3 tests, of course, you can use more tests.

- Pro: it is very efficient.
- Cons: it misses a lot of combinations, and some of them may lead to faults.

### Pair-Wise Coverage (PWC) Criterion

![PWC](./static/06-pwc.png)

![PWC example](./static/06-pwc_example.png)
> '-' means "doesn't care its value"

PWC asks us to write more tests, but it is still less than ACoC. So, it still may miss some combinations, e.g. (A, 2, y). But it is unavoidable to miss some if you don't want your tests to be too expensive.

### t-Wise Coverage (TWC) Criterion

![TWC](./static/06-twc.png)
When t is 2, TWC is PWC. When t is 1, TWC is ECC. But we usually think t >= 2. When t is number of characters, TWC is ACoC.

TWC subsumes PWC (t >= 2), but TWC doesn't necessary be better than PWC.
![TWC questions](./static/06-twc_questions.png)

### Base Choice Coverage (BCC) Criterion

The ISP criteria that we saw so far are mindless. But starting from BCC, these CCs require domain knowledge:

![BCC](./static/06-bcc.png)
![BCC example](./static/06-bcc_example.png)

It will still miss (A, 2, y). It is useful, because if you know (A, 2, y) may reveal fault, you can choose (A, 2, y) as base choice.

### Multiple Base Choice Coverage (MBCC) Criterion

You can also use multiple base choices. That is: choose more base choice blocks:
![MBCC](./static/06-mbcc.png)

### Recap

![subsumption question](./static/06-subsumption_question.png)

TWC -> PWC
MBCC -> BCC
ACoC -> All other CCs
All other CCs -> ECC

![subsumption answer](./static/06-subsumption_answer.png)
