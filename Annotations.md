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


#### Used in:
* Home