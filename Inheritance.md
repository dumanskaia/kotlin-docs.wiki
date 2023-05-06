### Classifier type inheritance
* Can be inherited from
    * only one class, if it is not an interface
    * multiple interfaces
* A class can be inherited from if
    * it's open
        * `open` modifier
        * all-open annotation
    * it's abstract
        * "abstract" modifier
        * sealed class/interface is implicitly abstract
    * it's not
        * data class
        * enum class
        * annotation class
        * object

#### Used in:
* Home