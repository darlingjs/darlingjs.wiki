> Dependency injection is a software design pattern that allows the removal of hard-coded dependencies and makes it possible to change them, whether at run-time or compile-time.
[wikipedia: Dependency injection](http://en.wikipedia.org/wiki/Dependency_injection) 

In DarlingJS we used [AngularJS](http://angularjs.org) notation for annotate points for injection dependency.

#Example
Annotation for injecting module with name *ModuleName* and $entity:
``` javascript
['ModuleName', '$entity', function(Module, $entity) {
...
}]
```