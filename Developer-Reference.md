Some basic documentation for the current  Updated features.
```c
//Client side is read only serverside for read and write
UApi().db(PLAYER_DB).   //Client Side reads to only their own GUID
UApi().db(OBJECT_DB).    //Client Side reads to all data
```

```c
//Save data to the database
int Save(string mod, string oid, string jsonString, Class instance = NULL, string function = "")
```


```c
//Can pass default in the jsonString to have the data set the data to that value if it doesn't exsit
int Load(string mod, string oid, Class instance, string function, string jsonString = "{}") 
```


```c
// Mongo DB Queries including sub object array search is possible 
int Query(string mod, UApiQueryObject query, Class instance, string function)
```


```c
// Dot Notation for elements aka to update something else you can do "something.somethingelse" as the element
//{ something: {
//    somethingelse: 1 }
//} 
int Transaction(string mod, string oid, string element, float value = 1, Class instance = NULL, string function = "")
```

```c
int Update(string mod, string oid, string element, string value, string operation = "set", Class instance = NULL, string function = "")
//Valid update Opertation 
// `set` to set the value of an element
// `pull` to pull a value out of an array
// `push` to push a value into an array
// `pullAll` to empty an array
// `unset` to remove an element from the database
// `mul` to mulitply an element by the value in the database
// `rename` to rename an element in the database
```


## Call Back Function
```c
/* 
cid - is the call ID returned when the function request was called
status - returns the status of the call UAPI_SUCCESS, UAPI_EMPTY, UAPI_TIMEOUT, UAPI_CLIENTERROR, UAPI_SERVERERROR (for most call backs)
oid - is the Object ID or Player GUID of the requested player or object or in some cases the Id you specify if the request doesn't require an ID
data - is the data in a string format
*/
void CallbackFunction(int cid, int status, string oid, string data){
	if (status == UAPI_SUCCESS){
		YourClassName dataload;
		if (UApiJSONHandler<YourClassName>.FromString(data, dataload)){
			//Do you thing
		} else {
			Error("Failed to convert data to object");
		}
	} else if (status == UAPI_EMPTY) {
		//Response from API was empty meaning object does exist
	} else if (status == UAPI_TIMEOUT) {
		//Most likely the API is down
	} else if (status == UAPI_CLIENTERROR) {
		//Something was wrong with the request made
	} else if (status == UAPI_SERVERERROR) {
		// Something went wrong on the server side
	} else if (status == UAPI_NOTFOUND) {
		// Used with some discord call backs to signify user wasn't found or channel wasn't found
	} else if (status == UAPI_UNAUTHORIZED) {
		// not able to be implemented fully but shows that the client wasn't authenticated correctly
	}
}
```