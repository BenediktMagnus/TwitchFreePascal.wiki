A list of all available chat events.

* [`OnMessage`](https://github.com/BenediktMagnus/TwitchFreePascal/wiki/Chat-Events#onmessage) - When a message is received.

***

# OnMessage
When a message is received.

**Parameters:**
* `AMessage`: _String_ - The message.

```Pascal
procedure TMyObject.OnMessage (const AMessage: String);
begin
  //Do something with the message.
end;

TwitchChat.OnMessage := @TMyObject.OnMessage;
```