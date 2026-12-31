# Lecture 19

Dynamic class-level regression test selection.

## Class-level STAtic RTS (STARTS)

How to know dependency at compile time? -> jdeps. (jdeps tells you all dependencies till the root object)

![alt text](image-177.png)

Direct dependencies of T0: {A, B, C, D}. Remember to look at transitive when counting direct dependencies.

STARTS: when it sees a change on the right hand side (i.e. the "STARTS Dependencies" box), when any class on that box changes, rerun its tests. STARTS never look at left hand side. e.g. if we changes C, T0, T1, T2, TN needs to be rerun.

Q: Is the transitive closure sufficient?\
A: No. If it uses only transitive, and if T3 changes, STARTS don't know it needs to rerun T3. -> We need: transitive and reflexive closure (i.e. add itself, T0: {A, B, C, D, T0}).

### How STARTS works

[Github](https://github.com/TestingResearchIllinois/starts)

![alt text](image-178.png)

Changes: computed in same way as Ekstazi -> clean up comments, debug info, etc. and see diff.

![alt text](image-179.png)
For most version of changes, you don't need to rerun all tests. In most cases, it is worthy spending time to determine which test to run (rather than rerun all tests directly).
![alt text](image-180.png)
The 3 requirements on the image above are always conflict to each other: e.g. if you want your RTS to be precise, then you need more time analyzing -> hurt 1st requirement. -> It is hard to satisfy 3 at same time.

> If you check the ["How RTS works"](./Lecture_18.md/#rts), there are 4 phases, the "change" phase is wrapped in analyze part of this graph.

But across many versions, it may be possible: sometimes, Ekstazi is slower than RerunAll, but on average, it is faster:
![alt text](image-181.png)

## Dynamic (Ekstazi) vs Static (STARTS)

![alt text](image-182.png)
Dynamic: better precision, but more e2e time.\
Static: gather dependency info at compile time, but not safe.

Dynamic is safe (you can find out all affect tests), but we don't say so to static. Static cannot figure out what JVM (dynamic) is doing, and static is over-approximate.

How they work:

Dynamic: check **previous** dependency graph, if any checksum (bytecode - debug info + hash) of its dependencies changes, rerun this test. (and new tests)

STATIC: during compile time, new dependency graph will be generated. And find out the changes with bytecode (we still need previous information). Then find which test's new dependency graph includes these changes.

### STARTS demo

`mvn starts:clean`, `mvn starts:starts`

Dependencies are in file: `./.starts/deps.zlc`

STARTS can be unsafe:

```java
// b.java
Class aClass = Class.forName("edu.cornell.cs5154.a");
```

This makes class B depends on class A. But STARTS treats static strings like any string, it won't know class A depends on B.

## Method level RTS

![alt text](image-183.png)
Since we already know class-level RTS, why learn method-level RTS?

![alt text](image-184.png)

### Safety example

Safety at class level

![alt text](image-185.png)
`Method[] methods = A.class.getDeclaredMethods();` will not include constructor `A() {}`.

When we add a method to A:

- Should Ekstazi/STARTS (**class-level**) select this test? -> Yes they should
- Would Ekstazi select this test? -> Yes, because Ekstazi is dynamic.
- Would STARTS select this test> -> Yes, because ATest depends on A, and A changes.

Safety at method level

- Should Ekstazi/STARTS (**method-level**) select this test? -> Yes, they should
- Would Ekstazi (`Test: {A.m()}`) select this test? -> No, because Ekstazi knows only test depends on m. And method m doesn't change and test itself doesn't change.
- Would STARTS (`Test: {Test}`) select this test? -> No. Because STARTS don't know.

### Module level vs Class level

Module level: analyze very fast, but may over-rerun tests.
Class level: in between.
Method level: is unsafe in some cases.
