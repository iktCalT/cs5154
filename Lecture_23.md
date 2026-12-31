# Lecture 23 - Flaky Tests

Final quiz

- Dec 7th
- Comprehensive
- Close everything
- 75 min, not many contends

## Flaky tests

Flaky Test: a test that can non-deterministically pass or fail when run on the same version of the code

Flaky tests make regression testing unreliable, make people stop trust tests.

![alt text](image-214.png)

Developer made a change and pass local tests, but it fails on remote servers. How could it be?

Moreover, after some time, the codes passes all tests on remote server... How could it be?

![alt text](image-215.png)

When people encounter flaky tests, they start to doubt about test results:
![alt text](image-216.png)

### Textbook vs real world

![alt text](image-217.png)

### Discuss: some root causes of flaky tests?

- Concurrency (data races, dead locks)
- Async calls and waits
- Relies on network conditions
- Extend dependencies (e.g. expired API key/tokens)
- Time (e.g. data from stream may be dependent)
- Randomness
- Inconsistent seeds
- Hardware differences caused time dependence
- Memory corruption
- Test dependence. e.g. not resetting shared states between tests
- Different format on different countries/time zone
- **Making assumption on undefined behaviors**

![alt text](image-219.png)

### Discuss: how to proactively detect flaky tests?

- Run same tests multiple times
- Run same tests on different machines
- Use static or dynamic analysis tools
- Run tests in different orders
- Run tests independently vs run tests together
- Check if time per test varies significantly across runs
- Check if you are relying on data structure orders that are not guaranteed (different version of Java JVM may treat some containers in different orders)

## Studies about flaky tests

A super important paper:
![alt text](image-218.png)

Main causes of flaky tests based on research:
![alt text](image-219.png)

### Async wait

![alt text](image-220.png)
Please note that although sleep may cause flaky, but it doesn't mean sleep is bad.

![alt text](image-221.png)
![alt text](image-222.png)

This fix makes the test less flaky, but not make sure it 100% not flaky.

Although this fix may cause your test slower, we need to do so. People prefer trustworthy tests than fast tests.

![alt text](image-223.png)

### Concurrency

![alt text](image-224.png)

Data race: multiple threads are trying to access same memory and at least one of them is writing.

![alt text](image-225.png)

How to fix? Synchronize threads in tests.
![alt text](image-226.png)

There are some tools (e.g. [Fray](https://github.com/cmu-pasta/fray)) allows you to run threads in different order.

### Test-order dependency

![alt text](image-227.png)

![alt text](image-228.png)

![alt text](image-229.png)
