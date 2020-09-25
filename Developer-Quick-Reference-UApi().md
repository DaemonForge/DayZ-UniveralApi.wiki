
```c
	string UApi().GetAuthToken()
```

```c
        bool UApi().HasValidAuth()
```	

```c
	DayZPlayer UApi().FindPlayer(string GUID)
```

```c
	void UApi().DiscordMessage(string webhookUrl, string message, string botName = "", string botAvatarUrl = "")
```
	
```c
	void UApi().DiscordObject(string webhookUrl, UApiDiscordObject discordObject)
```

```c
	ref UniversalRest UApi().Rest()
```