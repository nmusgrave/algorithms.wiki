Algs/Data Structures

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

# Java Particulars

# C/C++ Particulars

***
Sources
[UW CSE 332 Winter 2014](https://courses.cs.washington.edu/courses/cse332/14wi/)