From an interview perspective, mostly no one asks to directly write some sorting algorithms, but sorting might be part of problems and interviewer might ask which algorithm you are thinking to use and why.
        
Get some terminologies clear about in-place sorting, Internal and External sorting, stable sorting algorithms (https://www.geeksforgeeks.org/sorting-terminology/)   

Let's focus on some famous sorting algorithms.

***

     
**Quick Sort**

1. Short video: https://www.youtube.com/watch?v=Hoixgm4-P4M
2. It is a recursive algorithm. ( [recursion section link](https://github.com/suyogchoudhari/interviewguide/wiki/Practice-Recursion))
3. Time complexity: the best case - nlogn, worst case - n^2, average - nlogn why
4. Space complexity: Takes log n space for stack
5. It is a place sorting.
6. Pivot choosing method (first, random, median of 3 - preferred why?)
7. https://www.geeksforgeeks.org/quick-sort/
8. In Java Array.sort - uses quick sort (depends on the size of the array)
            
**Merge Sort**
1. Short video: https://www.youtube.com/watch?v=4VqmGXwpLqc
2. Usually implemented recursive way ( [recursion section link](https://github.com/suyogchoudhari/interviewguide/wiki/Practice-Recursion))
3. It is a divide and conquers strategy.
4. Time complexity: n log n
5. Space complexity: Takes n space for an auxiliary array
6. Do muscle memory/ memorize of merging two sorted array utility function. (used internally within algorithm)
7. Merge sort is stable. This is most imp thing about merge sort. (https://www.geeksforgeeks.org/stability-in-sorting-algorithms/)
8. MergeSort is parallelizable (How is it MapReduce like?)
9. Used in Inversion count problem (https://www.geeksforgeeks.org/counting-inversions/)
10. In JAVA Collection.sort  uses merge sort for stability reason
11. External Merge Sort is different (don’t get confused). (e.g Sort 256 Billion 32-bit integers using 16GB memory).