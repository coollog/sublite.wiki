# Table of Contents #
* [Todo](#todo)
* [Database Structure](#database-structure)
* [General](#general)
    * [Responses](#responses)
        * [Format](#format)
        * [General Error Messages](#general-error-messages)
* [Specific Docs](#specific-docs)
    * [General Hub Actions](#red_circle-general-hub-actions)
        * [join hub](#small_orange_diamond-case-join-hub)
        * [load hub info](#small_orange_diamond-case-load-hub-info)
        * [load events tab](#small_orange_diamond-case-load-events-tab)
        * [load members tab](#small_orange_diamond-case-load-members-tab)
        * [load posts tab](#small_orange_diamond-case-load-posts-tab)
    * [Posts](#red_circle-posts)
        * [sort most recent](#small_orange_diamond-case-sort-most-recent)
        * [new post](#small_orange_diamond-case-new-post)
        * [click like](#small_orange_diamond-case-click-like)
        * [delete post](#small_orange_diamond-case-delete-post)
    * [Events](#red_circle-events)
        * [load event info](#small_orange_diamond-case-load-event-info)
        * [create event](#small_orange_diamond-case-create-event)
        * [delete event](#small_orange_diamond-case-delete-event)
        * [rsvp event](#small_orange_diamond-case-rsvp-event)
        * [leave event](#small_orange_diamond-case-leave-event)
        * [respond to event](#small_orange_diamond-case-respond-to-event)
        * [list going](#small_orange_diamond-case-list-going)
        * [load event description](#small_orange_diamond-case-load-event-description)
        * [new event comment](#small_orange_diamond-case-new-event-comment)
        * [delete event comment](#small_orange_diamond-case-delete-event-comment)
        * [load event comments](#small_orange_diamond-case-load-event-comments) 

# TODO #
* ~~**Check this before sending to Q** :grimacing:~~
* ~~**Test new successString function**~~
* Write unit tests??? :anguished: 
* Agree on a format to store date/time
* Write date/time validations
* Implement sorting by popularity
* ~~Don't actually delete posts from database - mark as deleted~~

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
            "deleted" : false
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

## :red_circle: General Hub Actions ##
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
        "ismember" : "joined the hub?"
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
## :red_circle: Posts ##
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

### :small_orange_diamond: case 'delete post' ###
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

## :red_circle: Events ##

### :small_orange_diamond: case 'load event info' ###

**Input:**
```
{
    "id" : // String containing the ID of the user e.g. "55566d01172f559e8ece6c88"
    "pass" : // Self explanatory
    "hub" : // String containing the ID of the hub e.g. "55566d01172f559e8ece6c88"
    "event" : // String containing the ID of the event
}
```
**Successful Response:**
```
{
    "status" : "success",
    "data" : {
        -JSON of the event, minus its RSVP list and comments-
    },
    "message" : ""
}
```
**Case-specific Error Strings:**
* "event does not exist"

### :small_orange_diamond: case 'create event' ###

**Input:**
```
{
    "id" : // String containing the ID of the user e.g. "55566d01172f559e8ece6c88"
    "pass" : // Self explanatory
    "hub" : // String containing the ID of the hub e.g. "55566d01172f559e8ece6c88"
    "eventtitle" : // String containing the title
    "starttime" : // String containing start date and time
    "endtime" : // String containing end date and time
    "locationname" : // Example: "Commons"
    "address" : // String containing address
    "description" :
}
```
**Successful Response:**
```
{
    "status" : "success",
    "data" : {
        -JSON of the event-
    },
    "message" : ""
}
```
**Case-specific Error Strings:**
* "event title too long"
* "event description too long"
* "invalid start date: please check date"
* "invalid end date: please check date"
* "invalid date range: end date should be after start date."

### :small_orange_diamond: case 'delete event' ###

**Input:**
```
{
    "id" : // String containing the ID of the user e.g. "55566d01172f559e8ece6c88"
    "pass" : // Self explanatory
    "hub" : // String containing the ID of the hub e.g. "55566d01172f559e8ece6c88"
    "event" : // String containing the ID of the event
}
```
**Successful Response:**
```
{
    "status" : "success",
    "data" : {
        -JSON of the event deleted-
    },
    "message" : ""
}
```
**Case-specific Error Strings:**
* "event does not exist"
* "cannot delete someone else's event"

### :small_orange_diamond: case 'rsvp event' ###

**Input:**
```
{
    "id" : // String containing the ID of the user e.g. "55566d01172f559e8ece6c88"
    "pass" : // Self explanatory
    "hub" : // String containing the ID of the hub e.g. "55566d01172f559e8ece6c88"
    "event" : // String containing the ID of the event
}
```
**Successful Response:**
```
{
    "status" : "success",
    "data" : "",
    "message" : "joined event $event"
}
```
**Case-specific Error Strings:**
* "event does not exist"
* "already RSVP'd"

### :small_orange_diamond: case 'leave event' ###
Opposite of 'rsvp event'.

**Input:**
```
{
    "id" : // String containing the ID of the user e.g. "55566d01172f559e8ece6c88"
    "pass" : // Self explanatory
    "hub" : // String containing the ID of the hub e.g. "55566d01172f559e8ece6c88"
    "event" : // String containing the ID of the event
}
```
**Successful Response:**
```
{
    "status" : "success",
    "data" : "",
    "message" : "left event $event"
}
```
**Case-specific Error Strings:**
* "event does not exist"
* "already left event"

### :small_orange_diamond: case 'respond to event' ###
'Yes' or 'No'.
**Input:**
```
{
    "id" : // String containing the ID of the user e.g. "55566d01172f559e8ece6c88"
    "pass" : // Self explanatory
    "hub" : // String containing the ID of the hub e.g. "55566d01172f559e8ece6c88"
    "event" : // String containing the ID of the event
}
```
**Successful Responses:**
```
{
    "status" : "success",
    "data" : "",
    "message" : "joined event $event"
}
```
```
{
    "status" : "success",
    "data" : "",
    "message" : "did not join event $event"
}
```
**Case-specific Error Strings:**
* "event does not exist"
* "already RSVP'd"

### :small_orange_diamond: case 'list going' ###
Lists attendees.
**Input:**
```
{
    "id" : // String containing the ID of the user e.g. "55566d01172f559e8ece6c88"
    "pass" : // Self explanatory
    "hub" : // String containing the ID of the hub e.g. "55566d01172f559e8ece6c88"
    "event" : // String containing the ID of the event
}
```
**Successful Response:**
```
{
    "status" : "success",
    "data" : {
        -JSON list of attendees, same format as in database spec-
    },
    "message" : ""
}
```
**Case-specific Error Strings:**
* "event does not exist"

### :small_orange_diamond: case 'load event description' ###

**Input:**
```
{
    "id" : // String containing the ID of the user e.g. "55566d01172f559e8ece6c88"
    "pass" : // Self explanatory
    "hub" : // String containing the ID of the hub e.g. "55566d01172f559e8ece6c88"
    "event" : // String containing the ID of the event
}
```
**Successful Response:**
```
{
    "status" : "success",
    "data" : // STRING containing the description
    "message" : ""
}
```
**Case-specific Error Strings:**
* "event does not exist"

### :small_orange_diamond: case 'new event comment' ###

**Input:**
```
{
    "id" : // String containing the ID of the user e.g. "55566d01172f559e8ece6c88"
    "pass" : // Self explanatory
    "hub" : // String containing the ID of the hub e.g. "55566d01172f559e8ece6c88"
    "event" : // String containing the ID of the event
    "content" : // String containing the content of the comment
}
```
**Successful Response:**
```
{
    "status" : "success",
    "data" : {
        -JSON of the new comment-
    },
    "message" : ""
}
```
**Case-specific Error Strings:**
* "event does not exist"

### :small_orange_diamond: case 'delete event comment' ###

**Input:**
```
{
    "id" : // String containing the ID of the user e.g. "55566d01172f559e8ece6c88"
    "pass" : // Self explanatory
    "hub" : // String containing the ID of the hub e.g. "55566d01172f559e8ece6c88"
    "event" : // String containing the ID of the event
    "comment" : // String containing the ID of the comment
}
```
**Successful Response:**
```
{
    "status" : "success",
    "data" : {
        -JSON of the deleted comment-
    },
    "message" : ""
}
```
**Case-specific Error Strings:**
* "event does not exist"
* "comment does not exist"
* "cannot delete someone else's comment"

### :small_orange_diamond: case 'load event comments' ###

**Input:**
```
{
    "id" : // String containing the ID of the user e.g. "55566d01172f559e8ece6c88"
    "pass" : // Self explanatory
    "hub" : // String containing the ID of the hub e.g. "55566d01172f559e8ece6c88"
    "event" : // String containing the ID of the event
}
```
**Successful Response:**
```
{
    "status" : "success",
    "data" : {
        -JSON list of comments in chronological order-
    },
    "message" : ""
}
```
**Case-specific Error Strings:**
* "event does not exist"
