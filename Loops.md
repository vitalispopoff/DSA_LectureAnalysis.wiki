1.1.4 

The source code : main / java / part_01 / chap_01 / [par_04_Loops](https://github.com/vitalispopoff/DrozdekAnalysis/tree/master/src/main/java/part_01/chap_01/par_04_Loops)

# Basics

## While

## Do while

## For

```
for(x ; y ; z);
```

where:
* x is a declaration of an iterator
* y is a loop sustain condition
* z is a evolution of an iterator

Non of the declaration elements is necessary, however in order to birdle the `for()` loop the equivalents of those are still needed.

The loop iteration begins with establishing the iterator (performed once: at the begining), then the sustain condition is checked (`true ` for continuation, `false` to break the loop), Eventually the iterator value is probably copied: the copy is shared with the code block following the loop, and the actual iterator value is overwritten.

When the code block following the loop is performed, the loop is being process again (avoiding declaration/initialization of the iterator, as it's already done) up until the sustain condition becomes false, and break the loop. After this the iterator manages to switch to the next value for the last time, but the code block that follows the loop ain't processed no more.

```
int i;
for(i = 0; i <= 1; i++)System.out.print(i);
System.out.print('\n'+i);
```
The last evolution of the iterator may cause serious issues, and may call for additional care.

```
int i = 0
for ( ; i < 2; i = i < 2 ? i + 1 : i)
  System.out.print(i);
System.out.print('\n'+i);
```
In the example, the last declaration is base on the ternary operator to prevent the incrementation in case of the sustain condition gone false. The loop last processing won't change the value of i.

# Foreach

This one is a bit more sophisticated version of the `for` loop. It automatically iterates through a particular data structure.

```
char[] characters = {65,66,67,68};

for(char c : characters) System.out.println(i);
```

Foreach is available only to the classes implementing the `Iterable` interface

