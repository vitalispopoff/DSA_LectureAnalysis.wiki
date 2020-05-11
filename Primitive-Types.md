The source code : main / java / part_01 / chap_01 / [par_01_PrimitiveTypes](https://github.com/vitalispopoff/DrozdekAnalysis/tree/master/src/main/java/part_01/chap_01/par_01_PrimitiveTypes)

1.1.1 

***


## [Basics]

These are the most basic elements of the language representing and carrying three types of data: characters, logical, and numerical values. The numerical ones come in two flavours : integers and fractions.
The primitive type variable is exclusive in a way, that - unlike reference types - its instances are directly accessible in memory. That's why their printings in console show the values rather, than well... references which contain data pointing to the specified locations reserved for their values.

The reason of this mess is caused by a fundamental difference between both kinds: primitive types have fixed defined length of the stored data, while the reference types due to their nature (user defined entities) do not. The obvious solution then is to keep the values of the first ones straight in so called stack, and the others in another part of the memory called heap, and reserve the defined chunks of the stack for their signposts : references. 

_primitive type name -> value (stack)_

_reference type name -> reference(stack) -> value (heap)_

That's probably why naming the type the obligatory part of its declaration, as JVM is provided with necessary information on the size of the stack chunk to reserve for the particular value or the reference to it.

##
### [Boolean](https://github.com/vitalispopoff/DrozdekAnalysis/blob/master/src/main/java/part_01/chap_01/par_01_PrimitiveTypes/_01_BooleanTests.java) (boolean)

The smallest possible value to store and process : a single bit. It represents the logical values of boolean (two-valued) logic.

The boolean class wrapper: https://docs.oracle.com/javase/8/docs/api/java/lang/Boolean.html

##
### Byte (byte)

Byte is 8-bit long integer type translated into interval < -128, 128 ).
The type is said to be originally designed for use in processing small numbers stricly for the memory sake.

The byte class wrapper: https://docs.oracle.com/javase/8/docs/api/java/lang/Byte.html

##
### Short (short)

A 16-bit integer containing type which is translates to interval < -32768, 32768 ). Definitely created for the same reason as the byte.

The short class wrapper: https://docs.oracle.com/javase/8/docs/api/java/lang/Short.html

##
### Character (char)

The numerical series combo-breaker is the character type - one of the same word length, as the short, which is straight result of a chosen standard:[UTF-16](https://en.wikipedia.org/wiki/UTF-16).

Because of its strict compatibility with Unicode, the type is convertible to the Integer, hence allowing arithmetic operations on its values.

The character class wrapper: https://docs.oracle.com/javase/8/docs/api/java/lang/Character.html

provides quite a number of methods as well as class fields to work with the type.

##
### [Integer](https://github.com/vitalispopoff/DrozdekAnalysis/tree/master/src/main/java/part_01/chap_01/par_01_PrimitiveTypes/_04_IntegerType) (int)

Probalby the most commonly used numerical type is the Integer. The 32-bit word length enables it to process the values within 

< -2 147 483 648, 2 147 483 648 ).

The integer class wrapper: https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html

##
### Float (float, F, f)

The float type provides 32-bit floating point numbers (i.e. fractions).
These are tricky ones: cut in three chunks of data: 
* sign (+/-)
* significand (depending on the approach it may be an integer, or an actual fraction)
* base

All three create rather handy monstrocity, like : 

(+) 31415926 * 10^-7 ~ Pi

(+) 0.137 * 10^11 ~ age of the universe.

The notation is based on the [IEEE 754-1985](https://en.wikipedia.org/wiki/IEEE_754-1985) standard (vide: [few words on this by some geeks from Princeton](https://introcs.cs.princeton.edu/java/91float/) )

The Float class wrapper https://docs.oracle.com/javase/8/docs/api/java/lang/Float.html provides three additional class fields to help manage with certain arithmetical issues:

* POSITIVE.INFINITY
* NEGATIVE.INFINITY
* Nan (Not-a-Number)

which represent results of dividing a positive, negative, and zero value by 0.

```
float 
  a = .1,
  b = -.1,
  c - 0.,
  d = a/c,
  e = b/c,
  f = c/c;
```

Worth remembering.

### Long (long, L, l)

The long type is a 64-bit integer kind, providing the range of  ~ +/- 10^19 :

< -9 223 372 036 854 775 808, 9 223 372 036 854 775 808 ) 

The long class wrapper : https://docs.oracle.com/javase/8/docs/api/java/lang/Long.html

##
### Double (double, D, d)
