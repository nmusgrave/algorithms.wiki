## Queue
### Operations
* push
* pop
* is_empty

### Implementation
* array: Can shift all elements on every pop. Alternately, circular by keeping track of current index for head/tail of queue. Pros: More space efficient, memory locality. Cons: Very expensive when queue is full- must copy over all elements

    `front = (front + 1) % size // wrap around when insert`

* linked list: very fast insert/delete if keep pointers to head and tail, can grow large cheaply. Pros: No resizing necessary. Cons: more memory since storing pointers as well

## Stack
### Operations
* push
* pop

### Implementations
* TODO


## Map
|                | insert(k,v)       | find(k)     | delete(k)       |
|----------------|--------------|----------|--------------|
| unsorted ll    | O(1)         | O(n)     | O(n)         |
| unsorted array | O(1)         | O(n)     | O(n)         |
| sorted array   | O(log n + n) | O(log n) | O(log n + n) |
| hash map*      | O(n)         | O(n)     | O(n)         |
*with worst case runtimes

+ TODO alternate implementations


## Priority Queue
Performed upon data with an intrinsic ordering property, that guarantees lower priority items are removed earlier.

| **Worst Case**       	| insert 	| delete_min 	|
|----------------------	|--------	|------------	|
| unsorted array       	| O(1)   	| O(n)       	|
| unsorted linked list 	| O(1)   	| O(n)       	|
| sorted array         	| O(n)   	| O(1)       	|
| sorted linked list   	| O(n)   	| O(1)       	|
| binary search tree   	| O(n)   	| O(n)       	|
| binary heap   	| O(log n)   	| O(log n)     	|

+ Typically by a **binary heap**. Binary tree with completeness (all levels full, except maybe last) and ordering property. Height O(log n)
+ insert O(log n) worst case. O(1) avg case. Insert value at last leaf, and percolate up by repeatedly switching node with parent.
+ delete_min O(log n) worst case. Remove min element. Put last leaf at root, and swap with smallest child till not needed.
+ searching, sorting, v inefficient. Find max in O(n)
+ can represent in an array, where child = cur index (+ 1)
+ build heap: Floyd's Method. Make arbitrary complete tree, then fix from bottom-up. n/4 nodes percolate at most 1 level, n/8 at most 2, .... -> O(n)
