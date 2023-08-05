In this example, we use a Discord webhook to send messages to a Discord channel when certain events happen on the gameserver.

`Program.cs`:

```csharp
using BattleBitAPI;
using BattleBitAPI.Server;
using BattleBitAPI.Common;
using System.Text.Json;
using System.Text;
using System.Numerics;

class Program
{
    private static HttpClient _client;
    private static readonly string DiscordWebhookUrl = "https://discord.com/api/webhooks/xxxxxxxxxxxxxxxxxx/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx";

    public static void Main(string[] args)
    {
        var listener = new ServerListener<MyPlayer>();

        // Register our own callback(s) to the listener that we just made
        listener.OnPlayerTypedMessage += HandleGameMesssage;
        listener.OnPlayerConnected += HandlePlayerConnected;
        listener.OnPlayerDisconnected += HandlePlayerDisconnected;
        listener.OnAPlayerKilledAnotherPlayer += HandlePlayerKill;
        listener.OnGameServerConnected += HandleGameServerConnected;
        listener.OnGameServerDisconnected += HandleGameServerDisconnected;
        listener.OnPlayerReported += HandlePlayerReported;

        // Port. Address + port will be given to the gameserver in its launch options.
        listener.Start(29294);

        // _client is used to send POST request to our Discord webhook.
        // You could also initialize a Discord bot here, but we're keeping it simple as this is just an example.
        // Using a custom Discord bot you can make a nicer bridge with the game to be able to manage and monitor
        // the gameserver from within Discord. To get started on that, see https://discordnet.dev/index.html
        _client = new HttpClient();

        // Block this task until the program is closed.
        Thread.Sleep(-1);
    }

    private static async Task HandlePlayerReported(
        MyPlayer reporter,
        MyPlayer reportedPlayer,
        ReportReason reason,
        string note)
    {
        SendDiscordMessage($"{reportedPlayer.SteamID} - {reportedPlayer.Name} \n" +
            $" was reported by {reporter.SteamID} - {reporter.Name} \n" +
            $" for {reason.ToString()}. Note: {note}");
    }

    private static async Task HandleGameServerConnected(GameServer server)
    {
        SendDiscordMessage($"Gameserver {server.ServerName} connected");
    }

    private static async Task HandleGameServerDisconnected(GameServer server)
    {
        SendDiscordMessage($"Gameserver {server.ServerName} disconnected");
    }

    private async static Task HandlePlayerKill(
        MyPlayer killer,
        Vector3 killerPos,
        MyPlayer victim,
        Vector3 victimPos,
        string toolUsed)
    {
        SendDiscordMessage($"{killer.Name} killed {victim.Name}");
    }

    private static async Task HandlePlayerDisconnected(MyPlayer player)
    {
        SendDiscordMessage($"{player.Name} disconnected from {player.GameServer.ServerName}");
    }

    private static async Task HandlePlayerConnected(MyPlayer player)
    {
        SendDiscordMessage($"{player.Name} connected to {player.GameServer.ServerName}");
    }

    private static async Task HandleGameMesssage(MyPlayer player, ChatChannel channel, string message)
    {
        // Keep in mind that this application could listen to multiple servers.
        SendDiscordMessage($"{player.GameServer.ServerName} - {player.Name}: {message}");
    }

    // Sends a Discord message by sending a POST request to our webhook.
    // Use embeds if you want to make it look nicer.
    public async static Task SendDiscordMessage(string message)
    {
        using StringContent jsonContent = new(
        JsonSerializer.Serialize(new
        {
            content = message
        }),
        Encoding.UTF8,
        "application/json");

        await _client.PostAsync(DiscordWebhookUrl, jsonContent);
    }
}

class MyPlayer : Player
{
}
```
