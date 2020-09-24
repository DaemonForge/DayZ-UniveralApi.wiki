1. Install mod from workshop  [Universal Api Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=2237983606) Must Be both Server and Client
2. create folder `UApi` in the Profile Folder
3. In that folder create a file named `UniversalApi.json` with the following files

with your details
```javascript
{
	"ServerURL": "https://1.1.1.1/", //Replace with your API Server IP
	"ServerID": "1",
	"ServerAuth": "AUTHTOKEN", //Replace with your AUTH TOKEN
	"QnAEnabled": 1
}
```