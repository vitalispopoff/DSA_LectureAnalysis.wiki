The source code : main / java / part_01 / chap_01 / [par_02_Operators](https://github.com/vitalispopoff/DrozdekAnalysis/tree/master/src/main/java/part_01/chap_01/par_02_Operators)

# 1.1.2
***


## Basics

Operators are a symbolic representations of the basic actions performed on a single variables.

The following systematics presents operators in the flavours indicating their precedence with respect to the others.

* [postfix](https://github.com/vitalispopoff/DrozdekAnalysis/wiki/1.2-Operators#postfix)
* [unary](https://github.com/vitalispopoff/DrozdekAnalysis/wiki/1.2-Operators#unary)
* [multiplicative](https://github.com/vitalispopoff/DrozdekAnalysis/wiki/1.2-Operators#multiplicative)
* [additive](https://github.com/vitalispopoff/DrozdekAnalysis/wiki/1.2-Operators#additive)
* [shift](https://github.com/vitalispopoff/DrozdekAnalysis/wiki/1.2-Operators#shift)
* relational
* equality
* bitwise AND
* bitwise exclusive OR
* bitwise inclusive OR
* logical AND
* logical OR
* [ternary](https://github.com/vitalispopoff/DrozdekAnalysis/wiki/1.2-Operators#ternary)
* assingment


The operators, **except the assignment flavour**, are evaluated from left to right. The assignment operators evaluate from right to left. 

**The meaning of this disclaimer is to be investigated.**

***

## Postfix

By definition (from the The Java Language Specification, §15.14.2) the postfix operations cooperate with the types convertible to a numeric type (i.e. integral types: `byte`, `short`, `int`, `long`, and `char`, and floating-point types : `float`, and `double` - §4.2). The `boolean` are out, which is a bummer... No, seriously - consider this piece of code:

```
boolean condition(){...}
...
return condition()-- ? false: true;
```
**Nope, it doesn't work...** It causes _a compile-time error_.

Anyways, if the operator doesn't fail, it does apparently a few things:
1. declares two operands: the operated variables value, and a local value of 1,
2. processes a _binary numeric promotion_ (§5.6.2) which:
  * processes an unboxing convertion: converting a reference classes into their primitive type counterparts (e.g. class wrappers into the corresponding primitives);
  * unifies the type, w/ loss of data if necessary - narrowing primitive conversion (§5.1.3) for floating-point types - **this actually needs a factcheck, as the specification is inconsistent ( 5.1.3 vs 4.2.4)**;
  * the values are added together, and the result is stored, but : **The value of the postfix increment expression is the value of the variable BEFORE the new value is stored.**

As we now have all the necessary information in order to successfuly fail in understanding of the operator actuall modus operandi, let's assume that somehow, someday, somewhere we'll gonna get back to the thing, and investigate it closely, for now let's pretend that the postfix adds (subtracts) 1 to (from) a variable value, and stores the result back in the variable in such a way, that the new value is available aftre the entire statement containing the operator is completed.

In other wortds, the postfix is the first to process, and the last to give result. 

The above urge to understand the postfix algorithms is not in vain: the operation results may be surprising, as the example below shows.

```
public static void main(String[] args){
  int a, b = 0;
  try{a = 1 / b++;} catch (Exception e){System.out.print(b);}
  }
```
The example presents a modified version of a standard mistake: dividing by 0. This would result in reporting an ArithmeticException, hence the operation is enclosed in a try-catch block. The first element of the syntax (`try`) runs the code in question as if it was perfectly fine, whether the exception is thrown, it would be intercepted by the other element of the block (catch), upon this another statement would be performed (in this case: print the value of `b` to the console).

The postincrementation is said to be executed as the last step of the statement performance. The example however seems to condradict this course of action. The analysis of the result leads to a conclusion that `b` is copied, and the original variable incremented before,the division is performed. The division itself uses the copied value, so `a` remains not initialized, as the division forces `try` block to break the procedure and throw an exception. This in turn is intercepted by the `catch` block resulting in execution of the inner statement: printing the value of `b`, which happens to be 1.

That's where the presedence of the operators kicks in. The question though is why, and the answer may be in the implementation, which is yet to be analyzed.

***

## Unary

Both types of operators process a single variable. 

* Plus operator `+` indicates positive value of a variable (numbers are positive by default)
* Minus operator `-` indicates negative value
* Logical complement operator `!` inverts the logical value
* Bitwise complement operator `~` inverts ones and zeroes in a number... **wait wat?**
* Inrement operator `++` increments a value by 1
* Decrement operator `--` decrements a value by 1

Unary increment and decrement are also called preincremenation and predecrementation, and as such - the change the value before the use of the updated variable in the statement.

```
int 
  a = 0,
  b = 0;
System.out.println(a++);
System.out.println(--a);
System.out.println(++b);
System.out.println(b--);
```

### Logical complement

The operator inverts the logical value of the variable, or statement. It has its assignment counterpart.

***

## Multiplicative

These are basic arithmetic operations.

* multiplication `*`
* division `/`
* modulo '%'

All three operators have their respective versions of the assignment operation.

### Division

Division throws the [Arithmetic Exception](https://docs.oracle.com/javase/8/docs/api/java/lang/ArithmeticException.html) when dividing an integer type ([byte](https://github.com/vitalispopoff/DrozdekAnalysis/wiki/1.1-Primitive-Types#byte-byte), [short](https://github.com/vitalispopoff/DrozdekAnalysis/wiki/1.1-Primitive-Types#short-short), [int](https://github.com/vitalispopoff/DrozdekAnalysis/wiki/1.1-Primitive-Types#integer-int), [long](https://github.com/vitalispopoff/DrozdekAnalysis/wiki/1.1-Primitive-Types#long-long-l-l)) by zero. Dividing a [floating-point number](https://en.wikipedia.org/wiki/Floating-point_arithmetic) ([float](https://github.com/vitalispopoff/DrozdekAnalysis/wiki/1.1-Primitive-Types#float-float-f-f), [double](https://github.com/vitalispopoff/DrozdekAnalysis/wiki/1.1-Primitive-Types#long-long-l-l)) will return one of the infinities or a NaN.

### Modulo

Modulo returns the rest from the division, but it also takes into account the sign of the left operand.

***

## Additive

The arithmetic operators provide the basic arithmetic calculations:

* addition `+`
* subtraction `-`

The addition operator `+` also enables concatenation of strings.

***

## Shift

Shift operators process the variable values as a binary numbers inserting or removing the LSB (least significant bit) in a certain way.

* left-shift operator `<<` moves the number to the left and insert another bit to the right end as the new LSB
* right-shift operator `>>` moves the number to the right 

The shift operators have their respective assignment counterparts.

***
## [Ternary](https://github.com/vitalispopoff/DrozdekAnalysis/wiki/1.3-Conditionals#ternary-operator--)

Ternary operator is the simplest implementation of the conditional syntax provided with a condition statement returning a boolean value, as well as another two statements assigned to possible outcomes of the condition statement it splits the available routing of the program procedure depending on the state of the defined conditions.

The operator is pretty straightforward in its fixed construction, and not much can be done in terms of its modification: cannot handle lack of any of either the statements, or the declarations. 
It is designed rather for conditional initialization of variables, or returning results; probably doesn't accept anything more than values, single statements, and nesting. Also seems to need an excuse to start processing.

```
int i = new Random().nextInt % 3 < 1 ? -1 : new Random().nextInt % 2 > 1 ? 1 : new Random().nextInt * -1;
return i > 1 ? "yup" : "nah";
```
