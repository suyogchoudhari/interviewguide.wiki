**Let's start with very basic terminologies Process and Thread**
* We can run as many processes we need and as many threads within a process.
* When I said as many, it fairly depends on what is the capacity of our system.
* [OS kernel](https://www.youtube.com/watch?v=mycVSMyShk8) manages both the Process and Threads.
* Simple example the of the process is browser app. And all the code in the browser runs within multiple threads.  
* Here are a couple of videos to understand process and threads
* https://www.youtube.com/watch?v=WYW_zRF-y-I
* https://www.youtube.com/watch?v=h_HwkHobfs0
* Don’t worry about few terms in those videos like context switching, mutex etc if those doesn't make sense at this point.
* Spend more time to make sure you understood these fundamentals

**Now let's check what is Concurrency vs parallelism**
* Modern hardware has multiple cores i.e. CPUs. The standard laptop has 4 cores.
* That means we have a limited number of cores, but we can create as many threads we need as discussed above.
* If we have 4 cores and 4 threads running, they can execute code at the same time. That's parallelism.
* If we have 4 cores and 8 threads, then only 4 threads can execute few lines of code same time, in between they give other threads turn to run. This interleave each other functionality is Concurrency.
* You can also call this interleaving as CONTEXT SWITCHING / CS. Just like when you writing code takes multiple coffee breaks, the thread also takes a break 🙂 
* That means fewer threads, less CS. More threads, more CS. More CS takes more time.
* **Note**: Kernel makes the decision of CS and not thread. The thread doesn’t have control over how many instructions they can run when it gets a chance.
* https://www.youtube.com/watch?v=FChZP09Ba4E

**Now first understand why it is so important to make your program concurrent friendly.**
* We learned that threads within the same process have their respective stack and register but they share data and memory.
* Due to this sharing of data and memory, there can be major consequences because of threads to what (Context Switching)
* I need a story to explain this.
* Imagine you are writing code to increment views on youtube.
* If 10 people open the same video, it creates 10 threads to increment the same counter. The counter is SHARED VARIABLE among all 10 threads.
* Even though you feel like counter++ is a single command, behind the scene its 3 commands
    * read counter from memory, increment it, write counter back to memory.
* Now if we have only 4 cores, that means 4 threads running same time.
* They read the counter variable from memory at the same time, then CS happened, in between other thread updated counter.
* It is like all threads are racing against each other to increment the counter.
* Result can be not having counter value 10 after all 10 threads complete their code. 
* That's my friends is the RACE CONDITION. Inconsistent result due to threads racing against each other.
* Note that RACE CONDITION only happens to variables those are shared.
* Making this code work correct is CONCURRENT PROGRAMMING.
* At scale, it's very hard to debug and find these inconsistencies. 
