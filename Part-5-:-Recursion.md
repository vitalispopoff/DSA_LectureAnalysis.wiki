## Basics.

The recursion is like a dog trying to catch its own tail: In order to give a result, the method comes down to prepare the input data and reinitialize itself feeding the new instance with the preprocessed data, than it waits for the called instance to return the result, processes it and returns to whomever the caller was.
It is easy to ... $%^

Recursion main elements:
* recursive call : a method self-reference
* anchor : a condition that enables the breaking from a feedback loop.

## Excessive recursion...
... or rather useless - to be more precise.

There have to be cases in which the recursion implementation seems easier to write and analyze, the algorithm itself is actually a bad choice.

```
1  int Fib(int n){
2    if(n < 2) return n;
3    else return Fib(n - 2) + Fib(n - 1);
4  }
```
The implementation of the `Fib()` is far from efficient: with each call the calculations start all over again. It is said that by the 30th number in a Fibonacci sequence the algorithm number of recursive calls gets above 2.5 million.

There are easier ways to implement the funtion, like iteration, or adapting maths principles, like the De Moiver equation for the nth element of the Fibonacci sequence and the equation for Phi.

```
1  int Fib(int n){
2    double
3      expo = (double) n, 
4      root5 = Math.pow(5., .5),
5      phi = (1. + root5) / 2.;
6    return (int) Math.round(Math.pow(phi, expo) / root5);  
7  }
```

The iteration implementation utilizes on ArrayList<Integer> to store consecutive elements of the sequence.
The idea may be used to revive the recursion implementation, which would rather refer to the once calculated and stored results instead of countless repeating of the calculations.

The source code: [Fibonacci](https://github.com/vitalispopoff/DrozdekAnalysis/blob/master/src/main/java/part_05/chap_07_nestedRecursion/Fibonacci.java)