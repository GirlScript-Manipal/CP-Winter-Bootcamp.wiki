## GCD and LCM
The GCD (Greatest Common Divisor) of two numbers is defined as the largest integer that divides both the numbers. For example, 2 is the GCD of 4 and 6. From this concept, follows something called co-primes. Two numbers are said to be co-prime if their GCD is 1. For example, 7 and 4 are co-primes because their GCD is 1.

LCM (Least Common Multiple) is defined as the smallest integer that is divisible by both the numbers. For example, 6 is the LCM of 2 and 3.

## Euclid's Algorithm
Now, how do we calculate the GCD of two numbers? 
We can of course find the factors of the two numbers and then determine the highest common factor. As the numbers get bigger though ( say 155566328819), factorization becomes ineffective. 

This is where the Euclid’s algorithm comes to our rescue. This algorithm uses the easy-to-prove fact gcd(a, b)=gcd(b, r), where r is the remainder when a is divided by b, or just a%b.

This is an implementation of GCD in C++.  

```cpp 
int GCD(int A, int B)
{
    if (B == 0)
        return A;
    else
        return GCD(B, A % B);
}
```
Using the GCD, we can further find the LCM by using the following function.

```cpp
int lcm(int a, int b)
{
    return (a / gcd(a, b)) * b;
}
```
## Combinatorics

Combinatorics is the branch of mathematics that deals with combinations of elements belonging to a finite set in accordance with some constraints.

### Principle of Addition
The principle of addition states if a one task can be one done in m ways and another task which is mutually exclusive of the first task can be done in n ways, then the the number of possible ways in which either can be done is m+n.

### Principle of Multiplication
The principle of multiplication states that if one task can be done in m ways and another task which is independent of the first task can be done in n ways, after the first task has been performed, then the number of possible ways in which both the tasks can be done is m×n.

### Combinations of Objects
Number of ways in which you can select n objects taken r at a time. (Order does not matter.)

nCr = n! / ( r! (n - r)! )

### Permutations of Objects
Number of ways you can order n objects taken r at a time. (Order matters.)

nPr = n! / (n - r)!

### Rules for Combinatorics
![image](https://user-images.githubusercontent.com/34093139/153815459-5f9db680-efb9-4bfe-826d-582797e45399.png)


## Modulo Arithmetic

Modular arithmetic is the branch of arithmetic mathematics related with the “mod” functionality. Basically, modular arithmetic is related with computation of “mod” of expressions. Expressions may have digits and computational symbols of addition, subtraction, multiplication, division or any other.


Rule for modular addition:
`(a + b) mod m = ((a mod m) + (b mod m)) mod m`

Rule for modular multiplication:
`(a x b) mod m = ((a mod m) x (b mod m)) mod m`

Rule for modular division:
`(a / b) mod m is not equal to ((a mod m) / (b mod m)) mod m.`

Instead it is calculated by: `(a / b) mod m = (a x (inverse of b if exists)) mod m`

Modular Inverse: `if (a x b) mod m = 1 then b is modular inverse of a.`
