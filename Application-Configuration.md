# The application configuration

A primitive ambient service is the `IAppConfiguration`, which is an [[expando|Expando]] object. 

Through the indexer, the configuration sections may be accessed.

The `GetSettings<TSettings>([section name])` extension method provides a simple way of accessing typed sections, with the following conventions:
* If the section name is not provided, the section name is considered the name of the `TSettings` type without the `Settings` ending, if any.
* The section settings is retrieved from the 

> Note: It is not registered through composition because it is used by the composition, so it needs to be available prior to building the composition container.

```C#
    var ambientServicesBuilder = new AmbientServicesBuilder();
    ambientServicesBuilder
        .WithDefaultAppConfiguration();
```

#