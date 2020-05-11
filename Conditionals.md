# 1.1.3 

The source code : main / java / part_01 / chap_01 / [par_03_Conditionals](https://github.com/vitalispopoff/DrozdekAnalysis/tree/master/src/main/java/part_01/chap_01/par_03_Conditionals)

***

## Basics.

Conditionals are the core elements to the logic of the program.

The conditional syntaxes are base on the concept of providing two different outcomes depending on the logical value of the defined condition.

> if true then A else B

***

### [Ternary operator](https://github.com/vitalispopoff/DrozdekAnalysis/wiki/1.2-Operators#ternary)

The ternary operator is a strict implementation of the if-then-else syntax with no alterations of the structrue available other than nesting.

```
Random random = new Random();
int a = random.nextInt();
int b = a > 0 ? -1 : a % 2 == 0 ? 0 : 1;
```

```
return false ? true : false;
```

***

### if, else if, else

This syntax use two expressions `if( )` , `else` and their conjunction `else if( )` to provide a arbitrally long set of possible outcomes with their respective boundary conditions.
The only declaration to demand the condition tho is `if`, as `else` always operates in its context representing the opposite case.

The conjunction of both `else if` is a special case of the `else` as it limits this opposition to yet another particular situation.

The syntax doesn't require all the cases to be specified, that's why its only necessary element is `if( )` declaration.

```
if(situation_01) reaction_01();
else if(situation_02) reaction_02();
else reaction 03();
```

```
if(a == 0){
  a++;
}else{
  System.out.print(--a);
  a++;
}
```

```
if(true)return false;
```

***

### [try, catch, finally](https://github.com/vitalispopoff/DrozdekAnalysis/wiki/1.5-Exceptions#try-catch-finally)

The `try` `catch( )` `finally` is a special variation on the `if` `else` in this way, that it enables dealing with [an exceptions](https://github.com/vitalispopoff/DrozdekAnalysis/wiki/1.5-Exceptions). That's enought about them for now.

`Try` declaration enables runing the code block in question using a separated area of the memory, and in case of an actual exception being thrown, it helps to kill the thread, and send the exception to another element of the syntax : `catch` which intercepts the exception and runs the provided block code that's supposed to clear the mess and help to keep the program going hopefully without noticing the incident.
The third element of the syntax is to be put as the last one and if used would run additional block of code. The thing is, it will execute the the code regardless on the previous parts behaviour.

```
1  int[] array = {1, 2, 3};
2  try{
3    for(int i = 0; i <= int.length; i++)System.out.print(array[i]);
4  } catch (NullPointerException e){
5    System.out.print(e);
6  } // need a finaly here, don't we? 
```