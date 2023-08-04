# Infected

In this example, we create a game where you can become 'infected'. Any non-infected player that gets killed by an infected player becomes 'infected'.

`program.cs`:

```csharp
using BattleBitAPI;
using BattleBitAPI.Server;
using BattleBitAPI.Common;
using System.Numerics;

namespace CommunityServerAPI.Examples.Infected;

class Program
{
    static void Main(string[] args)
    {
        var listener = new ServerListener<MyPlayer>();

        // Hook our own callback(s) to the listener that we just made
        listener.OnAPlayerKilledAnotherPlayer += OnAPlayerKilledAnotherPlayer;
        listener.OnPlayerSpawning += OnPlayerSpawning;

        // Port. Address + port will be given to the gameserver in its launch options.
        listener.Start(29294);

        // Block this task until the program is closed.
        Thread.Sleep(-1);
    }

    private async static Task<PlayerSpawnRequest> OnPlayerSpawning(MyPlayer player, PlayerSpawnRequest request)
    {
        // Whatever you want to do when an infected player is spawning.
        if (player.IsInfected)
        {
            // No primary
            request.Loadout.PrimaryWeapon.Tool = null;

            // No secondary
            request.Loadout.SecondaryWeapon.Tool = null;

            // Pickaxe in LightGadget slot
            request.Loadout.LightGadget = Gadgets.Pickaxe;

            // No heavy gadget
            request.Loadout.HeavyGadget = null;

            // No chest armor
            request.Wearings.Chest = null;

            // No spawn protection
            request.SpawnProtection = 0f;
        }

        else // Whatever you want to do when a non-infected player is spawning.
        {
            // force primary weapon to M4A1
            request.Loadout.PrimaryWeapon.Tool = Weapons.M4A1;

            // Don't allow C4
            if (request.Loadout.HeavyGadget == Gadgets.C4)
                request.Loadout.HeavyGadget = null;

            // Give 10 extra magazines on primary
            request.Loadout.PrimaryExtraMagazines += 10;

            // Give 5 extra throwables
            request.Loadout.ThrowableExtra += 5;
        }

        return request;
    }

    private async static Task OnAPlayerKilledAnotherPlayer(
        MyPlayer killer,
        Vector3 killerPos,
        MyPlayer victim,
        Vector3 victimPos,
        string toolUsed)
    {
        if (!killer.IsInfected)
            return;
        // Set the victim to be infected. Note that we use "MyPlayer" in these function arguments instead of "Player".
        victim.IsInfected = true;

        // Announce that they have been infected.
        victim.GameServer.AnnounceShort($"{victim.Name} has been infected by {killer.Name}!");

        // Message the player that they have been infected.
        victim.Message("You have been infected!");
    }
}

class MyPlayer : Player
{
    // Any player on the server can either be infected or not.
    public bool IsInfected = false;
}

```
