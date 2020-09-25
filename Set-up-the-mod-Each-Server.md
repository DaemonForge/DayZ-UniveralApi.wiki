1. Install mod from workshop  [Universal Api Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=2237983606) Must Be both Server and Client
2. create folder `UApi` in the Profile Folder
3. In that folder create a file named `UniversalApi.json` with the following files

with your details Copy this to each server profile
```javascript
{
	"ServerURL": "https://1.1.1.1/", //Replace with your Server IP that the API is on, This can also be a DNS Name
	"ServerID": "1",
	"ServerAuth": "SERVERAUTH", //Replace with your SERVERAUTH TOKEN from the API Server
	"QnAEnabled": 1
}
```

* Remember to delete the comments from the 