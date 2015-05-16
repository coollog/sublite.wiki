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

## Specific Docs ##

### General Hub Actions ###
#### Join #####
### Posts ###
### Events ###