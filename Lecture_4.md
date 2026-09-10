# Lecture 4 - ISP & MDTD

HW0 has to be done individually.

## Q&A

My question is about "test fixture", if I have 100 tests need to initialize list in method A, and 20 tests need to initialize list in other ways (method B, C, D, ...), what should we do?

Professor's answer: there is no golden method

- Method 1: re-initialize those 20. But this method is not neat
- Method 2: create a new test class for each initialize method. But this is also not good, people may ask: why would you place tests with similar target into different classes?

And there is method 3: you may want to create a parent test class and inherit from it.

## ISP

Why ISP:
![why ISP](./static/04-why_isp.png)

How to do ISP:
![alt text](./static/04-isp_steps.png)

[Note] Think about each characteristic in isolation! In the designing stage, we should only choose one characteristic and consider only that characteristic.

Thinking about mixed characteristic is not wrong (it can be done correctly). But it is risky, it is easy to lose some conditions.

### Example 1

![example 1](./static/04-example_1.png)

- Input domain: the set all possible list of strings in Java
- Partitioning characteristics:
  - emptiness
    - block 1: empty list
    - block 2: non-empty list
  - emptiness of strings rather than of lists
    - block 1: contain at least 1 empty string
    - block 2: not contain any empty string
  - size of list
    - block 1: 0 length
    - block 2: odd length
    - block 3: even length

### Example 2

![example 2](./static/04-example_2.png)

When you know something about the function, although the input domain doesn't change, your partitioning characteristic should change.

- Input domain: the set of all possible list of strings (considering user may input arbitrary string as filename)
- Partitioning characteristic
  - Existence of file
    - Block 1: list of nonexistent paths
    - Block 2: list where all elements exist
    - Block 3: list with existent and nonexistent files
  - OS
    - Block 1: MacOS
    - Block 2: Windows
    - Block 3: Linux
    - Block 4: ...
  - Types of filename
    - Block 1: absolute
    - Block 2: relative
    - Block 3: mixture
    - Block 4: invalid (to handle arbitrary strings as filenames)

## How to know partitioning is correct

![correct partitioning](./static/04-correct_partitioning.png)

for example:
Consider the characteristic “order of elements in list F”, you may partition the input space into these 3 blocks:

- b1 = sorted in ascending order
- b2 = sorted in descending order
- b3 = arbitrary order

This is a fishy question. -> What if the list is empty or only has 1 element?

Empty and length of 1 lists can fit multiple blocks, but you should decide which EXACTLY ONE block to place it. Due to the requirement: "Blocks must have no overlap".

- Characteristic C1: List F sorted ascending
  - block “b1.1” for C1 = true
  - block “b1.2” for C1 = false
- Characteristic C2: List F sorted descending
  - block “b2.1” for C2 = true
  - block “b2.2” for C2 = false

![how to know partitioning is complete](./static/04-how_to_know_partitioning_is_complete.png)
![summary of ISP](./static/04-isp_summary.png)

Take away: you should think carefully during the design.

### Optional (weekend) reading

![recommended reading](./static/04-recommended_reading.png)

## MDTD

![3 steps in MDTD](./static/04-three_steps_in_mdtd.png)
![implement MDTD for ISP](./static/04-implement_mdtd_for_isp.png)

### Step 1

Step 1: the testable function is "triang"
![example of step 1](./static/04-mdtd_step_1_example.png)

We may also meet some problems with step 1:
![step 1 problems](./static/04-mdtd_step_1_problems.png)

### Step 2

For `add`, input parameter is `e`. For `findInFile`, input parameter is `key`, BUT, file could also be input parameter.
![step 2](./static/04-mdtd_step_2.png)

## Step 3

![step 3](./static/04-mdtd_step_3.png)
![how to do step 3](./static/04-mdtd_step_3_how_to.png)
