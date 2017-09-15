Data is one of the most important parts of an application. To leverage working with it, Kephas provides an abstract data infrastructure which allows data manipulation (CRUD), validation and support for various behaviors.

## The general architecture
All data operations are performed through a _data context_. The data context is responsible for holding and managing a local cache of data and for instantiating [[commands|Data-commands]]. The commands are actually the performers of data operations, integrate data behaviors, and are tightly coupled to the data context that created them.

Data contexts are created by a _data context factory_, which is a [[shared application service|Application-services]], by providing a data store name. The factory uses configured data store information and associated services to get it and to initialize the data context.

### The _data context_

The _data context_ is the entry point in regard to data operations. Its main responsibilities are:

* _Query the data_ and retrieve the results. There are no restrictions regarding the implementation of the data querying, so it's up to the implementation to use, for example, a first or a second level cache. All the information controlling how the querying should be performed may be specified in the `queryOperationContext` parameter, which is an expando that can be customized freely.

* Create the _commands_. As explained in the following, the strategy for creating the commands will choose the most appropriate one for the calling data context.

* Provide _entity information_. This is information attached to each entity in the internal cache regarding its ID, change state, original data, and many more.

* _Attach_ and _detach_ entities. These operations add/remove entities to/from the internal cache.

Apart from these, the data context:

* _is a contextual object_: the consumers may access the [[ambient services|Application-Environment-and-Lifetime-Management#ambient-services]] and use the data context as an [[expando|Dynamic-expandable-objects-(expandos)]] object, dynamically adding and accessing values to it/from it.

* _is initializable and disposable_: implements the `IInitializable` and `IDisposable` interfaces to control its lifetime.

### The _data context factory_

Data contexts are dependent on initialization data, which typically contains at least data store connection information. Due to the fact that multiple physical data stores may be served by the same data context implementation and that by design, at one time, a data context instance may be connected to a single physical data store, there must be a factory service that creates a data context for a given connection. This is the _data context factory_ application service.

* _CreateDataContext(dataStoreName, [initializationContext]): IDataContext_: This is the only method of the factory service which creates a data context instance and initializes it.
  * _dataStoreName_: indicates the name of the data store. This identifies typically an entry in the configuration where connection information and other initialization data is provided.
  * _initializationContext_: provides contextual information for data context initialization.

> Note: The consumer of the _CreateDataContext_ method takes the full responsibility of disposing correctly the received _data context_.

### The _data commands_

The [[data commands|Data-commands]] extend the data context functionality beyond the minimalist one defined by the `IDataContext` interface. Kephas provides built-in commands for the following data operations:

* Create entity
* Delete entity
* Persist changes
* Discard changes
* Find by ID
* Find by criteria

These operations provide the basic infrastructure for data manipulation, but for some scenarios this might not be enough. For example, _update_ commands fired against all entities matching a specific criteria, calling stored procedures, or supporting all kinds of _upsert_ variations are specific cases where there is no built-in support. With Kephas, the developer is free to define as many commands as needed, tailored for specific needs and data stores of all kinds. For a step-by-step tutorial, check the [[data commands|Data-commands]] page.