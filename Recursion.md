**Recursion** is imp programming style that covers a large number of programs we are going to write.

**First Problem**: return nth Fibonacci number (https://www.mathsisfun.com/numbers/fibonacci-sequence.html). 

(try to write it yourself first with recursion technique)

```
public int nthFibonacciNumber(int n)
{
   //base condition
   if(n == 0 || n == 1)
       return n;

   return nthFibonacciNumber(n-1) + nthFibonacciNumber(n-2);
}
```

****Important things to remember about recursion****
***
1. Always need base terminating condition (check example in above code)
2. It takes stack space to store function call reference. (Detailed video: https://www.youtube.com/watch?v=dxyYP3BSdcQ)
3. If the base condition is missing or doesn't have a proper terminating condition, a program with throw StackOverflow