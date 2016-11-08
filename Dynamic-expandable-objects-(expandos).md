## Dynamic expandable objects (expandos)
### Aims of dynamic expandable objects
* Provide a dynamic behavior, so that, on the fly, new properties may be added to them without recompilation, just like in the dynamic languages like JavaScript or Python.
* Access their properties:
  * directly, with the API defined by their class.
  * by the means of the `dynamic` keyword.
  * by their name, just like a dictionary.

## The `IExpando` interface
Dynamic expandable objects implement the `IExpando` interface, which is an abstraction and an extension of the .NET's `Expando` sealed class. To support conversion to `dynamic`, it inherits the `IDynamicMetaObjectProvider` interface.

Additionally, it has the following properties:
* `this[key: string]: object` indexer, which allows accessing the properties by their names.