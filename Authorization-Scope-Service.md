## Aim and usage

The authorization scope service takes an execution context and provides the authorization scope out of it. For example, if the execution context is a messaging context, it may extract from the message to be handled the entity attached to it.

## IAuthorizationScopeService
It is the contract defined as [[shared application service|Application-Services#shared-scope-shared-or-instance-based-services]]. It provides a single method:

* `Task<object> GetAuthorizationScopeAsync(IContext context, CancellationToken cancellationToken = default)`
  * _context_: the context to inspect.
  * _return value_: An asynchronous result yielding the authorization scope.

## The authorization scope providers

## The DefaultAuthorizationScopeService

The default implementation aggregates