Applications typically need some environment around them, acting like a root for accessing services, and Kephas applications are no different. In the following we present the built-in services for initializing and accessing this environment in Kephas, so that building applications of all kinds remains flexible while being powerful.

## Ambient services

The ambient services are services used at the topmost level in the application. They are first initialized upon application startup, and are accessible through the `IAmbientServices` service contract. ``AmbientServices`` class is the default implementation of this contract. A real world application will have one single instance from which all the application services can be accessed.

* Service contract: **IAmbientServices**
* Instancing: **singleton (shared)**
* Mode: **single**

> For classes not participating in composition, as well as for static context, the ambient services are accessible through ``AmbientServices.Instance`` static property. However, due to the very nature of static members, accessing this property is strongly discouraged, instead the ambient services should be injected through composition.

The `IAmbientServices` interface provides the following methods:
* `GetService(serviceType: Type): object`: gets the service registered with the provided type.
* `RegisterService(serviceType: Type, service: object)`: registers the service instance with the provided service type.
* `RegisterService(serviceType: Type, serviceFactory: Func<object>)`: registers the service factory with the provided service type. This is useful when the control of the instantiation of ambient services is a requirement.
* `IsRegistered(serviceType: Type): boolean`: indicates whether a service with the provided type is registered as ambient service.

> Note: Invoking `RegisterService()` methods multiple times with the same service type will override the previous registrations (last call wins).

Inherited functionality:
* Inherits from the .NET's `IServiceProvider` (where the `GetService` is defined).
* Is an [[expando|Dynamic-expandable-objects-(expandos)]] object, so that, at runtime, apart from registering services, additional properties may be attached to it on the fly.

## Ambient services builder

The ``AmbientServicesBuilder`` is the class used for initializing the ambient services. If the ``AmbientServices`` instance is provided in the constructor, that instance is configured, otherwise the global ``AmbientServices.Instance`` is used.

> Important: using local ambient services is very handy especially in unit testing, or any other scenario where isolated ambient services are required.

### Example of initializing the global instance of ambient services

```C#
    var ambientServicesBuilder = new AmbientServicesBuilder();
    await ambientServicesBuilder
            .WithNLogManager()
            .WithNet45AppEnvironment()
            .WithMefCompositionContainerAsync();

    var compositionContainer = ambientServicesBuilder.AmbientServices.CompositionContainer;
    var appBootstrapper = compositionContainer.GetExport<IAppBootstrapper>();
    await appBootstrapper.StartAsync(new AppContext());
```

### Example of initializing a local instance of ambient services

```C#
    var ambientServicesBuilder = new AmbientServicesBuilder(new AmbientServices());
    await ambientServicesBuilder
            .WithNLogManager()
            .WithNet45AppEnvironment()
            .WithMefCompositionContainerAsync();

    var localAmbientServices = ambientServicesBuilder.AmbientServices;
```

## Application manifest

The application manifest is a shared application service providing information about the application being currently executed.

* *AppId*: provides the application ID. This information could be used to identify the application within a microservices federation.
* *AppVersion*: provides the application version.

By default, there is no application manifest service provided by the framework, because this is a service which needs to be provided by the most specific application layer. However, the ``AppManifestBase`` class is provided as a convenience base for inferring the ID and the version from the main application assembly.

* Service contract: **IAppManifest**
* Instancing: **singleton (shared)**
* Mode: **single**

> Remarks: the application manifest is also an [[expando|Dynamic-expandable-objects-(expandos)#the-iexpando-interface]], so it is possible to add dynamic properties to it at runtime.

## Application lifetime management

### The application manager

Kephas provides an entry point service called `IAppManager`. Its main functionalities consist of initializing and finalizing the application.

* `InitializeAppAsync(appContext: IAppContext[, cancellationToken: CancellationToken]): Task`: called upon application startup to initialize it. The context parameter is used to pass contextual information required in the initialization process.
* `FinalizeAppAsync(appContext: IAppContext[, cancellationToken: CancellationToken]): Task`: called upon application termination to finalize it.
* `AppManifest: IAppManifest`: Property providing the application manifest. This is another way of retrieving the application manifest.

Typically, implementations of the application manager service will aggregate feature manager services (see the next paragraphs), which in turn will start initialization of different application features. A default implementation is already provided by Kephas, so there is not really needed to come up with a custom implementation.

* Service contract: **IAppManager**
* Instancing: **singleton (shared)**
* Mode: **single**
* Default implementation: **DefaultAppManager**

## Feature management

Application initializers are services used to initialize the application upon starting. They are typically called in order of their processing priority by the application bootstrapper, but the actual implementation may vary.

* Service contract: **IFeatureManager**
* Instancing: **singleton (shared)**
* Mode: **multiple**