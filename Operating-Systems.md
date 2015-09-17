# Synchronization Variables

(notes from Anderson's and Dahlin's textbook)

## Lock

Locks support mutual exclusion, to make the execution of some code segment appear to be atomic.

### API and Properties

* state is BUSY or FREE
* acquire() waits until lock is available (puts thread on wait queue), then atomically acquires the lock. Checking and updating the state are a single atomic operation, via compare_and_set.
* release() frees a lock, and puts the thread on a running queue. A thread waiting to acquire will be able to make progress and acquire the lock. 
* key properties:
  * mutual exclusion (safety)
  * progress can be made if multiple threads attempt to acquire the lock (liveness)
  * bounded waiting, to limit the number of times other threads acquire the lock before a specific thread does (liveness)

### Implementation

Uni-Processor
* disable interrupts
* provides mutual exclusion
* system could be unresponsive for long periods
* can't trust user-level program with interrupts disabled

Uni-Processor Queuing
* disable interrupts to change lock's state, then re-enable
* acquire: disable interrupts, move this thread to waiting queue, re-enable interrupts
* release: disable interrupts, schedule a thread, re-enable interrupts

Multiprocessor Spinlock
* atomic instructions to test and set a bit
* ok to use if locks held for short periods
* 0 = free, 1 = busy
* acquire() { while(test_and_set(&value)) {} }
* release() { value = 0 }

Multiprocessor Queuing
* spinlock to protect lock attributes
* thread attempts to acquire the spinlock
  * once acquired, can update lock's state
  * otherwise, put lock's waiting queue
* when lock is released, some thread from its waiting queue is scheduled
* must disable interrupts when moving thread to waiting queue
* waiting queue should be protected by its own spinlock

## Condition Variable

Waits for some state to change. How can we accomplish this?

* polling the state: this burns CPU cycles, and may actually delay scheduling of the desired task
* poll with a delay: reduces overhead of constantly checking state, but adds overhead of de-scheduling and re-scheduling a thread. Latency between detecting state change and being able to act upon it. 
* condition variables

The condition variable works on conjunction with a mutex lock. The lock protects shared state, and the condition variable waits for changes in state. 

### API and Properties

* wait(Lock *lock): atomically release the lock, suspend execution of calling thread and move it onto a waiting queue. When this thread is awoken, it re-acquires the lock before returning from wait.
  * By releasing the lock during wait, it allows other threads to make progress.
  * The lock must be held when wait is invoked, to prevent missing a signal from another thread.
  * Since the lock is released during wait, the calling thread must re-check the invariant after wait returns.
  * Due to this potential interleaving, wait must be invoked from within a loop
* signal(): take one thread off the waiting queue and insert it into the run queue. Invoked while holding a lock and changing state.
  * A thread placed onto the run queue is not necessarily run right away
  * This simplifies the implementation, since scheduling within the condition variable is not important.
* broadcast(): takes all threads off the waiting queue into the run queue. Invoked while holding a lock and changing state.
* condition variables are memoryless

### Hansen/Mesa vs. Hoare Semantics

Hansen/Mesa: Condition variables implement signal by taking a waiting thread and putting it on the run queue. When they are scheduled to run, the thread my block while it attempts to re-gain the lock. Must wait in a loop. These are most commonly used, and have better support for code modularity.

    // Check predicate while waiting, since signal could have been sent from
    // variety of possible state changes
    while(predicateIsTrue) {
        wait(&lock)
    }

Hoare: Signal immediately pauses the calling thread, passes lock ownership to a waiting thread, and starts its execution. When this thread releases the lock, ownership is passed back to the original caller. This ensures that state has not changed after a signal awakens some thread. Can wait and check state with a if-block.

    if(predicateIsTrue) {
        wait(&lock)
    }

### Implementation

A spinlock protects against interrupts when updating the condition variable's internal state. A waiting queue keeps track of threads waiting to receive a signal from the condition variable. 

    class CV {
        SpinLock sp_lock
        Queue waiting
        wait(Lock *lock) {
           sp_lock.acquire()
           disable_interrupts()
           readylist->remove(currentThreadControlBlock)
           waiting.add(currentThreadControlBlock)
           lock->release()
           sp_lock.release()
           suspend()
           enable_interrupts()
           lock->acquire()
        }
        signal() {
           disable_interrupts()
           if (waiting.notEmpty())
               // schedule a thread
           enable_interrupts()
        }
    }
