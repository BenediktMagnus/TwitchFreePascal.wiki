A list of all available chat commands.

* [`Connect`](https://github.com/BenediktMagnus/TwitchFreePascal/wiki/Chat-Commands#connect) - Connect to the server.
* [`Disconnect`](https://github.com/BenediktMagnus/TwitchFreePascal/wiki/Chat-Commands#disconnect) - Disconnect from the server.
* [`Join`](https://github.com/BenediktMagnus/TwitchFreePascal/wiki/Chat-Commands#join) - Join a channel.
* [`Say`](https://github.com/BenediktMagnus/TwitchFreePascal/wiki/Chat-Commands#say) - Send a message to a channel.


***

# Connect
Connect to the server.
```Pascal
TwitchChat.Connect;
```

Alternatively, you can pass a user name and the OAuth token directly to the `Connect` procedure instead of preset them on the chat object:

**Parameters:**
* `AName`: _String_ - User name on Twitch.
* `AOAuth`: _String_ - OAuth password on Twitch.

```Pascal
TwitchChat.Connect('AName', 'AOAuth');
```

# Disconnect
Disconnect from the server.
```Pascal
TwitchChat.Disonnect;
```

# Join
Join a channel.

**Parameters:**
* `AChannel`: _String_ - The channel name.

```Pascal
TwitchChat.Join('AChannel');
```

# Say
Send a message to a channel.

**Parameters:**
* `AChannel`: _String_ - The channel name.
* `Amessage`: _String_ - The message.

```Pascal
TwitchChat.Join('AChannel', 'AMessage');
```