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

## `ExpandoBase`
Kephas provides through `ExpandoBase` a base implementation for expando objects. Objects inheriting from an `ExpandoBase` can be used either as a standalone object, or can wrap an existing instance and expose it as a dynamic object.

### Inheritance guidelines
To inherit from an `ExpandoBase`, the following methods must be overridden:
* `TryGetDictionaryValue(key: string, out value: object): boolean`: Attempts to get the dictionary value from the given data.
* `TrySetDictionaryValue(key: string, value: object, addIfNonExisting: boolean): boolean`: Attempts to set the gived data in the dictionary.
* `IEnumerable<KeyValuePair<string, object>> GetDictionaryEntries()`: Gets the dictionary entries.

## `Expando`
A ready-to-use expando class is `Expando`. Upon initialization, a flag controls how the internal dictionary is used: thread safe or not.

### Examples

#### Plain expando

```C#
    dynamic expando = new Expando();

    expando.Property = "value";
    Assert.AreEqual("value", expando.Property);
```

#### Access over API, dynamic, or indexer

```C#
    public class Person : Expando
    {
        public int Age { get; set; }
    }

    //...
    
    var person = new Person();
    person.Age = 30;     // the age is set through the class API

    dynamic dynPerson = person;
    dynPerson.Age = 23;  // the age is set through the dynamic features
    Assert.AreEqual(23, person.Age);

    person["Age"] = 40;
    Assert.AreEqual(40, person.Age);

    dynPerson.IsOld = true;
    Assert.IsTrue(person["IsOld"]);
```

#### Expose non-dynamic objects as dynamic

```C#
    public class Contact
    {
        public string Name { get; set; }
    }

    //...
    
    var contact = new Contact();
    dynamic dynContact = new Expando(contact);

    dynContact.Name = "John";
    Assert.AreEqual("John", contact.Name);
```

## Usage
Expandos can be sucessfully used where a dynamic context is useful. Examples:
* Context objects, used to provide information about the current execution context, passed along the execution flow.
* Metadata objects, used to provide meta information about entities and other artifacts.