Properties and member function inheritance

### Modifiers
* `open` modifier
    * is required for overridable member
    * has no effect when added to members of a final class
    * interface members are open by default
* `override` modifier
    * is required to override
    * A member marked `override` is itself `open`
    * can be put in a primary constructor
    
### Overriding properties
* overriding by a property with an initializer
* It's allowed to override a `val` property by a `var` property
* It's not allowed to override a `var` property by a `val` property

### Calling the superclass implementation
* `super`
* `super@Outer`: to access the superclass of the outer class inside an inner class

### Special cases:
* It's possible to override a non-abstract open member with an abstract one.

#### Overriding rule: 
If a class inherits multiple implementations of the same member from its immediate superclasses, it must override this member and provide its own implementation. 
To denote the supertype from which the inherited implementation is taken, use super qualified by the supertype name in angle brackets, such as `super<Base>`

#### Used in:
* [Inheritance](Inheritance)