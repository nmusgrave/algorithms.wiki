# Abstract Data Types
## Queue
### Operations
* push
* pop
* is_empty
### Implementations
* array: Can shift all elements on every pop. Alternately, circular by keeping track of current index for head/tail of queue. Very expensive when queue is full- must copy over all elements.
    // wrap around when insert:
    front = (front + 1) % size 
* linked list: very fast insert/delete, can grow large cheaply. 


## Map
### Operations
* insert(key, value)
* find(key)
* remove(key)

### Implementation

|                | insert       | find     | delete       |
|----------------|--------------|----------|--------------|
| unsorted ll    | O(1)         | O(n)     | O(n)         |
| unsorted array | O(1)         | O(n)     | O(n)         |
| sorted array   | O(log n + n) | O(log n) | O(log n + n) |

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

## Splay Tree

## B Tree

## Red-Black Tree 

# Java Particulars

# C/C++ Particulars

***
Sources
[UW CSE 332 Winter 2014](https://courses.cs.washington.edu/courses/cse332/14wi/)