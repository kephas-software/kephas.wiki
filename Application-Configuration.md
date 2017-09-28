# The application configuration

A primary ambient service is the `IAppConfiguration`. 

> Note: It is not registered through composition because it is used by the composition, so it needs to be available prior to building the composition container.

```C#
    var ambientServicesBuilder = new AmbientServicesBuilder();
    ambientServicesBuilder
        .WithAppConfigSettings();
```