# Database Structure #

The "hubs" collection will have a list of hubs. Each hub will be a document that looks like this:
```
{
    "_id" : ObjectId("blahblah"),
    "name" : "New York City",
    "location" : {
        -insert geocode stuff here-
    },
    "members" : [
        {"date" : "blah", "id" : "blah"},
        etc.
    ]
    "posts" : [
        {
            "id" : "blah",
            "parent" : "empty string or id of parent"
            "children" : [
                "firstid", "secondid", etc
            ]
            "from" : "Tony",
            "date" : NumberLong(1431752158),
            "content" : "yo what's up",
            "likes" : [
                {"date" : NumberLong(1431752158), "id" : "blah"},
                etc.
            ]
        },
        etc.
    ],
    "events" : [
        {
            "id" : ObjectId("blah"),
            "title" : "blah",
            "creator" : "blah",
            "startdate" : "blah",
            "starttime" : "blah",
            "enddate" : "blah",
            "endtime" : "blah",
            "location" : "blah",
            "address" : "blah",
            "geocode" : "blah",
            "going" : [
                {"date" :  NumberLong(1431752158), "id" : "tonysid"},
                etc.
            ],
            "comments" : [
                {
                    "id" : ObjectId("blah"),
                    "from" : "insertidhere",
                    "date" : NumberLong(19283712312),
                    "content" : "hello there"
                },
                etc.
            ]
        },
        etc.
    ]
}
```
# General #
## Responses ##

### Format ###

The response will be a JSON string in the following format:

```
{
   "status" : "success" or "fail",
   "data" : {
       /* data goes here if needed, otherwise is empty string */
   },
   "message" : /* success message, but usually error message */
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
    "status" : "success",
    "data" : "",
    "message" : ""
}
```

**Case-specific Error Strings:**
* "already is member"

### :small_orange_diamond: case 'load hub info' ###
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
    "status" : "success",
    "data" : {
        "name" : "name of hub here"
        "location" : "location of hub here"
    },
    "message" : ""
}
```
**Case-specific Error Strings:**
### :small_orange_diamond: case 'load events tab' ###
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
    "status" : "success",
    "data" : {
        -Insert JSON with list of events here-        
    },
    "message" : ""
}
```
**Case-specific Error Strings:**

### :small_orange_diamond: case 'load members tab' ###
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
    "status" : "success",
    "data" : {
        -Insert JSON with list of members here-        
    },
    "message" : ""
}
```
**Case-specific Error Strings:**

### :small_orange_diamond: case 'load posts tab' ###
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
    "status" : "success",
    "data" : {
        -Insert JSON with list of posts sorted in chronological order here-        
    },
    "message" : ""
}
```
**Case-specific Error Strings:**
## Posts ##
### :small_orange_diamond: case 'sort most recent' ###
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
    "status" : "success",
    "data" : {
        -Insert JSON with list of posts sorted in chronological order here-        
    },
    "message" : ""
}
```
**Case-specific Error Strings:**

### :small_orange_diamond: case 'new post' ###
**Input:**
```
{
    "id" : // String containing the ID of the user e.g. "55566d01172f559e8ece6c88"
    "pass" : // Self explanatory
    "hub" : // String containing the ID of the hub e.g. "55566d01172f559e8ece6c88"
    "content" : // String containing the text of the post
    "parentid" : // empty string if new post, otherwise string containing the ID of its parent comment
}
```
**Successful Response:**
```
{
    "status" : "success",
    "data" : {
        -JSON of the post that was just added to the database-        
    },
    "message" : ""
}
```
**Case-specific Error Strings:**
* "post too long (exceeds 2000 characters)"

### :small_orange_diamond: case 'click like' ###
Likes the post if it wasn't liked already, otherwise unlikes the post.
**Input:**
```
{
    "id" : // String containing the ID of the user e.g. "55566d01172f559e8ece6c88"
    "pass" : // Self explanatory
    "hub" : // String containing the ID of the hub e.g. "55566d01172f559e8ece6c88"
    "postid" : // String containing the ID of the post to like/unlike
}
```
**Successful Response:**
```
{
    "status" : "success",
    "data" : "",
    "message" : "post $postid [liked/unliked]"
}
```
**Case-specific Error Strings:**
* "post does not exist"

### :small_orange_diamond: case 'click like' ###
Likes the post if it wasn't liked already, otherwise unlikes the post.
**Input:**
```
{
    "id" : // String containing the ID of the user e.g. "55566d01172f559e8ece6c88"
    "pass" : // Self explanatory
    "hub" : // String containing the ID of the hub e.g. "55566d01172f559e8ece6c88"
    "postid" : // String containing the ID of the post to delete
}
```
**Successful Response:**
```
{
    "status" : "success",
    "data" : {
        -JSON of the post that was deleted-
    },
    "message" : ""
}
```
**Case-specific Error Strings:**
* "post does not exist"
* "cannot delete someone else's post"
## Events ##