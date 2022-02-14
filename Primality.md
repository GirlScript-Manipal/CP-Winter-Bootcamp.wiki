### Prime Numbers
This is one of the most important concepts that you'll encounter in the world of competitive programming. A number is said to be prime if it's divisible only by 1 and itself. For example, 2,3 and 5 are some prime numbers.

Now given a positive integer, how can we check if the number is prime or not?

A simple solution is to iterate through all numbers from 2 to n-1 and for every number check if it divides n. If we find any number that divides, we return false. 

```cpp
bool isPrime(int n)
{
    if (n <= 1)  
      return false;

    for (int i=2; i<n; i++)
        if (n%i == 0)
            return false;
 
    return true;
}
 ```
But there are ways to make this faster. This loop doesn't need to run until n-1. We can derive that there will be no factor greater than n/2(excluding itself). Hence the loop can run until n/2 and still give us the right answer.

```cpp
bool isPrime(int n)
{
    if (n <= 1)  
      return false;

    for (int i=2; i<n/2; i++)
        if (n%i == 0)
            return false;
 
    return true;
}
 ```

We can further improve on this by checking till √n because a larger factor of n must be a multiple of smaller factor that has been already checked.

```cpp
bool isPrime(int n)
{
    if (n <= 1)  
      return false;

    for (int i=2; i*i<=n; i++)
        if (n%i == 0)
            return false;
 
    return true;
}
 ```
We can optimize this function quite a bit, for instance by only checking all odd numbers in the loop, since the only even prime number is 2.

There are many other algorithms for primality testing namely Fermat's little theorem, Miller-Rabin test, Solovay-Strassen. You can check [this](https://www.geeksforgeeks.org/prime-numbers/) out to know more about other methods.
