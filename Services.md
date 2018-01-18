Services act as repositories within an application.  

The ```IService``` interface contains methods for getting, querying, adding, updating and deleting models in the application. The ```BaseService<TContext>``` implements the interface, and ensures data is stored and retrieved through the data context defined by the generic class parameter and injected into the constructor when resolved at runtime.  

The ```DefaultService``` derives from ```BaseService<DefaultDbContext>```. and the ```DefaultDbContext``` contains overridden methods for saving changes, featuring eventing by annotation and custom extensions for entity framework.  

The services acts as repositories and follow the ```UnitOfWork``` pattern.  

### Service Dependencies
The  

### Service Operations
The ```BaseService<TContext>``` implementation contains the following methods:

        Task<TEntity> Get<TEntity>(object key, CancellationToken cancellationToken = default)
            where TEntity : class, IEntity;

        Task<IEnumerable<TEntity>> Get<TEntity>(object[] keys, CancellationToken cancellationToken = default)
            where TEntity : class, IEntity;

        Task<IEnumerable<TEntity>> GetAll<TEntity>(Query query, CancellationToken cancellationToken = default)
            where TEntity : class, IEntity;

        Task<IEnumerable<TEntity>> GetMany<TEntity, TCriteria>(Query<TCriteria> query, CancellationToken cancellationToken = default)
            where TEntity : class, IEntity
            where TCriteria : class, IQueryCriteria, new();

        Task<IEnumerable<TEntity>> GetMany<TEntity>(Expression<Func<TEntity, bool>> expression, CancellationToken cancellationToken = default)
            where TEntity : class, IEntity;

        Task<TEntity> Add<TEntity>(TEntity entity, CancellationToken cancellationToken = default)
            where TEntity : class, IEntityCreatable;

        Task AddMany<TEntity>(IEnumerable<TEntity> entities, CancellationToken cancellationToken = default)
            where TEntity : class, IEntityCreatable;

        Task Update<TEntity>(TEntity entity, CancellationToken cancellationToken = default)
            where TEntity : class, IEntityUpdatable;

        Task UpdateMany<TEntity>(IEnumerable<TEntity> entities, CancellationToken cancellationToken = default)
            where TEntity : class, IEntityUpdatable;

        Task AddOrUpdate<TEntity>(TEntity entity, CancellationToken cancellationToken = default)
            where TEntity : class, IEntityCreatable, IEntityUpdatable;

        Task Delete<TEntity>(TEntity entity, CancellationToken cancellationToken = default)
            where TEntity : class, IEntityDeletable;

        Task DeleteMany<TEntity>(IEnumerable<TEntity> entities, CancellationToken cancellationToken = default)
            where TEntity : class, IEntityDeletable;

 