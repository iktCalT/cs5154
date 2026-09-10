# Lecture 3 - Test Automation & ISP

Textbook: Introduction to software testing (but it)

Maven: [here](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) and [here](https://maven.apache.org/guides/getting-started/index.html)

## Topics

Test Automation with JUnit4 (not 5) and Maven

JUnit5 is not good for beginners.

Take away: *You can use any programming environment you want in CS 5154*

### Why JUnit

- JUnit is open source: [website](https://junit.org)
- JUnit is widely used
- JUnit can be used
  - with standalone Java programs
  - within an IDE
  - within a build system like Maven

### JUnit features

![junit features](./static/03-junit_features.png)

## Assert

[Doc](https://junit.org/junit4/javadoc/4.12/org/junit/Assert.html)
A good convention to observe is that expected value comes before actual. e.g. `assertEquals(String message, double expected, double actual)`

![alt text](./static/03-junit_example.png)

### Example

In "calc-with-many-tests" (I cannot put it in my repo, because it is the property of professor Owolabi Legunsen. But I think I can describe it: it is an addition function which simple returns `a + b`), it fails because it didn't consider integer overflow.

## Test fixture

![test fixture](./static/03-test_fixture.png)

For example, this is a test fixture:
![test fixture example](./static/03-test_fixture_example.png)

If you check the [first test of min](./demos/test-automation/min/MinTestFirst.java), you can notice that we are initialize a list (and some other setups) for each test. This is repetitive.

You can make your life easier with "test fixtures".

- Test fixtures: methods to set up state before, and to update state after tests
- In [second test of min](./demos/test-automation/min/MinTest.java), they are this part:

  ```java
  private List<String> list;   // Test fixture
  @Before      // Set up - Called before every test method.
  public void setUp()
  {
    list = new ArrayList<String>();
  }
  @After      // Tear down - Called after every test method.
  public void tearDown()
  {
    list = null;  // redundant in this example!
  }
  ```

## Special test case

### If want to assert a exception

![exception](./static/03-assert_exception.png)

### More examples

![more examples](./static/03-more_examples.png)

## Parameterized unit test

Why parameterized test:

![why parameterized test](./static/03-why_parameterized_test.png)

Here is an example:
![parameterized test example](./static/03-parameterized_test_example.png)
In this example, {1, 1, 2} is a test, means "a = 1, b = 1, sum = 2 makes `sum == Calc.add(a, b)` true". Same as test {2, 3, 5}.

## Maven

By maven convention, source files in `src/`, test files are in `src/test/` (use `find . -name '*.java` to check)

Tutorials: [here](https://maven.apache.org/guides/getting-started/index.html) and [here](https://maven.apache.org/guides/getting-started/index.html)

Read [mvn lifecycle page](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html#packaging) amd [s.sh](./demos/test-automation/toy-app/s.sh).

- `mvn compile`: only compile source files (it uses `javac` under the hood). It doesn't compile your test files.
- `mvn test-compile`: compile source files and test files (but not run test)
- `mvn test`: `mvn test-compile` + run test
- **`mvn surefire:test`: run test without compilation**. It runs out of mvn lifecycle, and only uses a plugin. This is fast.

Where are the `.jar` files now? -> They are written in `pom.xml` dependencies. Read this part of `pom.xml`:

```xml
<!-- Find them in https://mvnrepository.com/artifact/junit/junit/4.11 -->
<dependencies> 
  <dependency> 
    <groupId>junit</groupId>
    <artifactId>junit</artifactId>
    <version>4.11</version>
    <scope>test</scope>
  </dependency>
  <dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <version>2.1.214</version>
  </dependency>
</dependencies>
```

Take-away: in maven, everything is configurable.

## ISP

Why ISP? Consider `int threeAverage(int a, int b, int c) { return (a + b + c) / 3; }`. If we want to test all inputs, we need $2^{32} * 2^{32} * 2^{32} = 2^{96}$ inputs!

It is not about `how many inputs can we method on`, but `how many inputs should we method on`

## How model-driven test design can help

## Why ISP

It tells you:

- how to choose those inputs more systematically
- ...
- ...

### 3 key concepts

1. Input domain: the set of all three integers (take example above)
2. Input parameters: a, b, and c
3. Input domain modeling

### Activities of input domain modeling

1. Partition the input domain
2. Choose at least one value ofr each block
3. Combine values across various parameters

***Devils are always in details***

e.g.

- Program: `void foo(String char)` // "char" is a letter
- Input domain: letters of alphabet
- Partitioning characteristic:
  - Block 1: ...
  - Block 2: ...
  - Block 3: ...

Partition based on marks, vowels, encoding...
