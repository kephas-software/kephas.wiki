## Aim and usage

The authorization service is used to ensure that a certain context has the required authorization.

## IAuthorizationService

This is a shared application service contract providing a single method:

* `AuthorizeAsync(authContext: IAuthorizationContext, cancellationToken: CancellationToken = default): Task<bool>`