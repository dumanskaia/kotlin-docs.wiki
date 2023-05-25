### Declaration
* `val` or `var`
* The full syntax for declaring a property:
    `var <propertyName>[: <PropertyType>] [= <property_initializer>]
        [<getter>]
        [<setter>]`
    * initializer, getter, and setter are optional
    * property type is optional if it can be inferred from
        * initializer
        * getter's return type
    * setter is for `var` only
* Backing field
    * Kotlin provides it automatically
        * if the property uses the default implementation of at least one of the accessors
        * if a custom accessor references the property through the field identifier
    * keyword `field` only in property's accessors
* Backing properties: private `_table` property is backing property for public `table` property
* Modifiers and annotations
    * Can be set without changing default getter / setter implementation: 
    `private set`
* If properties have a non-null type, they must be initialized in the constructor

### Compile-time constants﻿
* `const` modifier
* requirements for the property [&]
    *  must be 
        * top level property
        * member of an object declaration
        * member of a companion object declaration
    * type is `String` or primitive type
    * cannot be a custom getter
* can be used in annotations

### Late-initialized properties and variables
* `lateinit` modifier
* only for
    * `var` properties declared inside the body of a class [&]
        * not in the primary constructor
        * property does not have a custom getter or setter
    * top-level `var` properties
    * local `var` variables
* `isInitialized()` method
    * to check if the property is initialized
    * this check is only available for properties that are lexically accessible when declared
        * in the same type
        * in one of the outer types
        * at top level in the same file

### [Overriding properties](Properties-and-member-function-inheritance)

### Properties in interfaces
* Properties
    * are abstract
    * have implementations for accessors
    * can't have a backing field
* Interface members are open by default (so no need to add the "open" modifier explicitly)
* If a function has no body it's considered as abstract by default
* [Overriding rule](Properties-and-member-function-inheritance#overriding-rule)
 
### Extension properties 
* aren't allowed locally, they're allowed at a top-level or class level
* do not insert members into classes
* do not have a backing field
* do not have default accessors: `val House.number = 1 // error: initializers are not allowed for extension properties`

#### Used in:
* [Classes and objects](Classes-and-objects)