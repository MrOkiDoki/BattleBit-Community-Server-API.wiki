## Getting started

In this example, we want to connect to a database to store player stats and ban certain weapons. We will use EntityFramework for this with a MySQL database. You will need to already have database for this.

**The full code for this example can be found [here](https://github.com/Julgers/Database-connection-example).**

To install our dependencies, run the following commands:

```bash
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
```

```bash
dotnet add package Microsoft.EntityFrameworkCore.Design
```

```bash
dotnet add package Pomelo.EntityFrameworkCore.MySql
```

## Models

Then, we need to create our models. We will create a model for our player and a model for our weapon bans.

`Models/ServerPlayer.cs`:

```csharp
using System.ComponentModel.DataAnnotations.Schema;
using BattleBitAPI.Common;
using Microsoft.EntityFrameworkCore;

namespace CommunityServerAPI.Models;

[PrimaryKey(nameof(steamId))] // Defines the primary key
public class ServerPlayer
{
    // Remove auto increment etc.
    [DatabaseGenerated(DatabaseGeneratedOption.None)]
    public ulong steamId { get; set; }
    
    public PlayerStats stats { get; set; }
}
```

`Models/BannedWeapon.cs`:

```csharp
using Microsoft.EntityFrameworkCore;

namespace CommunityServerAPI.Models;

[PrimaryKey(nameof(Name))]
public class BannedWeapon
{
    public string Name { get; set; }
}
```

Now, we want to create our database context. This is the class that will handle the connection to the database and the queries.

`Models/DatabaseContext.cs`:

```csharp
using BattleBitAPI.Common;
using Microsoft.EntityFrameworkCore;

namespace CommunityServerAPI.Models;

/*
 *  In inplementations of DbContext we define all entities that we want to have included in the database.
 *  These will be converted into tables. We can also do additional configuration that we didn't put in the entity classes (models) yet.
 */
public class DatabaseContext : DbContext
{
    // These are your database tables
    public DbSet<ServerPlayer> Player { get; set; }
    public DbSet<BannedWeapon> BannedWeapons { get; set; }

    // Oki made a nice conversion to serialise to byte array for us, and create a new playerstats object out of a byte array.
    // Here we tell EF that it has to convert the "stats" property to byte array whenever storing it inside the DB, and to
    // make a new playerstats object using the blob from the DB whenever pulling it from the DB.
    // If EF didn't do this for us, we would have to manually serialize to byte[] every time we write to DB
    // and manually create a new PlayerStats from the byte array in the DB every time we pull from the db.
    // Storing the full struct in DB instead of a blob is not at all convenient or necessary for our use case.
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder
            .Entity<ServerPlayer>()
            .Property(p => p.stats)
            .HasConversion(
                s => s.SerializeToByteArray(),
                s => new PlayerStats(s));
    }
    
    // Do not store your connection string in your code like here. Use environment variables etc. instead.
    // Never commit secrets (like your db connection string) to version control, like git. Especially in public repositories.
    // This is here just because it's an example and it's a local testing database that we do not care about.
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        const string dbConnectionString = "server=localhost;port=3306;database=commapi;user=root;password=";
        optionsBuilder.UseMySql(dbConnectionString, ServerVersion.AutoDetect(dbConnectionString));
    }
}
```

## Repositories

To access our database, we will create repositories. These will handle the queries to the database. We will create a repository for our player and a repository for our banned weapons.

`Repositories/IRepository.cs`:

```csharp
namespace CommunityServerAPI.Repositories;

/*
 * This repository interface serves as an abstraction of repository objects in some storage system.
 * This way, the application can use a set of model instances without having to be aware of the storage implementation.
 * This allows for a nice separation of concerns and you can change storage systems
 * easily without having to change the main application logic, by just changing IRepository implementations.
 */
public interface IRepository<T, TKey> where T : class
{
    public Task CreateAsync(T item);
    public Task DeleteAsync(T item);
    public Task UpdateAsync(T item);
    public Task<bool> ExistsAsync(TKey key);
    public Task<T?> FindAsync(TKey key);
}
```

`Repositories/PlayerRepository.cs`:

```csharp
using CommunityServerAPI.Models;
using Microsoft.EntityFrameworkCore;

namespace CommunityServerAPI.Repositories;

public class PlayerRepository : IRepository<ServerPlayer, ulong>, IAsyncDisposable
{
    private readonly DatabaseContext _context;
    
    public PlayerRepository()
    {
        _context = new DatabaseContext();
    }
    
    public async Task CreateAsync(ServerPlayer player)
    {
        _context.Player.Add(player);
        await _context.SaveChangesAsync();
    }
    
    public async Task DeleteAsync(ServerPlayer player)
    {
        _context.Player.Remove(player);
        await _context.SaveChangesAsync();
    }
    
    public async Task UpdateAsync(ServerPlayer player)
    {
        _context.Player.Update(player);
        await _context.SaveChangesAsync();
    }
    
    public async Task<bool> ExistsAsync(ulong steamId)
        => await _context.Player.AnyAsync(p => p.steamId == steamId);

    public async Task<ServerPlayer?> FindAsync(ulong steamId)
    {
        return await _context.Player.FirstOrDefaultAsync(p => p.steamId == steamId);
    }
    
    /*
     * DbContext instances are meant to be used for only ONE SQL transaction. We do that transaction and then have to dispose it.
     * With this function and being an IDisposable, we dispose the DatabaseContext when we dispose the repository.
     * Otherwise, we would have to dispose the context in the actual application logic, which would make our abstraction a lot more leaky.
     * Now we just dispose the repository in the application logic. This gives away less storage implementation details.
     * We use DisposeAsync() and implement an IAsyncDisposable because we have to await if the transactions are finished before disposing.
     */
    public async ValueTask DisposeAsync()
    {
        // Makes it harder to misuse the repository class.
        if (_context.Database.CurrentTransaction != null)
            throw new Exception("Disposing DatabaseContext while still in use!");
        
        await _context.DisposeAsync();
        GC.SuppressFinalize(this);
        await Task.CompletedTask;
    }
}
```

`Repositories/BannedWeaponRepository.cs`:

```csharp
using CommunityServerAPI.Models;
using Microsoft.EntityFrameworkCore;

namespace CommunityServerAPI.Repositories;

public class BannedWeaponRepository : IRepository<BannedWeapon, string>, IAsyncDisposable
{
    private readonly DatabaseContext _context;
    
    public BannedWeaponRepository()
    {
        _context = new DatabaseContext();
    }

    public async Task CreateAsync(BannedWeapon weapon)
    {
        _context.BannedWeapons.Add(weapon);
        await _context.SaveChangesAsync();
    }
    
    public async Task DeleteAsync(BannedWeapon weapon)
    {
        _context.BannedWeapons.Remove(weapon);
        await _context.SaveChangesAsync();
    }
    
    public async Task UpdateAsync(BannedWeapon weapon)
    {
        _context.BannedWeapons.Update(weapon);
        await _context.SaveChangesAsync();
    }

    public async Task<bool> ExistsAsync(string weaponName)
        => await _context.BannedWeapons.AnyAsync(w => w.Name == weaponName);

    public async Task<BannedWeapon?> FindAsync(string weaponName)
        => await _context.BannedWeapons.FirstOrDefaultAsync(w => w.Name == weaponName);
    

    /*
     * DbContext instances are meant to be used for only ONE SQL transaction. We do that transaction and then have to dispose it.
     * With this function and being an IDisposable, we dispose the DatabaseContext when we dispose the repository.
     * Otherwise, we would have to dispose the context in the actual application logic, which would make our abstraction a lot more leaky.
     * Now we just dispose the repository in the application logic. This gives away less storage implementation details.
     * We use DisposeAsync() and implement an IAsyncDisposable because we have to await if the transactions are finished before disposing.
     */
    public async ValueTask DisposeAsync()
    {
        // Makes it harder to misuse the repository class.
        if (_context.Database.CurrentTransaction != null)
            throw new Exception("Disposing DatabaseContext while still in use!");
        
        await _context.DisposeAsync();
        GC.SuppressFinalize(this);
        await Task.CompletedTask;
    }
}
```

## Main application logic

It's finally time to create our main application logic. We register several callback for events like `OnGetPlayerStats` and `OnPlayerJoin`. We also register a command handler for the `!banweapon` and `!unbanweapon` commands.

`Program.cs`:

```csharp
﻿using BattleBitAPI;
using BattleBitAPI.Common;
using BattleBitAPI.Server;
using CommunityServerAPI.Models;
using CommunityServerAPI.Repositories;
using Microsoft.EntityFrameworkCore;

class Program
{
    static void Main(string[] args)
    {
        var listener = new ServerListener<MyPlayer, MyGameServer>();
        
        // Auto apply any pending migrations on startup.
        using (var context = new DatabaseContext())
        {
            context.Database.Migrate();
        }
        
        listener.Start(29294);

        Thread.Sleep(-1);
    }
}

class MyPlayer : Player<MyPlayer>
{
}

class MyGameServer : GameServer<MyPlayer>
{

    public override async Task OnConnected()
    {
        Console.WriteLine($"Gameserver connected! {this.GameIP}:{this.GamePort}");
    }

    public override async Task<bool> OnPlayerTypedMessage(MyPlayer author, ChatChannel channel, string message)
    {
        // Here we make commands like "!banweapon M4A1" etc. to ban and unban weapons.
        // These commands use our repository to put and remove them from the database.
        // returning true means putting the message in chat, false for not putting it in chat.

        if (author.SteamID != 76561198173566107 || !message.StartsWith("!")) return true; // Whatever checks you want to do.

        var words = message.Split(" ");

        // `Using` makes sure it gets disposed correctly (when the variable falls out of scope).
        // We need to await it to make sure everything is finished before disposing.
        await using var bannedWeapons = new BannedWeaponRepository();
        
        switch (words[0])
        {
            case "!banweapon":
                if (!await bannedWeapons.ExistsAsync(words[1]))
                {
                    await bannedWeapons.CreateAsync(new BannedWeapon { Name = words[1] });
                }
                break;

            case "!unbanweapon":
                if (await bannedWeapons.ExistsAsync(words[1]))
                {
                    await bannedWeapons.DeleteAsync(new BannedWeapon { Name = words[1] });
                }

                break;
        }

        return false;
    }
    
    public override async Task OnSavePlayerStats(ulong steamId, PlayerStats stats)
    {
        var player = new ServerPlayer { steamId = steamId, stats = stats };
        // Check if there's already an entry in the DB, if so, update it, otherwise, create one.
        
        // `Using` makes sure it gets disposed correctly (when the variable falls out of scope).
        // We need to await it to make sure everything is finished before disposing.
        await using var players = new PlayerRepository();
        
        if (await players.ExistsAsync(steamId))
        {
            await players.UpdateAsync(player);
        }
        else
        {
            await players.CreateAsync(player);
        }
        
    }
    
    public override async Task<PlayerStats> OnGetPlayerStats(ulong steamId, PlayerStats officialStats)
        // Here we try to get the player out of the database. Return a new PlayersStats() if null, otherwise
        // we will put player in a variable and return its stats.
    {
        // `Using` makes sure it gets disposed correctly (when the variable falls out of scope).
        // We need to await it to make sure everything is finished before disposing.
        await using var players = new PlayerRepository();
        
        return await players.FindAsync(steamId) switch
        {
            null => new PlayerStats(),
            var player => player.stats
        };
    }
    
    public override async Task<OnPlayerSpawnArguments> OnPlayerSpawning(MyPlayer player, OnPlayerSpawnArguments request)
    {
        // Check if the it's in the banned weapons table, if so, we don't allow it.
        
        // `Using` makes sure it gets disposed correctly (when the variable falls out of scope).
        // We need to await it to make sure everything is finished before disposing.
        await using var bannedWeapons = new BannedWeaponRepository();
        
        if (await bannedWeapons.ExistsAsync(request.Loadout.PrimaryWeapon.Tool.Name))
            request.Loadout.PrimaryWeapon.Tool = default;

        return request;
    }
}
```

----------------------------------------------

## Migrations

After creating our models, we want to run the migrations to create the tables in our database. For this, you first need to have EF core tools installed. To install, run

```bash
dotnet tool install --global dotnet-ef
```

Then, you need to add a migration.

To do this, run

```bash
dotnet ef migrations add InitialCreate
```

Our code in `Program.cs` already applies migrations on startup. However, if you want to do this manually, you can run

```bash
dotnet ef database update
```

After this, you can finally run the code and it should work.
