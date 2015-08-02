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

## Hash Map

## Hash Set
