## Basics.

The recursion is like a dog trying to catch its own tail: In order to give a result, the method comes down to prepare the input data and reinitialize itself feeding the new instance with the preprocessed data, than it waits for the called instance to return the result, processes it and returns to whomever the caller was.
It is easy to notice, that the called instances usually have no idea of their place in a call chain. In the most basic cases (tail recursion) the processing of the transfered data is limited so much that it becomes a part of a recursive call.
There must be however an end to the chain of the calls, so the chain of responses could begin. This is acomplished with a break condition, which usually forces returning a result of some kind, this is fed back to the calling instance and processed... The answer chain goes the other way along the call chain up until reaching the very first call of the function. The one of a kind ride it is.

The main elements of the recursion algorithm:
* input data (obviously) : it will be a point of reference (?) in a recursive call, 
* recursive call : a method self-reference, 
* anchor : a condition that enables the breaking from a feedback loop.

### Excessive recursion...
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

The approach presented in this implementation was originally proposed by Richard Bellman (in 1950's) and is called [dynamic programming](https://en.wikipedia.org/wiki/Dynamic_programming).

The main idea behind it is to define a complex problem in terms of overlapping of its sub-problems, and whether this being a case, then memorizing the solutions to those sub-problems rather, than resolving them all over again.

The Fibonnaci recursion algorithm is indeed an exemplar of the type.