Entity types may be secured by decorating them with the [SupportsPermission] attribute.

Example:

    /// <summary>
    /// The customer entity type.
    /// </summary>
    [SupportsPermission(typeof(IAdminPermission))]
    public interface ICustomer : ...
    {
    }
