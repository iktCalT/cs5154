# Lecture 18 - Regression Test Selection (RTS)

Student miss a lot of points in this module.

## RTS

Only rerun the tests affected by the changes:
![alt text](image-170.png)

How RTS works:
![alt text](image-171.png)

**Affected tests**: tests that can (as long as there is chance) behave differently due to teh changes. => Q: how do I know whether a test will change its behavior due to changes?

**Code entity** are different at different granularity:

- Module-level
- Class-level
- Method-level
- Statement-level

![alt text](image-172.png)
The lower you go (finer granularity), the more cost you will spend on finding and analyzing dependency. But the upper you go, you may run more tests (because a module may change a part you never use, but you still need to run a lot of tests related to that module).

In this course, we will focus on **class-level** and ***method-level***.

### Module-level

![alt text](image-173.png)
If we change gmail_server, we need to re-run all tests in "gmail_server", "gmail_server_tests", "buzz_server", "buzz_server_tests"!

Pros: (1) the analysis will be super fast! (Basel is used to build dependencies) (2)you don't need to change your test cases.\
Cons: (1) when you make a small change on common_collections_util, you have to wait all tests finish to push a commit. (2) people will be reluctant to change the core modules.

### Class-level

![alt text](image-174.png)
How do we track changes? -> later

#### Dynamic (Ekstazi)

![alt text](image-175.png)

If changed classes is {C, B}, then T0, T1, T2, TN will be rerun.\
If a test changes, it need to rerun itself. We can regard it as a new test or add it to the changed class set.

If we changed {C, A} and added a class G, what will Ekstazi do? -> It will rerun T0, T2, TN only, and rebuild the dependencies.\
What if T1 depends on G? It is impossible, because if T1 depends on G after adding G, it means we must modify B or T1 itself. Under both case we need to add it to changed class set e.g. {C, A, B}, and we need to rerun T2!

If we add another test TN+1 (new classes: {TN+1, G}), should we rerun TN+1? -> Yes, because (1) we need to make sure it passes (2) we want to build its dependencies.

But how does Ekstazi know to run it? Before we add TN+1, Ekstazi knows only recorded classes {A-F}, recorded test classes {T0-TN}, and all new classes {TN+1, G}. It doesn't know TN+1 is added to your code.\
=> How Ekstazi works is not "only run the affected tests", i.e. {T0, T2, TN}. It instead, "**run all tests except for unaffected ones**", i.e. {all tests except T1 and T2 to TN-1}, i.e. {T0, T2, TN, TN+1}. (Ekstazi uses mvn to run tests, and mvn knows TN+1 is a test).

![alt text](image-176.png)
Ekstazi find dependencies by figure out which classes are loaded while running a test.

Ekstazi knows a class change by hashing the bytecode (.class) files (after cleaning up all comments, debugging-related info) differ (if a class is added, it can also detect it). => Why Ekstazi do so, because a lot of changes won't change the behavior of your code (like, adding a new line, adding a new comment, changes the position of 2 lines but the compiled files don't change).

> Instrument (add code in other's code, e.g. adding timing syntaxes, print statement, debugging in IDEs).

Pros: it is faster at runtime

Cons: we may over-select, e.g. we import a large library, it will analyze the large external library.
