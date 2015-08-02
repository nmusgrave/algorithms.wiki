# Abstract Data Types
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


## Binary Tree
### Operations
+ pre-order traversal
+ in-order traversal
+ post-order traversal

### Tree properties
+ full: all have 2 or no children
+ complete: all but lowest level full
+ perfect: lowest level full
+ tree of height h:
  + max leaves = 2^h
  + max nodes = 2^(h+1) - 1
  + min leaves = 1
  + min nodes = h + 1

## Binary Search Tree
Motivation: easier to find. Structural (at most 2 children) and ordering (all keys in left subtree < keys in right subtree) properties must be maintained.
### Operations
+ find
  + Recursive: examine nodes, and continue based upon key value in relation to target
  + Iterative: while still examining valid nodes and not found key, continue searching
+ find min: go left till bottom leaf
+ find max: keep trying to go right
+ insert appropriately into leaf
+ build tree: if insert all elements in tree sequentially, may get max depth. Inserting next median every time will build tree of O(log n) height. 
+ delete disrupts structure. Find and remove node, then fix. Cases:
  + no children: trivial
  + one child: slide subtree up to fill gap
  + two children: can replace with largest value in left subtree, or smallest in right. 

## AVL Tree / Balanced Binary Search Tree
Motivation: shallower tree is faster to operate upon, so ensure depth is O(log n) while keeping tree easy to maintain. How keep balancing cost cheap? Perform few operations. Other types such as splay and B keep tree balanced.

Key properties:
+ every subtree is an AVL tree
+ |height(node.left) - height(node.right)| is at most 1
+ n > m(h) gives minimum nodes for tree of height h
  + m(0) = 1, m(1) = 2
  + m(h) = 1 + m(h-2) + m(h-1)
### Operations
+ height(node) = max(height(node.left), height(node.right)) + 1
+ find
+ insert has 4 cases where it may need to fix tree after inserting. 
  + Left-left, left-right (insert on right of left child, so rotate left child's right up 2x), and vice-versa for other side of tree. 
  + Worst case = cost(find) + cost(imbalance) = O(log n) + O(log n) + O(1) = O(log n)
![AVL Tree Rotations](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f5/AVL_Tree_Rebalancing.svg/2000px-AVL_Tree_Rebalancing.svg.png)
+ build tree has worst case O(n log n)


## Hashing
Motivation: if have sparsely populated data set, but large key space, what is an efficient way to access each element? Need
+ fast to compute hash function
+ few collisions. How resolve when they occur?
  + separate chaining, where load factor _lambda_ is average number of items hashed to a bucket. Should remain lambda < 2
  + **open addressing**, where collisions insert at the next available adjacent location. _Probe_ to locate next spot. When delete, need to mark location as deleted, so for subsequent probe/delete/find, know to continue looking past that point. 
  + ith probed location `= (h(k) + f(i)) % P`, where f(0) = 0, and f(i) is probing function
  + **linear probing**: f(i) = i. Cons: gives _primary clustering_ of data around popular buckets. Very bad performance when lambda > 1/2. A ton of cache misses when lambda gets large. Pros: insert guaranteed to succeed when lambda < 1. 
  + **quadratic probing**: f(i) = i^2. Cons: requires lower load factor. Suffers from _secondary clustering_. Pros: success guaranteed when lambda < 1/2. For prime table size P, and all 0 <= i, j <= P/2

 `(h(k) + i^2) % P != (h(k) + j^2) % P`

  + **double hashing**: f(i) = another hash function. Pros: reduces chance of keys colliding, will succeed when lambda < 1 and h(k) = k % P, g(k) = q - (k % q), 2 < q < p, p and q are prime

+ where P is typically a prime table size
  `h(k) = f(k) % P`
+ rehashing: if table becomes too full. Very expensive, but happens decreasingly frequently over time. 
+ equal objects must hash to same location. Very important if overriding equals() function. Must also override hash function as well. 

## Splay Tree

## B Tree

## Red-Black Tree 

## Hash Map

## Hash Set


# Java Particulars

# C/C++ Particulars

***
Sources
[UW CSE 332 Winter 2014](https://courses.cs.washington.edu/courses/cse332/14wi/)