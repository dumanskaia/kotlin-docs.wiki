### Constructor types 
* Primary
* Secondary

### Primary constructor 
* Can be only one
* Keyword constructor can be omitted if
    * no annotations
    * no visibility modifiers
* Code inside the constructor is not allowed
* Properties can be declared in the primary constructor
    * val or var
    * can have a default value
    * trailing comma in a properties declaration

### `init` blocks:
* Can be one or more
* Executed in the same order as they appear in the class body

### Secondary constructors
* Can be one or more
* Constructor delegation to:
    * to the primary constructor if it exists
    * to other primary constructors
    * use the keyword `this`
    * use the keyword `super`
* Can have a body (since 1.9.0)
* The code in all initializer blocks and property initializers is executed before the body of the secondary constructor.
* [Annotations](Annotations) can't have a secondary constructor
* Objects can't have a secondary constructor

### Special cases:
* If a non-abstract class does not declare any constructors (primary or secondary), it will have a generated primary constructor with no arguments. The visibility of the constructor will be public.
* If you don't want your class to have a public constructor, declare an empty primary constructor with non-default visibility:

    `class DontCreateMe private constructor() { /.../ }`
* On the JVM, if all of the primary constructor parameters have default values, the compiler will generate an additional parameterless constructor which will use the default values

#### Used in:
* [Classes and objects](Classes-and-objects)