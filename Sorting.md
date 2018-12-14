From an interview perspective, mostly no one asks to directly write some sorting algorithms. Most of the times sorting is one of the steps to solve the given problem and interviewer might ask which sorting algorithm you are thinking to use and why.
        
Get some terminologies clear about sorting
* In-place sorting
* Internal and External sorting
* Stable sorting algorithms
* Reference: https://www.geeksforgeeks.org/sorting-terminology/

**In the real programming world, we use sorting many times and choosing right sorting algorithm is depends on whether all data can fit into memory, nature of data distribution, sorting on multiple fields (i.e stability) etc.**
  
Let's focus on some famous sorting algorithms.

***


**Selection Sort**
1. Simplest in-place sorting algorithm.
2. Idea is to do `n` iterations and find the smallest element in every iteration.
3. It takes o(n^2) time.
4. Explanation: https://youtu.be/g-PGLbMth_g
     
**Quick Sort**

1. Short video: https://www.youtube.com/watch?v=Hoixgm4-P4M
2. It is a recursive algorithm. ( [recursion section link](https://github.com/suyogchoudhari/interviewguide/wiki/Practice-Recursion))
3. Time complexity: the best case - nlogn, worst case - n^2, average - nlogn why
4. Space complexity: Takes logn space for stack
5. It is a place sorting.
6. Pivot choosing method (first, random, median of 3 - preferred why?)
7. https://www.geeksforgeeks.org/quick-sort/
8. In Java Array.sort - uses quick sort (depends on the size of the array)
            
**Merge Sort**
1. Short video: https://www.youtube.com/watch?v=4VqmGXwpLqc
2. Usually implemented recursive way ( [recursion section link](https://github.com/suyogchoudhari/interviewguide/wiki/Practice-Recursion))
3. It is a divide and conquers strategy.
4. Time complexity: n log n
5. Space complexity: Takes O(n) space for an auxiliary array
6. Do muscle memory/ memorize of merging two sorted array utility function. (used internally within algorithm)
7. Merge sort is stable. This is most imp thing about merge sort. (https://www.geeksforgeeks.org/stability-in-sorting-algorithms/)
8. MergeSort is parallelizable (How is it MapReduce like?)
9. Used in Inversion count problem (https://www.geeksforgeeks.org/counting-inversions/)
10. In JAVA Collection.sort  uses merge sort for stability reason
11. External Merge Sort is different (don’t get confused). (e.g Sort 256 Billion 32-bit integers using 16GB memory).

**Insertion Sort**
1. Another in-place and stable sorting algorithm
2. Worst case time complexity: O(n^2)
3. Explanation: https://youtu.be/JU767SDMDvA
4. Very imp use case of insertion sort: `If data almost sorted and on average each element is not too far from where it belongs.`

**Heap Sort**
            
Need to understand heap data structure first to understand heapsort
            
**External sorts**
            
So far in all above sorting algorithms, the considerations were data can fit into memory. 
External sort is about how to sort a file which does not fit into memory.

**Sorting LinkedList**
1. Sorting LinkedList is not straightforward as sorting array.
2. Sorting LinkedList by mergeSort (mergesort is preferred over quicksort and why? )
3. Very imp 2 utility methods in order to sort LinkedList using merge sort
         How to find mid of LinkedList
         How to merge two LinkedLists
4. Merge sort is preferred over quicksort for LinkedList because merge sort doesn’t need random access like quicksort.
 
***
**IMP notes** 
1. Naive sorting algorithms run in o(n^2) and can be optimized to nlog(n)
2. Why quick sort outperforms MergeSort and HeapSort
* * qsort doesn’t require extra space (actually takes logn space for the stack)
* * even though runtime is n^2 worst case, we can improve it by choosing the right pivot
* * qsort is great at 'locality of references' so it's much faster.