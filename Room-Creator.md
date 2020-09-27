The room creator module will set and monitor one voice channel in your discord server as a Room Creator Channel.

When user joins the Room Creator Channel the bot will automatically create a new **Game Room Category** with a set of voice channels ready to play with.

The bot will mark the user as owner of the new Game Room and will move the user into the **Lobby Voice Channel**.

The Game Room will self-destroy when no users remaining in any of the Game Room channels.

## Configuration
```json
{
    "roomscreator": {
        "enabled": true,
        "channel": "<CHANNEL_ID>",
        "category": "<CHANNEL_ID>"
    }
}
```
