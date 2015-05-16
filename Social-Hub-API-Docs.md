## Responses ##

### Format ###

The response will be a JSON string in the following format:

```
{
   "status" : "success" or "fail",
   "data" : {
       /* data goes here if needed, otherwise is empty string */
   },
   "message" : /* empty string if success, else error message */
}
```

### General Error Messages ###

* **"$field is not set"**: Message missing a required field
* **"invalid credentials"**: username/password do not match; only applicable in spoofing attempts
* **"hub doesn't exist"**: self-explanatory

# Specific Docs #

## General Hub Actions ##
### :small_orange_diamond: case: 'join hub' ###
**Input:**
```
{
    "id": // String containing the ID of the user e.g. "55566d01172f559e8ece6c88"
    "pass": // Self explanatory
    "hub": // String containing the ID of the hub e.g. "55566d01172f559e8ece6c88"
}
```

**Successful Response:**
```
{
    "status" : "success"
    "data" : "hub joined"
    "message" : ""
}
```

**Case-specific Error Strings:**
* "already is member"

### :small_orange_diamond: case 'load hub info' ###
## Posts ##
## Events ##