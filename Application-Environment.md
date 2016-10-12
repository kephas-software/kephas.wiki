Applications typically need some environment around them, acting like a root for accessing services, and Kephas applications are no different. In the following we present the built-in services for initializing and accessing this environment in Kephas, so that building applications of all kinds remains flexible while being powerful.

## Ambient services

The ``AmbientServices`` class is the root container of application services. A real world application will have one single instance from which all the application services can be accessed.

* Service contract: **IAmbientServices**
* Instancing: **singleton (shared)**

> For classes not participating in composition, as well as for static context, the ambient services are accessible through ``AmbientServices.Instance`` static property. However, due to the very nature of static members, accessing this property is strongly discouraged, instead the ambient services should be injected through composition.
