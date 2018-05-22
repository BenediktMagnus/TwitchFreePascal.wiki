# Chat Configuration

List of required and optional configuration for the Twitch chat object.

## Required

* `Name`: _String_ - User name on Twitch.
* `OAuth`: _String_ - [OAuth password](https://twitchapps.com/tmi/) on Twitch.

## Optional

* `Synchronised`: _Boolean_ - If true, events will be fired by TThread.Synchronize instead of TThread.Queue. (Default: `false`)