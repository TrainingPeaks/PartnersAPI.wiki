* Resource endpoint: **/v1/info/version**
* HTTP Method: **GET**
* OAuth Scope Required: **none**
* Input: None
* Returns JSON data structure with the following fields:
  - Build: string containing the version SHA build hash and build configuration
  - Version: version string
  
Example:
``` json
{
    "Build": "1.0.0.2502 fd0c466fc Debug",
    "Version": "1.0.0.2502"
}
```