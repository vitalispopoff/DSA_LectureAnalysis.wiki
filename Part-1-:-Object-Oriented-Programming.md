## 1. Basics

Program is a sequence of statements - the smallest executable units of code constructed with variable, declarations, and operators.

These are called by their respective string representations separated by appropriate delimiters.

### *Delimiters* 
As mentioned above - delimiters cut and organize the code into a sequences of internally structured statements.

```else return null;```

Spaces devides the statement into *words*, semicolons end each statement.

```
if(true) return false;
```

Brackets provide (packs of) parameters for the statements.
In particular cases semicolons separate the variables provided within round brackets, or maybe brackets group 
particular packs of statements as if they were variables? Who knows...

```
int a, b, c, d=0;
for(a=0; a<1; method(a));
void method(int x, int y, int z);
```

Commas separate the statements as well, however they don't conclude'em.

Curly brackets enclose statements into separated blocks of code, but also - in some cases - packs of data.

```
int[] i = {0, 1, 2};
{ i = method();}
int[] method(){return {0, 2};} 
```

Square brackets are part of the arrays declaration, and provide additional infos to work with them.

Triangle brackets provide type declarations for lists, and - in some cases - classes.

```
List<Integer> i = new ArrayList<>();
```

Finally - periods are used in referring to particular elements with regards to their location within the source code structure (inheritance).

```
static import java.lang.Math.PI;
```

### Variable Declarations
