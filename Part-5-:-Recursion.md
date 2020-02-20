# 2. Method calls and recursion implementation

Recursion main elements:
* recursive call : a method self-reference
* anchor : a condition that enables the breaking from a feedback loop.

#
# 4. Tail recursion

Apparently the simplest kind of recursion: the recursive call is made as the very last statement - the only of its kind in the block.
In this terms tail recursion is said to be of no particular superiority as a programming technique: a replaceable by an ordinary peasant loop (whether these are supported by a language that is).

```
1  void tail(int i){
2    if(i > 0){
3      System.out.print(i + "");
4      tail(i - 1);
5    }
6  }
```
Obviously the only recursive call is in line 4, and the whole thing may be replaced by this oneliner:

`void tail(int i){for(; i < 0; i--) System.out.print(i + "");}`
#
# 5. Nontail recursion

```
1  void reverse(){
2    char ch = getChar();
3    if (ch!='\n'){
4      reverse();
5      System.out.print(ch);
6      }
7    }
```
The provided example (p.179) presents a method said to print a reverse of an input string.
The `getChar()` method is supposed to be implemented by the user. The hook probably is in the implementation: the method would have to not only get the first char from the string, but also remove it from there. Also - if the recursive call refers to the very same string, the changes must be applied right in the object.

**This example calls for further examination.**

Regardless: the recursion works directly with the stack - LIFO - simple queueing the string beat by beat reverses its order. The printing may be made after the sequence of recursive calls hits the border condition `(ch=='\n')`. Then the buildup of the stack caused by sequenc of the nested calls is eventually dismantled and each call concludes in print of the respective character - all in a sequence up to the first call.

The non recursive version of the algorithm may look like this:
```
1  void reverse(){
2    int i = 0;
3    for(; this.charAt(i++) != '\n';);
4    for(i -= 2; i<0; System.out.print(this.charAt(i--)));
5    }
```
the method needs testing tho as being written off the top of the head.
line 3 is equivalent to the `this.length()`, but "we don't do that here".

#
# 6. Indirect recursion...
...as opposed to both previous ones: namely the methods referring directly to themselves in a nested calls.
This one is a kind of a society of the mutual back patters, e.g. two methods refering to one another.

#
# 7. Nested Recursion

This is to be more complicated case (?) of nesting : the recursive call is not necessarily a distinctive step in the algorithm procedure, but also a parameter of yet another recursive call.
This leads however to madness, like in the case of the Ackerman-Peter equation (p.187):

```
1  double ap(double n, double m){
2    if (n == 0) return m + 1;
3    else if (n > 0 & m == 0) return ap(n - 1, 1);
4    else return ap(n - 1, ap(n, m - 1));
5  }
```
It is said that `ap(4,1)` returns `Math.pow(2,65536) - 3`. Personally, not gonna test it whether the implementation of the algorithm is fine.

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
 