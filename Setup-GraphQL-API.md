# Set up initial database connection
First there are three NuGet packages that need to be installed. This can be done via `Tools` > `NuGet Package Manager` > `Manage NuGet Packages For Solution...`. The package that need to be installed are:
- Microsoft.EntityFrameworkCore
- Microsoft.EntityFrameworkCore.Tools (This is to perform migrations)
- Microsoft.EntityFrameworkCore.\<database> (Here you need to pick the database your project is going to use)
- HotChocolate.AspNetCore
- HotChocolate.Data.EntityFramework
- HotChocolate.Types.Analyzers (Allows for the Query- and MutationType DataAnnotations, so they don't have to be defined in the Program.cs)

Add the connection string to `appsettings.json`. This should look something like this:
```
{
    "DBConnectionString": "Server=localhost;Database={Database name};User Id={user name};Password={password};TrustServerCertificate=true;",
    "Logging": 
    ...
}
```

<br>

Then create the class `AppDbContext`, which inherits from the `DbContext` class. This will look as follows:
```C#
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options)
    {
            
    }
}
```

<br>

Make sure that `AppDbContext` can get the connection string. This is done in `Program.cs`, using the following statement:
```C#
builder.Services.AddDbContext<AppDbContext>(optionsBuilder =>
{
    optionsBuilder.UseSqlServer(builder.Configuration["DBConnectionString"]!);
});
```

Furthermore, make sure that the `Program.cs` creates a GraphQL server, rather than a REST one
```C#
builder.Services
    .AddGraphQLServer()
    .AddGraphQLMoviesAPITypes()
    .AddAuthorization();

AND

app.MapGraphQL();
```

<br>

# Creating Entities (Models)
In order to create an entity, create a new `class` in the folder you intend to store your entities. Then decorate the class with properties. Visual Studio can generate templates for this by typing `prop` and then hitting tab. The entity should end up looking something like this:

```C#
public sealed class Director
{
    [Key]
    public int Id { get; set; }
    public string Firstname { get; set; }
    public string Surname { get; set; }
}
```

Should this entity have a relationship with another entity, see `Eager loading.md`.

<br>

## Add Entity to DbContext
In order for Entity Framework to create the table for, and work with the table belonging to the entity you created. It needs to be added to the `AppDbContext`. This can be done by placing the following under the constructor:
```C#
public DbSet<Entity> 'Plural of entity' { get; set; }
```

`AppDbContext` should end up looking something as follows:
```C#
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options)
    {
            
    }

    public DbSet<Director> Director { get; set; }
}
```

<br>

# Create migration file and apply it to the database
To create a migration file, simply run the following command in a terminal: `dotnet-ef migrations add <migration name>`

Should you get an error about the command not being recognized or executed. You might need to install it further by running the following command: `dotnet tool install --global dotnet-ef --version 9.*`. Do take care to replace the version number with the version number of .NET you're running.

Once the migration file has been created, apply it to the databse by running the command: `dotnet-ef database update`.

<br>

# Request and Response models
In order to hide our EF Model from the users of our API, it is useful to create a different class as user input or as return value. Furthermore, Data Annotations can be used on Request models for easier, but not automatic validation. These files are just classes, that get populated with properties, though they should adhere to a specific naming convention. 

For request models, use the naming convention: `AddEntityInput`.
```C#
public class AddDirectorInput
{
    [RegularExpression(@"^[a-zA-Z]+$", ErrorMessage = "Firstname can only contain letters.")]
    [StringLength(20, MinimumLength = 2)]
    public string Firstname { get; set; }

    [RegularExpression(@"^[a-zA-Z]+$", ErrorMessage = "Surname can only contain letters.")] 
    [StringLength(20, MinimumLength = 2)]
    public string Surname { get; set; }
}
```

For response models, use the naming convention: `EntityType`.
```C#
public class DirectorType
{
    public int Id { get; set; }
    public string Firstname { get; set; }
    public string Surname { get; set; }

    public List<MovieType> Movies { get; set; }
}
```

<br>

# Queries
Getting data from a GraphQL API is done via queries. The GetDirectorsByIdAsync function is particularly important here, as it demonstrates how to map the Database Entity to a ReturnType.
```C#
[QueryType]
public static class DirectorQueries
{
    public static async Task<List<Director>> GetDirectorsAsync(
        AppDbContext databaseContext,
        ISelection selection)   // Ensures only the desired properties are fetched from the database
    {
        return await databaseContext.Director.Select(selection).ToListAsync();
    }

    public static async Task<DirectorType> GetDirectorByIdAsync(
        int id,
        AppDbContext databaseContext,
        ISelection selection)
    {
        //return await databaseContext.Director.Include(d => d.Movies).Select(selection).FirstOrDefaultAsync(d => d.Id == id); // Include needs to be before the Select
        // Include needs to be before the Select
        // Eager Loading doesn't work well with Select

        Director director = await databaseContext.Director.Include(d => d.Movies).SingleOrDefaultAsync(d => d.Id == id);

        DirectorType directorType = new DirectorType()
        {
            Id = director.Id,
            Firstname = director.Firstname,
            Surname = director.Surname,
            Movies = director.Movies.Select(m => new Movies.MovieType()
            {
                Id = m.Id,
                Title = m.Title,
                Actors = m.MovieActors.Select(ma => new Actors.ActorType()
                {
                    Id = ma.Actor.Id,
                    Firstname = ma.Actor.Firstname,
                    Surname = ma.Actor.Surname
                }).ToList()
            }).ToList()
        };

        return directorType;
    }

    // Fetched all data from the database, for use with internal functions such as mutations
    internal static async Task<Director> GetDirectorByIdAsync(
        int id,
        AppDbContext databaseContext)
    {
        return await databaseContext.Director.FirstOrDefaultAsync(d => d.Id == id);
    }
}
```

<br>

# Mutations
Adding or updating data is done via mutations. The AddDirectorAsync function demonstrates a very simple implementation of user input validation, using the DataAnnotation on the AddDirectorInput
```C#
[MutationType]
public static class DirectorMutations
{
    [Authorize]     // DataAnnotation needs to be added the the functions, not the class.
                    // Adding it to the class will cause other mutations to also require authorization, like logging in and registering.
                    // Though it might be desirable to use the DataAnnotation [AllowAnonymous] for those
    public static async Task<Director> AddDirectorAsync(
        AddDirectorInput director,
        AppDbContext databaseContext,
        CancellationToken cancellationToken)
    {
        var validationResults = new List<ValidationResult>();
        var validationContext = new ValidationContext(director);
        bool isValid = Validator.TryValidateObject(director, validationContext, validationResults, true);

        if (!isValid)
        {
            var errMessage = validationResults.First().ErrorMessage;
            throw new GraphQLException(errMessage);
        }

        Director payload = new Director
        {
            Firstname = director.Firstname,
            Surname = director.Surname
        };

        databaseContext.Director.Add(payload);
        await databaseContext.SaveChangesAsync(cancellationToken);

        return payload;
    }

    [Authorize]
    public static async Task<Director> UpdateDirector(
        int id,
        UpdateDirectorInput director,
        AppDbContext databaseContext,
        CancellationToken cancellationToken)
    {
        Director directorToUpdate = await DirectorQueries.GetDirectorByIdAsync(id, databaseContext);

        if (directorToUpdate != null)
        {
            if (!string.IsNullOrEmpty(director.Surname)) directorToUpdate.Surname = director.Surname;

            if (!string.IsNullOrEmpty(director.Firstname)) directorToUpdate.Firstname = director.Firstname;

            databaseContext.Director.Update(directorToUpdate);
            await databaseContext.SaveChangesAsync(cancellationToken);

            return directorToUpdate;
        }
        return null;
    }

    [Authorize]
    public static async Task<bool> DeleteDirector(
        int id,
        AppDbContext databaseContext,
        CancellationToken cancellationToken)
    {
        Director directorToRemove = await DirectorQueries.GetDirectorByIdAsync(id, databaseContext);

        if(directorToRemove != null)
        {
            databaseContext.Director.Remove(directorToRemove);
            await databaseContext.SaveChangesAsync(cancellationToken);
            return true;
        }

        return false;
    }
}
```

<br>

# Using the API
The api is accessible by replacing the `/swagger` endpoint with `/graphql`.


## Queries 
Get all directors
```
query {
    directors{
        firstname
        surname
    }
}
```

Get director by ID
```
query{
  director(id: 2){
    firstname
    surname
  }
}
```

# Mutations
Post new director
```
mutation{
  addDirector(director: {
    firstname: "Francis"
    surname: "Coppola"
  })
  // Renders the result
  {
    id
    firstname
    surname
  }
}
```