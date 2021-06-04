## Adding Entities Using EF Migrations

1. Add the new entity (ex Object) as a public class to the `sf_stats.Domain.Entities` namespace
2. Create the parallel Dto in the `sf_stats.Domain.Dtos` namespace (ex ObjectDto)
3. Create an `EntityConfiguration` class that extends `IEntityTypeConfiguration<T>` where T = new entity (ex `ObjectEntityConfiguration : IEntityTypeConfiguration<Object>`)
4. Define the table characteristics for each class property
5. Initialize the `EntityConfiguration` in `sf_stats.DataAccess.MSSql.Context SFStatDbContext.cs` (ex `ApplyConfiguration(new ObjectEntityConfiguration())`
6. Create a `DbSet<T>` property for the new entity (ex `public DbSet<Object> Objects {get; set;}`
7. Open the package manager console and change the default project to `sf_stats.DataAccess.MSSql`
8. Run `Add-Migration` (you can pass in a name after the command or pass nothing and you'll be prompted to enter a name). This will add a new migration class to the `Migrations` folder of the `sf_stats.DataAccess.MSSql` project.
9. Run `Update-Database` to add the update the database based on the created migration file


## Updating the Database to a specific Migration
1. `Update-Database -Migration: <full name of migration>`


## Removing a Migration
1. Run `Remove-Migration` this will remove the most recent migration available