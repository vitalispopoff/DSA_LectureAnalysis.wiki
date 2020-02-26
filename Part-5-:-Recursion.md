# 2. Method calls and recursion implementation

Recursion main elements:
* recursive call : a method self-reference
* anchor : a condition that enables the breaking from a feedback loop.




#

#
# 8. Excessive recursion...
... or rather useless - to be more precise.

There have to be cases in which the recursion implementation seems easier to write and analyze, the algorithm itself is actually a bad choice.

```
1  int Fib(int n){
2    if(n < 2) return n;
3    else return Fib(n - 2) + Fib(n - 1);
4  }
```
The implementation of the `Fib()` is far from efficient: with each call the calculations start all over again. It is said that by the 30th number in a Fibonacci sequence the algorithm number of recursive calls gets above 2.5 million.
**Would be nice to write a more efficient recursive implementation** (w/ arrayList ?)

Regardless tho - the use of the recursion in this particular case is dissmised by using the De Moiver equation for the nth element of the Fibonacci sequence.
This one may be used in conjunction with the Everest equation for Phi.

```
1  int Fib(int n){
2    Long
3      expo = (long) n; 
4      PHI = 1 - 2 * Math.cos(Math.PI * 0.4L),
5      rootOfFive = Math.power(5.L, 2.L);
6    return (int) Math.round(Math.power(PHI, expo) / rootOfFive);  
7  }
```
**This one also needs confrontation in testing yet.**

#
# 9. Backtracking
 