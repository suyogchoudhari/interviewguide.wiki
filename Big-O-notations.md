Before moving forward, let's get familiar with this important concept **Big-O-notation**

Big O notations

1. **Linear**:
For the given N elements, it takes N time  (it can be 1N, 2N, 3N..) to compute the result.
E.g. Find if number exist in given unsorted array.

2. **Logarithmic**:
log 100 = 2, log 1000 = 3, log 10000 = 4 ...... so on.
For the given N elements, it takes log N time to compute the result. i.e if N = 100 it takes ~2 units to compute the result
E.g Find if number exist in given sorted array. (using binary search)

3. **Quadratic**:
For the given N elements, it takes N^x (x can be 2,3,..) time to compute the result.
E.g Find if two numbers exist which sums to given number in an unsorted array
Brute for the method can be two nested loops, which is nothing but N^2 time.

4. **Exponential**:
For the given N elements, it takes x^N (x can be 2,3,..) time to compute the result. 
Most DP brute force problems (https://en.wikipedia.org/wiki/Dynamic_programming)

5. **Asymptotic**: 
https://www.quora.com/What-is-asymptotic-complexity

**Reference material**

* https://www.youtube.com/watch?v=__vX2sjlpXU&vl=en
* https://www.youtube.com/watch?v=v4cd1O4zkGw

If the above videos still don't make sense to you then google by yourself on this topic. It's very important to understand this topic, every program will have time and space complexity associated with it.