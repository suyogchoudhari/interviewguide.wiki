After looking at why concurrent programming is important, the next question is how to write a concurrent program.
From our youtube video example, how to increment counter to get the right output. 

First, understand the CRITICAL SECTION. It is a section of the code where a thread is managing shared resources. In our youtube example, counter++ is critical section area.

To solve for concurrency means handling synchronization between multiple threads on their CRITICAL SECTION area.

Some more details: https://professormerwyn.wordpress.com/2015/06/19/solution-to-critical-section-problem/
Read more about: Mutual exclusion, progress, bounded wait

Peterson algorithm for 2 threads synchronizing (using turn variable and flag array) https://www.geeksforgeeks.org/petersons-algorithm-for-mutual-exclusion-set-1/ 

Semaphore for multiple thread synchronization 
https://www.geeksforgeeks.org/semaphores-operating-system/
Semaphore has 2 atomic operations (wait and notify)
Atomic operations are those, which execute in a single step. No context switch happens before completing those operations. 

**Practice problems (must do hands-on)**
* Reader-writer problem
* Producer consumer
* Dining philosopher (https://www.geeksforgeeks.org/operating-system-dining-philosopher-problem-using-semaphores/)
* Sleeping barber problem (https://www.geeksforgeeks.org/operating-system-sleeping-barber-problem/)
* Write your own concurrent hash map (good example of when to reduce the number of locks)