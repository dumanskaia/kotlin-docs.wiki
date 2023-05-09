### Meta annotations
* Definition: the annotation is set to other annotations
* `@Target`
    * Definition: specifies which code elements this annotation may refer to
    * Parameter
        * is required
        * Values
            * `CLASS`
            * `ANNOTATION_CLASS`
            * `TYPE_PARAMETER`
            * `PROPERTY`
            * `FIELD`
            * `LOCAL_VARIABLE`
            * `VALUE_PARAMETER`
            * `CONSTRUCTOR`
            * `FUNCTION`
            * `PROPERTY_GETTER`
            * `PROPERTY_SETTER`
            * `TYPE`
            * `EXPRESSION`
            * `FILE`
            * `TYPEALIAS`
        * If we do not specify it explicitly, the corresponding annotation can be applied to the following elements by default:
`CLASS, PROPERTY, FIELD, LOCAL_VARIABLE, VALUE_PARAMETER, CONSTRUCTOR, FUNCTION, PROPERTY_GETTER, PROPERTY_SETTER`
* `@Retention`
* `@Repeatable`
* `@MustBeDocumented`

#### May have a constructor with a property
* Property types
    * Java primitive types
    * String
    * Classes
    ```
    import kotlin.reflect.KClass
    annotation class Ann(val arg1: KClass<*>, val arg2: KClass<out Any>)
    @Ann(String::class, Int::class) class MyClass
    ```
    * Enums
    * Other annotations
    * Arrays of the types listed above
        * `arrayOf()`
        * `[,]`
* Property is read-only
* The value must be a compile-time constant
* Parameter type cannot be nullable

### All open annotations
* Setup:
    * add:
    ```
    plugins {
    id "org.jetbrains.kotlin.plugin.allopen" version "1.8.10"
    }
    ```
* set annotations
    ```
    allOpen {
        annotation("com.my.Annotation")
        // annotations("com.another.Annotation", "com.third.Annotation")
    }
    ```
* Class and all its members are open if
    * the class is annotated and has an open annotation
    * any of its superclasses have an open annotation
* Annotation is open if
    * It's set in `allOpen` settings
    * It's annotated with another open annotation
* What can be annotated
    * class
    * interface
    * data class is not supported
#### Used in:
* Home
* [Inheritance](Inheritance)
* [Class constructors: secondary constructors](Class-constructors#secondary-constructors)