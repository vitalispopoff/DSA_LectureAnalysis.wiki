# Chapter 2. Method calls and recursion implementation

Recursion main elements:
* recursive call : a method self-reference
* anchor : a condition that enables the breaking from a feedback loop.


# Chapter 4. Tail recursion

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


# Chapter 5. Nontail recursion

### Example: Reversing the string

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

# Chapter 6. Indirect recursion...
...as opposed to both previous ones: namely the methods referring directly to themselves in a nested calls.
This one is a kind of a society of the mutual back patters, e.g. two methods refering to one another.


 