# Lecture 7

[Slides](./slides/05-1-GraphBasedTesting.pdf)

This is the second model in this course:
![graphs](./static/07-graphs.png)

Graph coverage is about reachability (first "R" in RIPR).
![why graph coverage](./static/07-why_graph_coverage.png)

## Terminologies

![terminologies](./static/07-terminologies.png)
> $N_0$ is a proper subset (not strict subset) of N. So does $N_f$.

### Example

A dangling '->' is pointing to a node in $N_0$ (initial node). Nodes with a yellow circle is in $N_f$ (i.e. is a final node).

![graph example](./static/07-graph_example.png)
Is this a valid test graph? -> It is! Where $N = \{1\}$; $N_0 = \{1\}$; $N_f = \{1\}$; $E = \{\}$;.

### More exercises

Write down the initial and final nodes, and the edges:
![exercises](./static/07-more_exercises.png)

- First one: $N = \{1,2,3,4\}$; $N_0 = \{1\}$; $N_f = \{4\}$; $E = \{(1,2), (1,3), (2,4), (3,4)\}$;
- Second one: ... Notice there is a edge from final node (9) to another node (6); and a edge from a node (6) to initial node (2).
- Third one: ... No initial node.

**Are they valid test graphs?** -> 1 and 2: yes, they are valid test graphs; 3: no, because $N_0$ should be non-empty.

### Paths

![paths](./static/07-paths.png)

It doesn't mention start should be initial node or end should be final node. *Notice that a single node can also be a path!*

### Test paths

The concept of test path is a subset of path. They are **paths that start at a initial node and end at a final node**.

![test paths](./static/07-test_paths.png)

### Single entry, single exit (SESE) graphs

The concept of single entry, single exit (SESE) graph is a subset of graph, it requires that there should be only 1 initial node, and only 1 final node. It is important because **in real life, many programs are SESE graph**.

### Test paths exercise

4 test paths: 12357, 12467, 13457, 13467:
![test path exercise](./static/07-test_paths_exercise.png)

## Graph Coverage

### Visit and tour

![visit and tour](./static/07-visit_tour.png)
Usage: a path **visit a node or edge**. A path **tour another path**.

For the exercise above, Test path [ 1, 2, 4, 5, 7 ]

- Visited nodes: {1,2,4,5,6}
- Visited edges: {(1,2),(2,4),(4,5),(5,7)}
- Tours subpaths: {\[1,2,4\]\[2,4,5\]\[4,5,7\]\[1,2,4,5\]\[2,4,5,7\]\[1,2,4,5,7\]} (technically speaking, each edge and each node is also a tour, but we will include them only if explicitly specify)

![terminologies2](./static/07-terminologies2.png)

***Each test case executes exactly one test path.***

Relation between tests and test paths:

- One-to-one: one test to one test path
- Many-to-one: many tests may point to same test paths
- One-to-many and many-to-many: when you have random number: e.g. `if (Math.random() > 0.5) { do A } else { do B }`

## Reachability

![reachability](./static/07-reachability.png)
Semantic reachability is harder to achieve than Syntactic readability.
