### Types:
* By default all declarations are `public` - declarations are visible everywhere
* `private` declarations can only be accessed from the same scope they are declared in
* "`private` to `this`" #TODO
* `internal` declarations can only be accessed from the same module
* `protected` declarations:
    * can only be accessible by the declaring class and subclasses
    * cannot be set on top-level declarations
* The overriding declarations inherit visibility
