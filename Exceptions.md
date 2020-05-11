1.1.5 

The source code : main / java / part_01 / chap_01 / [par_05_Exceptions](https://github.com/vitalispopoff/DrozdekAnalysis/tree/master/src/main/java/part_01/chap_01/par_05_Exceptions)

## Basics

Things tend to go wrong, and they may go wrong quite well, not so great, usually wrong, or even horribly wrong.
Depending on the circumstances the mess made up by the incidents may be taken into consideration when writing the code.

What we're dealing with in these cases are the exceptions : like the reports of the misbehaviour of the program.
These devide into two groups, of which one is to be dissmissed, and the other to be taken care of.

There are certain declarations and syntaxes for use in the cases.

* `throw`
* `throws`
* `try catch finally`

*** 

### throw

The `throw` declaration forces throwing a specified exception.

***

### throws

The declaration is a simple warning that the specified class, or method may throw a defined exception. This also forces securing the code blocks depending on the structure in question with `try catch` syntax.

***

### [try, catch, finally](https://github.com/vitalispopoff/DrozdekAnalysis/wiki/1.3-Conditionals#try-catch-finally)