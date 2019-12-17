# Database seeding
Some database fields can be seeded with random values using: `php artisan db:seed`

This creates a user with email `1d6@1d6.com` and password `1d6`

# Database model
## Physical
![Physical](images/database/physical-model.png)
This model is missing a relationship table between group and items and may not be 100% accurate.

# List of available resources
## Authentication
### `/api/login` - **POST**
Login the user if email and password are corrects and returns an api token.

**Parameters**
```
email : string
password : string
```
**Answer**
```
id : number
name : name
api_token : string
[errors]: array
```

### `/api/register` - **POST**
Register and log in the user if the user is properly created. Returns an api token

**Parameters**
```
email : string
name : string
password : string
password_confirmation : string
```
**Answer**
```
id : number
name : string
api_token : string
[errors]: array
```


## Group
*`Authenticated endpoint`*
### `/api/groups/[id]` - **GET**

Returns all groups of the user, or detailed information about given group.

**Parameters**
- None

**Answer**
```
[{
    id : number
    name : string
    user_count : number
    is_admin : boolean
}]
```

**Answer (when id is specified)**
```
id : number
name : string
user_count : number
is_admin : boolean
users : [{id : number, name : string, admin : boolean}]
items : [{id : number, name : string, default_rating : number, description : unused, url : unused, image_url : unused}]
```

### `/api/groups` - **POST**

Create a group. User ids can be query using the `/api/user` endpoint

**Parameters**
```
name : string
users : [{id : number, admin : boolean}]
items : [{name : string, description : unused, url : unused, image_url : unused}]
```

**Answer**
```
id : number
[errors]: array
```

### `/api/groups/<id>` - **PATCH**

Edit a group, must be a group admin.

**Parameters**
```
name : string
users_to_add : [{id : number, admin : boolean}]
users_to_remove : [{id : number}]
items_to_add : [{name : string, description : unused, url : unused, image_url : unused}]
items_to_remove : [{id : number}]
```

**Answer**
```
[errors]: array
```

### `/api/groups/<id>` - **DELETE**

Delete a group, must be a group admin.

**Parameters**
- None

**Answer**
```
[errors]: array
```


## Items
*`Authenticated endpoint`*

Note: items *cannot* be deleted or edited as it would affect previous polls.

### `/api/items` - **POST**
Create an item.

**Parameters**
```
name : string
description : unused
url : unused
image_url : unused
```
**Answer**
```
id : number
[errors] : array
```

### `/api/items/ratings` - **PATCH**

Update default rating for the specified items.

**Parameters**
```
ratings: [{
    id : number
    rating : number
}]
```
**Answer**
```
[errors] : array
```

## Polls
*`Authenticated endpoint`*

### `/api/polls` - **POST**

Create a poll

**Parameters**
```
name : string
users : [{id : number, admin : boolean}]
items : [{id : number}]
```

**Answer**
```
id : number
[errors]: array
```

### `/api/polls/<id>/ratings` - **POST**

Sets the user's rating for the items of the poll. Can only be used by members of the poll.

**Parameters**
```
ratings : [{
    id : number
    rating : number
}]
```

**Answer**
```
[errors]: array
```

### `/api/polls/<id>` - **PATCH**

Closes the vote, and determines the chosen item according to the weights. (set `chosen_item_id`). Can only be used if `Vote Ratings` for this poll is not empty. Can only be used by the owner of the poll.

**Parameters**
- None

**Answer**
```
[errors]: array
```

### `/api/polls/[id]` - **GET**

Retrieves all polls the user is a part of.

If id is specified, gives the relevant information about the poll. Can only be used by members of the poll.

**Parameters**
- None

**Answer**
```
[{
    id : number
    name : string
    total_user_count : number 
    user_count : number
    chosen_item_id : number
    [errors]: array
}]
```

**Answer (when id specified)**
```
id : number
name : string
is_admin : boolean
total_user_count : number 
user_count : number
chosen_item_id : number
has_voted : boolean
items : [{
    id : number
    default_ratings : number
    name : string
    weight : number
}]
[errors]: array
```

### `/api/polls/<id>/lite` - **GET**

Same as the endpoint above, but only the varying information since this will be polled once per second per user. (Until we implement websockets)

**Parameters**
- None

**Answer**
```
[{
    user_count : number
    chosen_item_id : number
    items : [{
        id : number
        weight : number
    }]
    [errors]: array
}]
```

## Users
### `/api/users/by-mail/<email>` - **GET**

Get information about a user (if it exists)

**Parameters**
- None

**Answer**
```
id : number
name : string
[errors]: array
```