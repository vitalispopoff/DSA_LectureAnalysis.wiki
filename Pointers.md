1.4

Source code: ...

## Basics

Oh yeah... the pointers, the pointy thingies that point at other thingies. 

In our case apparently the thingies pointed at are the objects themselves phisically stored in the memory at a certain locations. So the pointers then are just adresses of certain location in memory, where the information on the objects begins. 

To avoid confusion as the "pointer" term may relate to another thingies, another term is used instead: a reference.

```
class Node{
  String name;
  int age;
}
public class Main{
  public static void main(String[] args){

    Node 
      p = null,
      q = new Node ("Bill, 20);
  }
}
```

The `p` and `q` are the pointers, i.e. the references, and it seems that initializing an object as `null` results in the reference to point nowhere in particular, as there is no any area of the memomy reserved for the objects itself.

A fully initialized object, that is with a `new` method, has an exclusive location, at which the metod's data starts, and the location is accessible via the reference (which we intentionally don't call "the pointer").