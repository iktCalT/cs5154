# Lecture 7

![alt text](image-33.png)

## Graph

N_0 is a proper subset (not strict subset) of N. So does N_f.
![alt text](image-34.png)

### Example

A dangling '->' is pointing to a node in N_0.\
Nodes with yellow circle is node in N_f.

![alt text](image-35.png)

Me: this is a valid test graph.\
Professor: it is! N = {1}; N_0 = {1}; N_f = {1}; E = {};.

### More exercise

![alt text](image-36.png)

First: N = {1,2,3,4}; N_0 = {1}; N_f = {4}; E = {(1,2), (1,3), (2,4), (3,4)};

Second: ... Notice there is a edge from final node (9) to another node (6); and a edge from a node (6) to initial node (2). **Is it a valid test graph?** -> Yes.

Third: ... No initial node. **It it a valid test graph?** -> No, because N_0 should be non-empty.

## Path

![alt text](image-37.png)

It doesn't mention start should be initial node or end should be final node.\
Also notice that a single node can also be a path!

### Test path

Test path is a subset of path, it requires that starts at a initial node and ends at a final node.

![alt text](image-38.png)

Single entry, single exit (SESE) graph is a subset of graph, it requires that there should be only 1 initial node, and only 1 final node. It is important because in real life, many programs are SESE graph.

### Test path exercise

4 test paths: 12357, 12467, 13457, 13467:
![alt text](image-39.png)

## Graph Coverage

Visit: visit nodes and visit edges
![alt text](image-40.png)

For the exercise above, Test path [ 1, 2, 4, 5, 7 ]

- visited nodes: 1,2,4,5,6
- visited edges: (1,2),(2,4),(4,5),(5,7)
- tours subpaths: [124][245][457][1245][2457][12457]
(technically speaking, each edge and each node is also a tour, but we will include them only if explicitly specify)

![alt text](image-41.png)

Each test case executes one and only one test path.

Relation between test and test path:

- One to one: one test to one test path
- Many to one: many tests may point to same test paths
- Many to many: 

![alt text](image-42.png)
Semantic reachability is harder to achieve than Syntactic readability.
