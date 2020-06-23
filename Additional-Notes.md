# UML

## General rules of thumb 

With conceptual models, you shouldn't use operations to specify the interface of a class. Instead, use them to indicate the principal responsibilities of that class(...)"

It seems like an idea to focus on the methods which change the observable state (i.e. the state observable from outside the class) rather than those reporting it.

"A common convension is to try to write operations so that modifiers do not return a value; that way you can rely on the fact that operations that return a velue are queries. Meyer refers to this as the Command-Query separation principle. It's sometimes awkward to do this all the time, but you should do it as much as you can."
[1]>p.45

# Classes

![Class scheme](https://github.com/vitalispopoff/DrozdekAnalysis/blob/master/src/wiki/_Home/uml/class_01a.png)

Boxed and divided into three vertically oredered sections:

* name
* fields (parameters)
* methods (interface)



## syntax of the fields
`visibility name: type multiplicity = default {property-string}`
where

* visibility is the access modifier
* **name** (mandatory)
* type
* multiplicity number of elements (read the **Unidirectional associations**),
* default - a default value of the field if there is defined any,
* property-string - additional properties if there are any, I guess the "final" modifier goes right here

## syntax of the methods
`visibility name (parameter-list) : return-type {property-string}

where

* visibility - an access modifier 
* name
* parameter-list - list of input data parameters (**types only, or types w/ names ?**)
* return-type - type of an output data (**what if `void` ?**)
* property-string - just like above : additional infos

Also worth noting is that the `parameter-list` is formatted like:

`name : type`

# Connections

# Association

Association represents the ability of one instance to send a message to another instance. This is typically implemented with a pointer or reference instance variable, although it might also be implemented as a method argument, or the creation of a local variable. [1]

This ability to communicate is not necessarily implemented by methods, it might be achieved by the referencing one object as a field of anoter. This means, that - at least in Java - the distinction between association and aggregation is a matter of context rather, than strict rule. [2]>4.2

### Unidirectional associations

![unidirectional association scheme](https://github.com/vitalispopoff/DrozdekAnalysis/blob/master/src/wiki/_Home/uml/class_02.png)

An association is a solid line beetween two classes, directed from the source to the target. The name of the property goes (together with its multiplicity) at the targed end of the line.
The target end of the association line **links to the class that is the type of the property**

The numbers depicting multiplicity: 

* `0..1` none
* `1` exactly one - is a must
* `*` more than one 

This however becomes usually a description of an [interval](https://en.wikipedia.org/wiki/Interval_(mathematics)) rather than a fixed ammount: `x..y` , where

* x - lower bound
* y - upper bound

In case of as single value - assume an upper bound delivered.

### Bidirectional associations

![bidirectional association scheme](https://github.com/vitalispopoff/DrozdekAnalysis/blob/master/src/wiki/_Home/uml/class_03.png)
![bidirectional association scheme w/ method indictaion](https://github.com/vitalispopoff/DrozdekAnalysis/blob/master/src/wiki/_Home/uml/class_03a.png)

The same connection line may have two arrows translating into a bidirectional association, in which both classes are the sources of the respective parts of the association.

There's a hook, as the association refers to a method, so there seems a particular one responsible for servcing the bidirectional association would have to deliver the operations to both sides as sources, and targets.

As Fowler points out - this solution breaks the encapsulation on the target side.

![bidirectional association scheme w/ method indictaion](https://github.com/vitalispopoff/DrozdekAnalysis/blob/master/src/wiki/_Home/uml/class_03b.png)

Such a method however is still in one of the classes, and this detail is presented by a black arrow head pointing towards the target, instead two arrows at the opossite ends of the line, I suppose (this is assumed from the [1]>p.42>Fig.3.5.

## Aggregation and Composition

![Aggregation and composition](https://github.com/vitalispopoff/DrozdekAnalysis/blob/master/src/wiki/_Home/uml/class_05.png)

Both depict a relation of possesion one class object by another. Posession means, that the slave object is a feature, a field of a mastering one. The persistence, and strentgh of the relation is the distiction criterion.

### Aggregation

Aggregation [...] is the typical whole/part relationship. This is exactly the same as an association with the exception that instances cannot have cyclic aggregation relationships (i.e. a part cannot contain its whole).

Represented by a line with a white diamond on the primary class end, and the the arrow on the secondary class end pointing additionally at it.

### Composition

Composition [...] is exactly like Aggregation except that the lifetime of the 'part' is controlled by the 'whole'. This control may be direct or transitive. That is, the 'whole' may take direct responsibility for creating or destroying the 'part', or it may accept an already created part, and later pass it on to some other whole that assumes responsibility for it.

More defined relation: the primary class has field(s) that reference(s) to the secondary class.
It's represented the same way as aggregation except for the diamond color: in composition scheme it's black.

# Dependency

Relation between two elements in which changes of one results in changes of the other. It's pretty often equivaltent to a initialization calling ability, ie. the master object has an ability to call a slave object constructor.



![Dependency scheme](https://github.com/vitalispopoff/DrozdekAnalysis/blob/master/src/wiki/_Home/uml/class_04.png)

It is represented by a dashed line connecting both classes with an arrow at the dependent class end, and pointing towards it.

# Inheritance

## Extension

![Extension scheme](https://github.com/vitalispopoff/DrozdekAnalysis/blob/master/src/wiki/_Home/uml/class_04b.png)

## Implementation

![Implementation scheme](https://github.com/vitalispopoff/DrozdekAnalysis/blob/master/src/wiki/_Home/uml/class_04a.png)


## Sources

[1] MFowler, _UML Distilled_
[2] Baeldung, [_Composition, Aggregation, and Association in Java_](https://www.baeldung.com/java-composition-aggregation-association)
[3] MFowler, [Dependency And Association](https://web.archive.org/web/20200116040110/https://martinfowler.com/bliki/DependencyAndAssociation.html)




## Bibliographic notes