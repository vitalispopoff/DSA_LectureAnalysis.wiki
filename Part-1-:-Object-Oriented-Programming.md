# 1. Basics

Program is a sequence of statements - the smallest executable units of code constructed with variables, declarations, and operators.

These are called by their respective string representations separated by appropriate delimiters.

## *Delimiters* 
As mentioned above - delimiters cut and organize the code into a sequences of internally structured statements.

```else return null;```

Spaces devide the statement into *words*, and semicolons conclude each statement.

```
if(true) return false;
```

Brackets provide (packs of) parameters for the statements (e.g. methods).
In particular cases semicolons separate the variables provided within round brackets, or maybe brackets group 
particular packs of statements as if they were variables? Who knows...

```
int a, b, c, d=0;
for(a = 0; a < 1; method(a));
void method(int x, int y, int z);
```

Commas separate the statements as well, however they don't conclude'em.

Curly brackets enclose statements into separated blocks of code, but also - in some cases - packs of data (e.g. arrays).

```
int[] i = new int[2];
{ i = method();}
int[] method(){return {0, 2};} 
```

Square brackets are a part of the array declaration, and provide additional infos to work with them.

Triangle brackets provide type declarations for lists, and - in some cases - classes.

```
List<Integer> i = new ArrayList<>();
```

Finally - periods are used in referring to particular elements with regards to their location within the source code structure (inheritance).

```
static import java.lang.Math.PI;
```

## Variable Declarations

Variable must be declared before using in a program. The declaration consist of specifying both type and name.

```
int i;
```
The name is a string includes letters, underscores or dollar signs, and may include digits as well. It cannot begin with digits tho.
The letters are said to be also of Unicode characters above 192 - **the language is case sensitive**.

Beforu using variables have to be initialized (at least the local ones - **this calls for some test**).
For this purpose assignment operator is used, represented by single equation sign.

```
int _a$1234Ó;
int $Żń95 = 0;
int method($Żń95){
  _a$1234Ó = $Żń95
  return _a$1234Ó;
}
```

Variables may be declared as one of primitive types, or references (like classes).
To keep the OOP paradigm each primitive type has a class-wrapper enabling reference-like initialization.

```
int i = 0;
Integer j = new Integer(3);
String string = new String();
Object object = new Object();
```

## Primitive types

### Boolean (boolean)

### Byte (byte)

### Short (short)

### Character (char)

### Integer (int)

### Float (float, F, f)

### Long (long, L, l)

### Double (double, D, d)

### Operators

### Assignment

### Relational

### Equality

### Logical

### Bitwise

### Shift

### Ternary

### Unary

### Postfix

### Additive

### Multiplicative

