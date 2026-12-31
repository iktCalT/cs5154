# Lecture 20

## Review: Regression Test Selection (RTS)

### Example on CLASS level

![alt text](image-186.png)
**Dynamic dispatch**: for version 1, when we call `b.m()`, the `A`'s `m` will be called (because it is not overridden).

For version 2, when we call `b.m()`, `B`'s `m` will be called.

Question: when we change from version 1 to 2

- Should Ekstazi/STARTS (**class-level**) rerun this test? -> Yes.
- Would Ekstazi (`Test: {B, A}`) rerun this test? -> Yes. Because in version 1, Test: {A, B}. In version 2, B changes.
- Would STARTS (`Test: {B, A, Test}`) rerun this test? -> Yes. Version 1, `Test: {A, B, Test}`, and B is changed in version 2.

### Example on METHOD level

Same as above, but on METHOD level.

- Should Ekstazi/STARTS rerun this test? -> Yes.
- Would Ekstazi (`Test: {A.m()}`) rerun this test? -> No. In version 1, `Test: {A.m()}`, and bytecode in A.m doesn't change.
- Would STARTS (`Test: {A.m(), Test}`) rerun this test? -> ***Yes***. In bytecode of version 1, `B.m()` will be replaced by `A.m()`, so Test: {A.m, Test}. Although bytecode of A.m() doesn't change in version 2. The bytecode of Test changes, so STARTS will rerun it! (But remember, it is because Test's bytecode changes (the Test in `{A.m(), Test}` changes) makes STARTS rerun it, rather than A or B's `m()` changes)

From this example, we know Ekstazi is unsafe on method level. And from last lecture, we know STARTS is also unsafe on method level.

So, don't trust a tool that works ONLY on method level (if you want to be safe).

### RTS Tools

![alt text](image-187.png)

## Test-Suite Reduction (TSR, Minimization)

![alt text](image-188.png)

![alt text](image-189.png)
