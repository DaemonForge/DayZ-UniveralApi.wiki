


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