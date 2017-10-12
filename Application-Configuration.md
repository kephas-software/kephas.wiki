# The application configuration

A primitive ambient service is the `IAppConfiguration`, which is an [[expando|Expando]] object. 

* The indexer returns or sets the configuration sections.
* Additionally, the `GetSettings<TSettings>([section name])` extension method provides a simple way of accessing typed sections, with the following conventions:
  * If the section name is not provided, the section name is considered the name of the `TSettings` type without the `Settings` ending, if any.
  * The section settings is retrieved as `appConfiguration[sectionName]` after which the result is converted to `TSettings`, either directly, if possible, or by creating a `TSettings` object to which the properties are set based on the (key, value) pairs in the section.

> Note: It is not registered through the `[SharedAppServiceContract]` because it is used by the composition before constructing the dependency injection container, so it needs to be available prior to building the container.

> By default, the `DynamicAppConfiguration` is registered in the [[ambient services|Application-Environment#ambient-services]], which is a service providing for every requested section an empty [[expando|Expando]] object.

```C#
    var ambientServicesBuilder = new AmbientServicesBuilder();
    ambientServicesBuilder
        .WithDefaultAppConfiguration();
```

#