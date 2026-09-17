
A structured reading path for understanding threads, concurrency, parallelism, scheduling, async programming, and synchronization.

1. Threads — Start Here
Cornell CS 3410 — Threads

Read:
https://www.cs.cornell.edu/courses/cs3410/2025sp/notes/threads.html

Focus on:

What is a thread?
Why do we need threads?
Threads on a single CPU core
Context switching
Threads vs. processes
Multiple cores and parallel execution
Thread scheduling

Question to answer after reading:

If a computer has only one CPU core, why can multiple threads still be useful?

2. Concurrency vs. Parallelism
Cornell CS 2110 — Concurrency

Read:
https://www.cs.cornell.edu/courses/cs2110/2025fa/lectures/lec26/

Focus on:

Concurrency
Parallelism
Time slicing
Thread scheduling
Blocking threads
Multiple CPU cores
Why concurrency does not necessarily mean parallel execution

Question to answer:

Can a program be concurrent without being parallel?

Expected answer: Yes.

3. Operating Systems — Build the Foundation
Operating Systems: Three Easy Pieces (OSTEP)

Read:
https://pages.cs.wisc.edu/~remzi/OSTEP/

This is a free operating-systems book.

Read these topics roughly in this order:

Processes
Process API
CPU scheduling
Introduction to threads
Thread API
Interlude: Process API
Locks
Condition variables
Semaphores
Common concurrency problems

Focus on understanding:

Program
   ↓
Process
   ↓
Thread
   ↓
OS Scheduler
   ↓
CPU Core


The goal is to understand what actually happens underneath:

thread.run()
     ↓
OS scheduler
     ↓
CPU

4. Single-Threaded Concurrency

After understanding OS threads, learn the alternative:

Event Loops / Async Programming

Study:

Event loops
Non-blocking I/O
async / await
Futures / Promises
Callbacks
Cooperative scheduling
Blocking vs. non-blocking operations

A useful question:

If one thread can handle multiple concurrent tasks, why would we ever need multiple threads?

Try to answer this before moving on.

5. Compare the Two Models

Create a mental model for:

Model A — Single-threaded concurrency
             One thread
                 │
       ┌─────────┼─────────┐
       ↓         ↓         ↓
     Task A    Task B    Task C

       A → B → A → C → B → A


The thread switches between tasks.

Model B — Multi-threaded concurrency
          Multiple OS threads

Thread 1 ─── Task A
Thread 2 ─── Task B
Thread 3 ─── Task C


The OS schedules the threads.

Model C — Parallel execution
Core 1 ─── Task A
Core 2 ─── Task B
Core 3 ─── Task C


Tasks can actually execute simultaneously.

6. Synchronization

Once you understand threads, learn why concurrency becomes difficult.

Study:

Race conditions
Data races
Critical sections
Mutual exclusion
Locks / mutexes
Semaphores
Condition variables
Atomic operations
Deadlocks
Starvation
The Little Book of Semaphores

Read:
https://greenteapress.com/wp/semaphores/

Focus on the classic concurrency problems:

Producer / consumer
Readers / writers
Dining philosophers
Mutual exclusion
7. Practice With Code

Implement the same problem using different models.

For example:

Version 1 — Sequential
Task A
  ↓
Task B
  ↓
Task C

Version 2 — Single-threaded async
Task A ─┐
Task B ─┼── Event Loop
Task C ─┘

Version 3 — Multiple threads
Thread 1 → Task A
Thread 2 → Task B
Thread 3 → Task C

Version 4 — Multiple processes
Process 1 → Task A
Process 2 → Task B
Process 3 → Task C


Then compare:

CPU usage
I/O behavior
execution time
context switching
memory usage
synchronization requirements
Core Questions to Understand

Don't just memorize definitions. Make sure you can answer these:

Threads
What is a thread?
What does an OS thread contain?
What does a thread share with other threads?
What is a thread's stack?
What is a context switch?
Concurrency
What does concurrency actually mean?
Can one thread be concurrent?
Can multiple threads be concurrent?
Why is concurrency useful?
Parallelism
What does parallelism mean?
What role do CPU cores play?
Can one CPU core execute two instructions simultaneously?
Why doesn't having 100 threads mean 100 things execute simultaneously?
Scheduling
Who decides which thread runs?
What happens when a thread blocks?
What is time slicing?
What happens when there are more threads than CPU cores?
Async
How can one thread handle thousands of connections?
What is an event loop?
What does await actually do?
Why is blocking code problematic in a single-threaded event loop?
Synchronization
What is a race condition?
Why do multiple threads create race conditions?
What does a mutex solve?
What is a deadlock?
Why can't we simply remove all locks?
The Mental Model to Eventually Reach

You should eventually be able to look at this:

                 APPLICATION
                      │
             ┌────────┴────────┐
             ↓                 ↓
        Task A              Task B
             │                 │
             └────────┬────────┘
                      ↓
                   THREADS
                      │
              OS SCHEDULER
                      │
          ┌───────────┴───────────┐
          ↓                       ↓
       CPU CORE 1              CPU CORE 2
          │                       │
          └───────────┬───────────┘
                      ↓
                    CPU


and