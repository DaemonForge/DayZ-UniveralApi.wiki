
```c
UApi().ds().
```


```cpp
//Returns a link for the player based on the players steam id so they can connect there discord to there steam account
string Link(string PlainId = ""){}
		
//Add's a role to a user's connected discord
int AddRole(string GUID, string RoleId, Class instance = NULL, string function = "", bool ReturnString = false) {}
	
//Removes a role from a user's connected discord
int RemoveRole(string GUID, string RoleId, Class instance = NULL, string function = "", bool ReturnString = false) {}
	
//Sends a DM to a user's discord retuns `StatusObject`
int UserSend(string GUID, string message,  Class instance = NULL, string function = "", bool ReturnString = false){}

//Return's a User's `UApiDiscordUser` Object 
int GetUser(string GUID, Class instance, string function, bool ReturnString = false) {}	

//Creates a Channel in the discord
int ChannelCreate(string Name, UApiChannelOptions Options = NULL, Class instance = NULL, string function = "", bool ReturnString = false) {}

//Deletes the Channel in the discord
int ChannelDelete(string id, string reason, Class instance = NULL, string function = "", bool ReturnString = false){}

//Edits a channel in the discord
int ChannelEdit(string id, string reason, autoptr UApiChannelUpdateOptions options, Class instance = NULL, string function = "", bool ReturnString = false){}

//Sends messages to a channel in the discord
int ChannelSend(string id, string message, Class instance = NULL, string function = "", bool ReturnString = false){}
int ChannelSendEmbed(string id, UApiDiscordEmbed message, Class instance = NULL, string function = "", bool ReturnString = false){}

//Retrieves the messages in a discord channel
int ChannelMessages(string id,  Class instance, string function, autoptr UApiDiscordChannelFilter filter = NULL, bool ReturnString = false){}
	
//A way to check if a player's discord is set up before they connect to the server and get an authkey
int CheckDiscord(string PlainId, Class instance, string function,  string baseUrl = "", bool ReturnString = false){}
```