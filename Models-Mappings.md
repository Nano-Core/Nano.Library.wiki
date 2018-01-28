Nano uses Entity Framework for mapping models to database tables.  
The [Data Context](Data#data-context) defines the class for managing the database session, and as explained associates models with their mappings, through the ```OnModelCreating(builder)``` method.  

The mapping implementations themselves, look as this.  
```csharp
public class MyEntityMapping : DefaultEntityMapping<MyEntity>
    where TEntity : DefaultEntity, IEntityIdentity<Guid>
{
    public override void Map(EntityTypeBuilder<MyEntity> builder)
    {
        base.Map(builder);

        // EF Mapping code.
    }
}
```
