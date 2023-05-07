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


#### Used in:
* [Classes and objects](Classes-and-objects)