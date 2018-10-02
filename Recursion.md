We are starting with recursion programming style. Most commonly used and applied in many DS and Algo programs. Almost 60-70% of programs we are going to cover are written in this style.

The first program ( try to write it yourself with recursion technique)

Problem: return nth Fibonacci number (https://www.mathsisfun.com/numbers/fibonacci-sequence.html). 

```
public int nthFibonacciNumber(int n)
{
   //base condition
   if(n == 0 || n == 1)
       return n;

   return nthFibonacciNumber(n-1) + nthFibonacciNumber(n-2);
}
```