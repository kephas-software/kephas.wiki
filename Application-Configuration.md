# The application configuration

A primitive ambient service is the `IAppConfiguration`, which is an expando object. 

Through the indexer, the configuration sections may be accessed.

The `GetSettings<TSettings>([section name])` extension method provides a simple way of accessing typed sections.

> Note: It is not registered through composition because it is used by the composition, so it needs to be available prior to building the composition container.

```C#
    var ambientServicesBuilder = new AmbientServicesBuilder();
    ambientServicesBuilder
        .WithDefaultAppConfiguration();
```

#