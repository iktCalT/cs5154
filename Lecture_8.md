# Lecture 8

Slides: [5-1](./slides/05-1-GraphBasedTesting.pdf) and [5-2](./slides/05-2-LoopsInGraphBasedTesting.pdf)

![alt text](image-43.png)

![alt text](image-44.png)

Recall: test path is a path from one of the initial nodes to one of final nodes.

![alt text](image-45.png)

## Structural Coverage Criteria

![alt text](image-46.png)

### Node Coverage

All nodes must be visited
![alt text](image-47.png)

In short: *Node Coverage (NC) : TR contains each syntactically reachable node in G.*

Example:
![alt text](image-48.png)
There are 3 TRs, 4 is not included, because it is not syntactically reachable.

### Edge Coverage

Here is a false definition:
![alt text](image-49.png)

***Edge Coverage (EC) : TR contains each syntactically reachable path of length up to 1, inclusive in G. (It should include path length = 0)***

Example:
![alt text](image-50.png)
Answer: 9 (4 length 1 and 5 length 0), but if not mentioned, count only length 1 paths. So, 4.

![alt text](image-51.png)

- 1, 2, 3
- [1, 2, 3]
- [1, 2], [2, 3]
- [1, 2, 3]

![alt text](image-52.png)

- 1, 2, 3
- [1, 2, 3], [1, 3]
- [1, 2], [1, 3], [2, 3]
- [1, 2, 3], [1, 3]

### Edge-Pair Coverage (EPC)

![alt text](image-53.png)

Exercise:
![alt text](image-54.png)
Paths of Edge Coverage + [1, 4, 5], [2, 4, 5], [3, 4, 5], [1, 4, 6], [2, 4, 6], [3, 4, 6]

![alt text](image-55.png)

![alt text](image-56.png)

Unfortunately, CPC is impossible to satisfy if G has a loop!

*When you are in a exam asking for CPC and you notice there is a loop, just say No!*

## Dealing with Loops in Graph Coverage

![alt text](image-57.png)

### Prime path

Simple path
![alt text](image-58.png)
Notice, [5, 6, 5] is a simple path!

Prime path
![alt text](image-59.png)
> Proper subpath is another name of strict subpath
A prime path is a path that you cannot add any path to its beginning or end to make it become a simple path. So, [5, 6, 5] is also a prime path!

All prime paths are simple paths.

### Algorithm of generating all prime paths

Method 1:

- Write a algorithm computing all simple paths
- Write a algorithm computing all paths who is not a subpath of other paths in the set of simple paths.

Method 2;
![alt text](image-60.png)

### Look closer

If we go through all prime paths, we can test cases:

- Execute loop 0 times
- Execute loop once
- Execute loop more than once

![alt text](image-61.png)
