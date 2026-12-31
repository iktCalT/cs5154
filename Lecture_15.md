# Lecture 15 - Syntax-Based Coverage and Mutation Testing

What do we do in mutation testing? -> *"Make small syntactic changes to source code and see if a test suite is strong enough to detect them."*

![alt text](image-150.png)

![alt text](image-151.png)

- Graph based testing: first R in RIPR
- Logic coverage: increase the I possibility in RIPR
- Mutation testing: P in RIPR

More and more big companies (e.g. Google) start to use mutation testing.

## Learn with code

### JaCoCo

[Demo](https://canvas.cornell.edu/courses/91848/files/15869427?module_item_id=3890324)

[JaCoCo](https://www.eclemma.org/jacoco/) is the library we will focus on: `mvn clean test jacoco:report` (`mvn clean` + `mvn test` + `mvn jacoco:report`), then, open `target/site/jacoco/index.html`

> [!Note]
> When JaCoCo says branch coverage, it is actually clause coverage! Because JaCoCo sees bytecode, and each clause is compiled in to a predicate in bytecode.

Import JaCoCo:
```xml
<!-- pom.xml -->
<plugin>
  <groupId>org.jacoco</groupId>
  <artifactId>jacoco-maven-plugin</artifactId>
  <version>0.8.7</version>
  <executions>
    <execution>
      <id>prepare-agent</id>
      <goals>
        <goal>prepare-agent</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```

## PITest (pronounce: 'pit')

Run [PITest](https://pitest.org/quickstart/): `mvn org.pitest:pitest-maven:mutationCoverage`

```bash
================================================================================
- Statistics
================================================================================
>> Line Coverage: 45/54 (83%)
>> Generated 46 mutations Killed 39 (85%)
>> Mutations with no coverage 2. Test strength 89%
>> Ran 68 tests (1.48 tests per mutation)
```

It also gives you a log file with timestamp under `/target/pit-reports/[timestamp]/index.html`.

Test strength is a very important index.

Import PITest:
```xml
<plugin>
  <groupId>org.pitest</groupId>
  <artifactId>pitest-maven</artifactId>
  <version>1.7.2</version>
  <configuration>
    <mutators>
      <mutator>DEFAULTS</mutator>
      <!-- <mutator>OLD_DEFAULTS</mutator> -->
      <!-- <mutator>STRONGER</mutator> -->
      <!-- <mutator>ALL</mutator>      -->       
    </mutators>
  </configuration>
</plugin>
```

### [Basic concepts](https://pitest.org/quickstart/basic_concepts/)

#### Mutation Operators (or Mutators) 

They are applied to **byte code level**!

The choice of mutators is extremely important!

For example `CONDITIONALS_BOUNDARY_MUTATOR` changes (mutates) boundary conditions: e.g. change `if ( i >= 0 )` to `if ( i > 0 )`.

#### Mutants

By applying the mutation operators PIT will generate a number (potentially a very large number) of mutants.

#### Equivalent Mutations

These 2 are equivalent mutatants.
```java
int i = 2;
if ( i >= 1 ) {
    return "foo";
}

//...
int i = 2;
if ( i > 1 ) {
    return "foo";
}
```

#### Running the tests

If you mutate a place, and some tests fails, the mutant is said "killed". Mutant being killed is a good thing, it shows that your test works!

If non of your test cases fail, we say the mutant is "survived". That's not good signal.

If a mutant cannot compile, we say it is "non viable" or "stillborn".

Mutants may cause infinite loop, and cause "time out".

### Test strength and killed rate

In this example, 89% is 39/(46-2)

```bash
>> Generated 46 mutations Killed 39 (85%)
>> Mutations with no coverage 2. Test strength 89%
```

### [Mutators](https://pitest.org/quickstart/mutators/)

In the PITest report, we see `[INFO] Available mutators : EXPERIMENTAL_ARGUMENT_PROPAGATION,FALSE_RETURNS, ...` these are the mutation operators that introduced in `pom.xml` `<mutator>DEFAULTS</mutator>`

- Increments Mutator applies to local variables only
- Invert Negatives Mutator applies only to variables
- Math Mutator cannot be applied to strings

### PITest modifies on byte code level

To generate bytecode, use `javap`.

You will find "RemoveConditionalMutator_EQUAL_ELSE" has 1 survivor. Why? If we only consider source code, there should be no survivors.

```java
if (i != null || n !=0)
  return i.length()/n;
else
  return -1;
```

=> Becomes:

```java
A: if (i != null) goto C
B: if (n == 0) goto D
C: return i.length()/n;
D: return -1;
```

So, we need to add a test case: i = "a", n = 0, to kill this mutant. (But since this code is buggy, this test case will raise divide by 0 exception.)
