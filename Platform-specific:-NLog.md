## NLog implementation of the logging infrastructure

The implementation complexity is hidden under the _Tnsa.Foundation.Logging.NLog_ namespace.

## The NLogManager

This builder class is used to adapt the NLog manager and expose the implemented _ILogManager_ interface to the ambient services.

* Service contract: *ILogManager*
* Instancing: *singleton*
* Mode: *single*

> Remarks: this class is normally not used as such, but through the `AmbientServicesBuilder`'s extension methods (see below).

## The NLogAmbientServicesBuilderExtensions

This static class provides convenience methods for initializing the logging infrastructure in the [[ambient services|Application-Environment-and-Bootstrapping#ambient-services]].

### Example

<pre><code class="JavaScript">
    var ambientServicesBuilder = new AmbientServicesBuilder().WithNLogManager();
    var myClassLogger = ambientServicesBuilder.AmbientServices.LogManager.GetLogger<MyClass>();
</code></pre>