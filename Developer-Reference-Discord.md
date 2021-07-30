
```c
UApi().ds().
```

```c
//returns a link for users to sign up
    static string Link(string PlainId = "") 
```

```c
//Function that doesn't need auth so you can check on loading screen before config would require the base url to be hardcoded though
    int CheckDiscord(string PlainId, Class instance, string function,  string baseUrl = "") 
```

```c
    int GetUser(string GUID, Class instance, string function)
```

```c
    int UserSend(string GUID, string message,  Class instance = NULL, string function = "");
```

```c
    int AddRole(string GUID, string RoleId, Class instance = NULL, string function = "")
```

```c
    int RemoveRole(string GUID, string RoleId, Class instance = NULL, string function = "")
```

```c
    int ChannelCreate(string Name, UApiChannelOptions Options = NULL, Class instance = NULL, string function = "")
```

```c
    int ChannelDelete(string id, string reason, Class instance = NULL, string function = "")
```

```c
    int ChannelEdit(string id, string reason, ref UApiChannelUpdateOptions options, Class instance = NULL, string function = "")
```

```c
    int ChannelSend(string id, string message, Class instance = NULL, string function = "") 
//Respects the connected users permissions client side
```

```c
    int ChannelSendEmbed(string id, UApiDiscordEmbed message, Class instance = NULL, string function = "") 
//Respects the connected users permissions client side
```

```c
    int ChannelMessages(string id,  Class instance, string function, ref UApiDiscordChannelFilter filter = NULL) 
//Respects the connected users permissions client side
```