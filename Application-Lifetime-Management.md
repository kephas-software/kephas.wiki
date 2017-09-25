## The application manager

Kephas provides a [[shared application service|Application-services]] functioning as an entry point for the application, called `IAppManager`. Its main functionalities consist of initializing and finalizing the application.

* `InitializeAppAsync(appContext: IAppContext[, cancellationToken: CancellationToken]): Task`: called upon application startup to initialize it. The context parameter is used to pass contextual information required in the initialization process.
* `FinalizeAppAsync(appContext: IAppContext[, cancellationToken: CancellationToken]): Task`: called upon application termination to finalize it.
* `AppManifest: IAppManifest`: Property providing the application manifest. This is another way of retrieving the application manifest.

Typically, implementations of the application manager service will aggregate [[feature manager services|Application-Lifetime-Management#Feature-management]], which in turn will start initialization of different application features. A default implementation is already provided by Kephas, so there is not really needed to come up with a custom implementation.

* Service contract: **IAppManager**
* Instancing: **singleton (shared)**
* Mode: **single**
* Default implementation: **DefaultAppManager**

## Feature management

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

With defining a feature manager the feature metadata may also be defined. This is done by annotating the feature manager service with the `[FeatureInfo]` attribute, where the feature name and the feature dependencies are declared.

```C#
    [ProcessingPriority(Priority.AboveNormal)]
    [FeatureInfo(Feature.Web, dependencies: new[] { Feature.Database })]
    public class WebHostFeatureManager : FeatureManagerBase
    {
        //...
    }
```

The order of invoking the feature managers is given by the