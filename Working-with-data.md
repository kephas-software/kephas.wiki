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
A data command must implement the generic `IDataCommand<>`.

```C#
    public interface IDataCommand
    {
        /// <summary>
        /// Executes the data command asynchronously.
        /// </summary>
        /// <param name="operationContext">The operation context.</param>
        /// <param name="cancellationToken">(Optional) the cancellation token.</param>
        /// <returns>
        /// A promise of a <see cref="IDataCommandResult"/>.
        /// </returns>
        Task<IDataCommandResult> ExecuteAsync(IDataOperationContext operationContext, CancellationToken cancellationToken = default(CancellationToken));
    }

    /// <summary>
    /// Contract for data commands, with typed operationContext and result.
    /// </summary>
    /// <typeparam name="TContext">Type of the operationContext.</typeparam>
    /// <typeparam name="TResult">Type of the result.</typeparam>
    public interface IDataCommand<in TOperationContext, TResult> : IDataCommand
        where TOperationContext : IDataOperationContext
        where TResult : IDataCommandResult
    {
        /// <summary>
        /// Executes the data command asynchronously.
        /// </summary>
        /// <param name="operationContext">The operation context.</param>
        /// <param name="cancellationToken">(Optional) the cancellation token.</param>
        /// <returns>
        /// A promise of a <see cref="IDataCommandResult"/>.
        /// </returns>
        Task<TResult> ExecuteAsync(TOperationContext operationContext, CancellationToken cancellationToken = default(CancellationToken));
    }
```