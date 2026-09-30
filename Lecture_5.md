# Lecture 5 - Implementing Input Space Partitioning

This is "Step 3: Model the input domain" of MDTD.

[Slides: 4-2](./slides/04-2-ISP_Impl.pdf)

Interfaced-based and functionality-based partitioning:
![Interfaced-based and functionality-based partitioning](./static/05-two_IDM_approaches.png)

## Interface-based IDM

![interface-based example](./static/05-example_0.png)

In a interfaced-based IDM, we only care about that `side1`, `side2`, and `side3` are integers. So,

- Partition characteristic: sign of side 1
  - Block 1: `side1` is positive
  - Block 2: `side1` is 0
  - Block 3: `side1` is negative

![interface-based pros and cons](./static/05-pros_and_cons_interface_based.png)

## Functionality-based IDM

![coverage level](./static/05-coverage_level.png)

![functionality based](./static/05-functionality_based.png)

We should do **both** interfaced-based and functionality-based IDM.

## Exercise

![exercise 1](./static/05-exercise_1.png)

**Our discussion:**

- Interface-based: 1. emptiness of list 2. whether the element is null or NaN.
- Functionality-based: whether the element exists in the list or not.

**Professor:**

- Or, whether the list if full or not (because we don't know how it is implemented)

![exercise 1 interface-based](./static/05-exercise_1–interface_based.png)
![exercise 1 functionality-based](./static/05-exercise_1_functionality_based.png)

**Other students:**

- Whether the list and element share the same type (interface-based)

**Note:**

In a interfaced-based case, you are almost always considering parameters separately.

In a functionality-based case, you start considering the relationship between parameters.

## How does one come up with characteristics for the input domain

![example 2](./static/05-example_2.png)

- `withdraw(double balance, double amount)`: If amount is greater than balance.
- `m(Object x, Object y)`: If x and y are pointing to same address.

**[Other arguments are also important]**: But you may miss, in the second case, you should also consider the database (e.g. if it exists or not):

![other arguments](./static/05-other_arguments.png)

***Even if the precondition says some values are not possible, try them out!***

### Checklist

![checklist](./static/05-checklist.png)

About boundary values: although in theory, we only need one representation for each block, we still need to check boundary values in real life practice, because we are human and we may omit some cases.

### Back to `triang()` [example](#interface-based-idm) above

![before refinement](./static/05-example_0_before_refinement.png)
It can be refined to:
![after refinement](./static/05-example_0_after_refinement.png)
Adding partition point 1 because: (1). 1 is the boundary value, it is the smallest valid edge, programmers are easy to make mistakes on it. (2). It is easy to create a invalid triangular when one edge is 1, for example, if edge a is 1, edge b is 10, then edge c = 11, 12, 13, ... can from a invalid triangular. But if edge a is 3, then we can only create invalid triangular when edge c = 13, 14, 15 ...

However, it misses out the cases that values between 0 and 1.
![refinement](./static/05-example_0_refinement.png) (choosing 2 and -1 as b1 and b4 is better than choosing 4, -5, because 2 and -1 are boundary values, it may reveal more problems)

We can also partition base on geometric classification:
![don't overlap](./static/05-example_0_do_not_overlap.png)

Then you may partition in this way: 

1. Firstly, use 4 characteristics to break input domain into 8 blocks;
2. Then look at the relationship of these blocks, and apply some constraint to make sure there is no overlap of blocks (e.g. combine 2 blocks, or divide a block into multiple parts):
![alternative refinement](./static/05-example_0_alternative_refinement.png)

## What is coverage criterion

This is a detour of our course.

### Example 1: statement coverage criterion

Please note that line coverage and statement coverage are different, because you can place multiple statements in a line.

**Statement coverage: you tests should run each statement at least once!**

### Example 2: branch coverage

Branch: condition statements like `if-else`

Our test combination should go through all branches, both true and false.

### Coverage

Every criterion should be test at least once.
