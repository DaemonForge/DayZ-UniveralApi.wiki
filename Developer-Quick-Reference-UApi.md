## GetAuthToken
This returns the AuthToken for the client or server depending on where it is called
```c
string UApi().GetAuthToken()
```

## HasValidAuth
Return true if the auth token is valid
```c
bool UApi().HasValidAuth()
```	

## FindPlayer 
This returns DayZPlayer Object based on the GUID lots of mods use this just thought it would be useful to include
```c
DayZPlayer UApi().FindPlayer(string GUID)
```

## DiscordMessage
This is a simple prebuilt API call for discord webhooks simple usage is just `UApi().DiscordMessage( webhookUrl, message)` will send a message to the discord webhook for you
```c
void UApi().DiscordMessage(string webhookUrl, string message, string botName = "", string botAvatarUrl = "")
```

## DiscordObject
More documentation to come but this will allow more complex discord messages with embeds to be sent 
```c
void UApi().DiscordObject(string webhookUrl, UApiDiscordObject discordObject)
```

## QnA
This is just something I'm playing with maybe helpful this must be set up on the API Server with qnamaker.ai
```c
void UApi().QnA(string question, bool alwaysAnswer = true, ref RestCallback UCBX = NULL, string jsonString = "{}")
```

# Rest
This is my Rest Class To make it easier to organize the calls.
```c
ref UniversalRest UApi().Rest()
```
## Rest - Post 
This is pretty much just a prepackaged function to make simple rest calls with JSON Header
```c
void UApi().Rest().Post(string url, string jsonString = "{}", ref RestCallback UCBX = NULL)
```
## Rest - BaseUrl
This will return the Base Url of the Configed Universal web service
```c
string UApi().Rest().BaseUrl()
```

## Rest - PlayerSave
This is the allows you to save player data to the MongoDB backend Simple usage is `UApi().Rest().PlayerSave(ModName, GUID, JSONString)`
```c
void UApi().Rest().PlayerSave(string mod, string guid, string jsonString, ref RestCallback UCBX = NULL)
```

## Rest - PlayerLoad
This allows you to load the player data from database, simple usage is `UApi().Rest().PlayerLoad( ModName, GUID,  ref ConfigHolderClass)` where your ConfigHolderClass extends RestCallback it is recommended on the server side to also pass the default config's json so that way if the player doesn't exist it will create the default config for the player. See the (Sample config class)[https://github.com/daemonforge/DayZ-UniveralApi/wiki/Developer-Reference---Sample-Config]
```c
void UApi().Rest().PlayerLoad(string mod, string guid,  ref RestCallback UCBX, string jsonString = "{}")
```

## Rest PlayerQuery
This Lets you query the Player Data See the Query wiki page for more information 
```c
void UApi().Rest().PlayerQuery(string mod, UApiQueryObject query, ref RestCallback UCBX)
```


## Rest - GlobalsSave
This is the allows you to save Global Mod data to the MongoDB backend Simple usage is `UApi().Rest().GlobalsSave(ModName, JSONString)`
```c
void UApi().Rest().GlobalsSave(string mod, string jsonString, ref RestCallback UCBX = NULL)
```

## Rest - GlobalsLoad
This allows you to load global data from database, simple usage is `UApi().Rest().GlobalsLoad( ModName,  ref ConfigHolderClass)` where your ConfigHolderClass extends RestCallback it is recommended on the server side to also pass the default config's json so that way if the Global doesn't exist it will create the default config for the player. See the (Sample config class)[https://github.com/daemonforge/DayZ-UniveralApi/wiki/Developer-Reference---Sample-Config]
```c
void UApi().Rest().GlobalsLoad(string mod, ref RestCallback UCBX, string jsonString = "{}")
```

## Rest - ObjectSave
This is the allows you to save Object data to the MongoDB backend Simple usage is `UApi().Rest().ObjectSave(ModName, itemId, JSONString)` this endpoint also has the option to pass `NewObject` as the ID and it will return a randomly generated ID back to you (Time and Random Based) It will return it in a string variable in your object called "ObjectId"
```c
void UApi().Rest().ObjectSave(string mod, string itemId, string jsonString, ref RestCallback UCBX = NULL)
```

## Rest - ObjectLoad
This allows you to load Object data to the MongoDB backend Simple usage is `UApi().Rest().ObjectLoad(ModName, itemId, ref ConfigHolderClass)` where your ConfigHolderClass extends RestCallback it is recommended on the server-side to also pass the default config's JSON so that way if the Global doesn't exist it will create the default config for the player. This endpoint also has the option to pass `NewObject` as the ID and it will return a randomly generated ID back to you (Time and Random Based) It will return it in a string variable in your object called "ObjectId"
```c
void UApi().Rest().ObjectLoad(string mod, string itemId, ref RestCallback UCBX, string jsonString = "{}")
```

## Rest - ObjectQuery
This allows you to query Object Data
```c
void UApi().Rest().ObjectQuery(string mod, UApiQueryObject query, ref RestCallback UCBX)
```