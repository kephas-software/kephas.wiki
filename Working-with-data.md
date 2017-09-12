Data is one of the most important parts of an application. To leverage working with it, Kephas provides an abstract data infrastructure which allows data manipulation (CRUD), validation and support for various behaviors.

## The general architecture
All data operations are performed through a _data context_. The data context is responsible for holding a local cache of data and for instantiating _commands_. The commands are actually the performers of data operations and are tightly coupled to the data context that created them.

In the following you can see a generic use of commands with a data context (pseudo-code):

```C#
    var dataContext = CreateDataContext();
    var persistChangesCommand = dataContext.CreateCommand<IPersistChangesCommand>();
    var result = await persistChangesCommand.ExecuteAsync(new PersistChangesContext(dataContext));
```

However, this kind of working with a data context does not seem very natural, like the one below:

```C#
    var dataContext = CreateDataContext();
    var result = await dataContext.PersistChangesAsync(new PersistChangesContext(dataContext));
```

In the first case, on one hand you have the freedom of defining as many commands as wanted, specific to the chosen data persistence framework, while in the second case you have simplicity. To achieve both of them, Kephas does the data manipulation through the means of commands, but also provides extension methods to get the simplicity of second example above.

## The architecture of a command
### The `IDataCommand` interface and `DataCommandBase` base class
A data command has basically only one method: `ExecuteAsync`, which takes as parameters an operation context and returns a promise (task) of a result. The base interface to be implemented by a command is `IDataCommand`, which has its generic flavor `IDataCommand<TOperationContext, TResult>`. However, to ease the definition of commands, a base class `DataCommandBase<TOperationContext, TResult>` is provided, where only the generic ExecuteAsync method should be implemented.

```C#
    public interface IDataCommand
    {
        /// <summary>
        /// Executes the data command asynchronously.
        /// </summary>
        /// <param name="operationContext">The operation context.</param>
        /// <param name="cancellationToken">The cancellation token (optional).</param>
        /// <returns>
        /// A promise of a <see cref="IDataCommandResult"/>.
        /// </returns>
        Task<IDataCommandResult> ExecuteAsync(IDataOperationContext operationContext, CancellationToken cancellationToken = default(CancellationToken));
    }

    /// <summary>
    /// Contract for data commands, with typed operationContext and result.
    /// </summary>
    /// <typeparam name="TContext">Type of the operation context.</typeparam>
    /// <typeparam name="TResult">Type of the result.</typeparam>
    public interface IDataCommand<in TOperationContext, TResult> : IDataCommand
        where TOperationContext : IDataOperationContext
        where TResult : IDataCommandResult
    {
        /// <summary>
        /// Executes the data command asynchronously.
        /// </summary>
        /// <param name="operationContext">The operation context.</param>
        /// <param name="cancellationToken">The cancellation token (optional).</param>
        /// <returns>
        /// A promise of a <see cref="IDataCommandResult"/>.
        /// </returns>
        Task<TResult> ExecuteAsync(TOperationContext operationContext, CancellationToken cancellationToken = default(CancellationToken));
    }
```

### Steps in implementing a data context command

#### Define the command application service contract

The data context uses composition to get an instance of the command to use, so the commands will provide an application service contract and one or more service implementations.
Multiple command implementations may be provided targeting specific data context implementations (different data context implementations may be provided for relational databases, NoSQL databases, or graph databases), so that the targeted data context finds the appropriate command to use. For example, a `MongoDBFindOneCommand` will indicate that it targets a `MongoDBDataContext`.

> Note: The data context uses composition to get an instance of the command to use, and each request must create a new command instance, otherwise unexpected behavior may occur. Therefore it is strongly discouraged to mark the application service contracts as _shared_.

> Note: Also in this step the specific operation context type (where the input parameters will be provided) and the specific expected result type will be defined, if the command requires it. They must specialize the `IDataOperationContext` and `IDataCommandResult` respectively.

```C#
    /// <summary>
    /// Contract for find commands retrieving one entity based on a predicate.
    /// </summary>
    [AppServiceContract(AllowMultiple = true, 
                        MetadataAttributes = new[] { typeof(DataContextTypeAttribute) })]
    public interface IFindOneCommand : IDataCommand<IFindOneContext, IFindResult>
    {
        // AllowMultiple = true indicate that multiple implementations may be provided.
        // DataContextTypeAttribute as metadata attribute indicate that
        // the implementations may specify a target data context type.
    }

    /// <summary>
    /// Interface for data operation contexts of the <see cref="IFindOneCommand"/>.
    /// </summary>
    public interface IFindOneContext : IDataOperationContext
    {
        /// <summary>
        /// Gets the criteria of the entity to find.
        /// </summary>
        Expression Criteria { get; }

        /// <summary>
        /// Gets the type of the entity.
        /// </summary>
        Type EntityType { get; }

        /// <summary>
        /// Gets a value indicating whether to throw an exception if an entity is not found.
        /// </summary>
        bool ThrowIfNotFound { get; }
    }

    /// <summary>
    /// Generic interface for data operation contexts of the <see cref="IFindOneCommand"/>.
    /// </summary>
    /// <typeparam name="TEntity">Type of the entity.</typeparam>
    public interface IFindOneContext<TEntity> : IFindOneContext
    {
        /// <summary>
        /// Gets the criteria of the entity to find.
        /// </summary>
        /// <remarks>
        /// Overrides the untyped expression from the base interface
        /// to provide LINQ-support.
        /// </remarks>
        new Expression<Func<TEntity, bool>> Criteria { get; }
    }

```

#### Provide data context specific implementation of the command

After the service contract was defined, the service implementing it is created. For convenience, the base class `DataCommandBase<TOperationContext, TResult>` may be used.

> Important: Do not forget to annotate the command service with the targeted data context type. The match is not exact, but done on a compatibility basis. This means that if a data context instantiating a command may find multiple being compatible with it (target compatible types, like the base type `DataContextBase`). The current strategy will choose the command targeting the most specific data context.

```C#
    /// <summary>
    /// Base class for find commands retrieving one result.
    /// </summary>
    [DataContextType(typeof(DataContextBase))]
    public class FindOneCommand : DataCommandBase<IFindOneContext, IFindResult>, IFindOneCommand
    {
        //...
    }

    // The command below targets a very specific data context, the MongoDataContext, while the one above should work for all specializing the `DataContextBase`.

    /// <summary>
    /// Command for persisting changes for <see cref="MongoDataContext"/>.
    /// </summary>
    [DataContextType(typeof(MongoDataContext))]
    public class MongoPersistChangesCommand : PersistChangesCommand
    {
        //...
    }

```

### Example of a custom find command

First of all we will define the command itself, then an extension method for the data context to make the use of the command easier.

```C#
    /// <summary>
    /// Custom implementation of a find command.
    /// </summary>
    /// <typeparam name="T">The entity type.</typeparam>
    public abstract class MyFindCommand<T> : DataCommandBase<IFindContext, IFindResult<T>>
        where T : class
    {
        /// <summary>
        /// Executes the data command asynchronously.
        /// </summary>
        /// <param name="operationContext">The operation context.</param>
        /// <param name="cancellationToken">(Optional) the cancellation token.</param>
        /// <returns>
        /// A promise of a <see cref="IDataCommandResult"/>.
        /// </returns>
        public override async Task<IFindResult<T>> ExecuteAsync(IFindContext operationContext, CancellationToken cancellationToken = default(CancellationToken))
        {
            var dataContext = operationContext.DataContext;
            var entities = await dataContext.Query<T>().Where(e => ((IIdentifiable)e).Id == operationContext.Id)
                                .ToListAsync(cancellationToken: cancellationToken)
                                .PreserveThreadContext();
            if (entities.Count > 1)
            {
                throw new AmbiguousMatchDataException($"Multiple entities found for Id = {operationContext.Id}."));
            }

            Exception exception = null;
            if (entities.Count == 0)
            {
                exception = new NotFoundDataException($"Entity wit Id = {operationContext.Id} not found."));
                if (operationContext.ThrowIfNotFound)
                {
                    throw exception;
                }
            }

            var result = new FindResult<T>(entities.Count == 0 ? default(T) : (T)entities[0], exception: exception);
            return result;
        }
    }

    //...

    public static class DataContextExtensions
    {
        //...

        /// <summary>
        /// Searches for the entity with the provided ID and returns it asynchronously.
        /// </summary>
        /// <typeparam name="T">The type of the entity.</typeparam>
        /// <param name="dataContext">The data context.</param>
        /// <param name="findContext">Context for the find operation.</param>
        /// <param name="cancellationToken">The cancellation token (optional).</param>
        /// <returns>
        /// A promise of the found entity.
        /// </returns>
        public static async Task<T> MyFindAsync<T>(
            this IDataContext dataContext,
            IFindContext findContext,
            CancellationToken cancellationToken = default(CancellationToken))
            where T : class
        {
            Contract.Requires(dataContext != null);

            var findCommand = dataContext.CreateCommand<MyFindCommand<T>>();
            var result = await findCommand.ExecuteAsync(findContext, cancellationToken).PreserveThreadContext();
            return result.Entity;
        }
    }
```

Now we can use the defined command as if it was a method of the data context:

```C#
    var entity = await dataContext.MyFindAsync<MyClass>(new FindContext<MyClass>(123)).PreserveThreadContext();
```

## Built-in command contracts

### Find command

### CreateEntity command

### PersistChanges command

## Base implementations for the data infrastructure
What we discussed so far was only a framework for the data infrastructure. Kephas provides also base implementations for data contexts and most used commands.

### `DataContextBase`
This class provides a base implementation for a _data context_.

### `FindCommandBase`
This class provides a base implementation for a _find command_.

