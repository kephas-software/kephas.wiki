## The application manager

Kephas provides a [[shared application service|Application-services]] considered the application's entry point, called `IAppManager`. Its main functionalities consist of initializing and finalizing the application.

* `InitializeAppAsync(appContext: IAppContext, [cancellationToken: CancellationToken]): Task`: called upon application startup to initialize it. The context parameter is used to pass contextual information required in the initialization process.
* `FinalizeAppAsync(appContext: IAppContext, [cancellationToken: CancellationToken]): Task`: called upon application termination to finalize it.
* `AppManifest: IAppManifest`: Property providing the application manifest. This is another way of retrieving the application manifest.

Typically, implementations of the application manager service will aggregate [[feature manager services|Application-Lifetime-Management#Feature-management]], which in turn will start initialization of different application features. A default implementation is already provided by Kephas, so there is not really needed to come up with a custom implementation.

* Service contract: **IAppManager**
* Instancing: **singleton (shared)**
* Mode: **single**
* Default implementation: **DefaultAppManager**

## Feature management

_Features_ are functional characteristics of the application, autonomous but usually interconnected. A feature declares:
* a unique name used for identification.
* a version (optional). If not provided, version 0.0.0.0 is considered.
* a list of dependencies (optional), which are other features required by the declaring feature to work properly.

Example of features could be _database_ or _web server_.

### Feature managers

Feature managers are [[shared application services|Application-services]] used to initialize particular features during the application startup or to finalize them during the application finalization.

* Service contract: **IFeatureManager**
* Instancing: **singleton (shared)**
* Mode: **multiple**
* Metadata attributes: **[FeatureInfo]**

A feature manager provides the following members:
* `InitializeAsync(appContext: IAppContext, [cancellationToken: CancellationToken]): Task`: Performs initialization tasks within the application feature boundary.
* `FinalizeAsync(appContext: IAppContext, [cancellationToken: CancellationToken]): Task`: Performs finalization tasks within the application feature boundary.

> By convention, feature managers class names end with `FeatureManager`.

> For convenience, Kephas provides the base class `FeatureManagerBase` for feature managers.

### Feature metadata

With defining a feature manager the feature metadata may also be defined. This is done by annotating the feature manager service with the `[FeatureInfo]` attribute, where the feature _name_ and the feature _dependencies_ are declared.

```C#
    [ProcessingPriority(Priority.AboveNormal)]
    [FeatureInfo("Web", dependencies: new[] { "Database" })]
    public class WebHostFeatureManager : FeatureManagerBase
    {
        // This feature is called "Web" and it depends on the "Database" feature.
        //...
    }
```

If no `[FeatureInfo]` attribute is declared:
* the feature name is considered to be the name of the service class without the _FeatureManager_ or _Manager_ ending.
* the feature has no dependencies.

### Feature manager invocation order

As expected, the feature managers are invoked in their dependency order, however combined with the [[priority order|Application-Services#processing-priority]]. This means that the following rules are applied in this very order:

* if feature A depends on feature B, the feature manager for B is called before the one for A during initialization, and the one for A before the one for B during finalization.
* if no dependency between A and B can be inferred, neither direct nor indirect, then the defined [[priority order|Application-Services#processing-priority]] will provide the invocation order.

## Application and feature life cycle behaviors

### `IAppLifecycleBehavior`
...

### `IFeatureLifecycleBehavior`
...