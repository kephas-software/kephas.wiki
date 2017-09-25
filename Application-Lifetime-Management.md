## The application manager

Kephas provides an entry point service for the application called `IAppManager`. Its main functionalities consist of initializing and finalizing the application.

* `InitializeAppAsync(appContext: IAppContext[, cancellationToken: CancellationToken]): Task`: called upon application startup to initialize it. The context parameter is used to pass contextual information required in the initialization process.
* `FinalizeAppAsync(appContext: IAppContext[, cancellationToken: CancellationToken]): Task`: called upon application termination to finalize it.
* `AppManifest: IAppManifest`: Property providing the application manifest. This is another way of retrieving the application manifest.

Typically, implementations of the application manager service will aggregate [[feature manager services|Application-Lifetime-Management#Feature-management]], which in turn will start initialization of different application features. A default implementation is already provided by Kephas, so there is not really needed to come up with a custom implementation.

* Service contract: **IAppManager**
* Instancing: **singleton (shared)**
* Mode: **single**
* Default implementation: **DefaultAppManager**

## Feature management

Application initializers are services used to initialize the application upon starting. They are typically called in order of their processing priority by the application bootstrapper, but the actual implementation may vary.

* Service contract: **IFeatureManager**
* Instancing: **singleton (shared)**
* Mode: **multiple**