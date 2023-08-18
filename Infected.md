In this example, we create a game where you can become 'infected'. Any non-infected player that gets killed by an infected player becomes 'infected'.

`program.cs`:

```csharp
using System.Net;
using BattleBitAPI;
using BattleBitAPI.Common;
using BattleBitAPI.Server;

class Program
{
    static void Main(string[] args)
    {
        var listener = new ServerListener<MyPlayer, MyGameServer>();
        listener.OnCreatingGameServerInstance += OnCreatingGameServerInstance;
        listener.OnCreatingPlayerInstance += OnCreatingPlayerInstance;
        listener.Start(29294);

        Thread.Sleep(-1);
    }

    private static MyPlayer OnCreatingPlayerInstance()
    {
        return new MyPlayer();
    }

    private static MyGameServer OnCreatingGameServerInstance()
    {
        return new MyGameServer();
    }
}
class MyPlayer : Player<MyPlayer>
{
    public bool IsInfected;
    
    public override async Task OnSpawned()
    {
    }
}
class MyGameServer : GameServer<MyPlayer>
{
    public override async Task OnConnected()
    {
        ForceStartGame();
        ServerSettings.PlayerCollision = true;
    }
    // ----------------- Public override -----------------
    public override async Task OnRoundStarted()
    {
        // Right now we should have no one who is infected.
        InfectRando();

        // We need to make sure everyone's in the right team when the game starts.
        foreach (var player in AllPlayers)
        {
            // Team B for infected, A for non-infected
            player.ChangeTeam(player.IsInfected ? Team.TeamB : Team.TeamA);
        }
    }
    
    public override async Task OnRoundEnded()
    {
        // Clean up
        foreach (var player in AllPlayers.Where(p => p.IsInfected))
            player.IsInfected = false;
    }
    
    public override async Task OnAPlayerDownedAnotherPlayer(OnPlayerKillArguments<MyPlayer> args)
    {
        // Technically this should never occur, but just to be safe.
        if (!args.Killer.IsInfected)
            return;
        
        InfectPlayer(args.Victim);
    }

    public override async Task<bool> OnPlayerRequestingToChangeTeam(MyPlayer player, Team requestedTeam)
    {
        // No, we determine what team they're in.
        return false;
    }

    public override async Task<OnPlayerSpawnArguments> OnPlayerSpawning(MyPlayer player, OnPlayerSpawnArguments request)
    {
        // We do player.PutIntoTeam() here to double check that the player didn't just swap teams themselves.
        if (player.IsInfected)
        {
            // No primary
            request.Loadout.PrimaryWeapon = default;
            
            // No secondary
            request.Loadout.SecondaryWeapon = default;
            
            // No light gadget
            request.Loadout.LightGadget = null;
            
            // Sledgehammer
            request.Loadout.HeavyGadget = Gadgets.SledgeHammer;
            
            // No nades
            request.Loadout.Throwable = null;
            
            // No spawn protection
            request.SpawnProtection = 0f;
        }
        else // Whatever you want to do when a non-infected player is spawning.
        {
            // force primary weapon to M4A1
            request.Loadout.PrimaryWeapon.Tool = Weapons.M4A1;

            // Give 10 extra magazines on primary
            request.Loadout.PrimaryExtraMagazines += 10;

            // Give 5 extra throwables
            request.Loadout.ThrowableExtra += 5;

        }

        return request;
    }

    public override async Task OnPlayerSpawned(MyPlayer player)
    {
        if(player.IsInfected) // Give funny bonuses to infected players.
        {
            // player.SetRunningSpeedMultiplier(2f);
            // player.SetJumpMultiplier(2f);
            // player.SetFallDamageMultiplier(0f);
            // player.SetReceiveDamageMultiplier(0.1f);
            // player.SetGiveDamageMultiplier(4f);

            player.Modifications.RunningSpeedMultiplier = 2f;
            player.Modifications.JumpHeightMultiplier = 2f;
            player.Modifications.FallDamageMultiplier = 0f;
            player.Modifications.ReceiveDamageMultiplier = 0.5f;
            player.Modifications.GiveDamageMultiplier = 4f;
        }
    }

    // ------------- Private -----------
    private void InfectRando()
    {
        // The one who gets infected is someone at a random index of AllPlayers.
        // For random index generation, keep in mind that arrays start at 0 :^)
        // We generate an index between 0 and the size of `AllPlayers` - 1.
        InfectPlayer(AllPlayers.ElementAt(Random.Shared.Next(0, AllPlayers.Count() - 1)));
    }
    
    private void InfectPlayer(MyPlayer player)
    {
        player.IsInfected = true;
        player.Message("You have been infected!");
        
        player.ChangeTeam(Team.TeamB);

        SayToChat($"SERVER: {player.Name} has been infected!");
        
        if (!AllPlayers.All(p => p.IsInfected)) return;
        
        AnnounceShort("Everyone has been infected!");
        ForceEndGame();
    }
    
}
```
