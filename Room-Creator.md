The room creator module will set and monitor one voice channel in your discord server as a Room Creator Channel.

When user joins the Room Creator Channel the bot will automatically create a new Game Room Category with a set of channels ready to use.

The user will be marked as owner of the Game Room.

The Game Room will self-destroy when no users remaining in the Game Room channels.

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
