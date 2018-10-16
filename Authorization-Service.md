## Aim and usage

The authorization service is used to ensure that a certain context has the required authorization.

## IAuthorizationService

This is a shared application service contract providing a single method:

* `AuthorizeAsync(authContext: IAuthorizationContext, cancellationToken: CancellationToken = default): Task<bool>`

## IAuthorizationContext

An authorization context contains:
* _Identity_ (inherited from the base `IContext`): the identity requesting authorization.
* _RequiredPermissions_/_RequiredPermissionTypes_: the list of permissions to check.
* _Scope_ (optional): a scope object for which the required permissions apply.
* _ThrowOnFailure_ (default `true`): A boolean value indicating whether to throw on authorization failure. If <c>false</c> is indicated, the authorization check will return <c>false</c> upon failure, otherwise an exception will occur.