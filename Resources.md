# Database model
## Physical
![Physical](images/database/physical-model.png)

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
name : string
api_token : string
[errors]: array
```


## Groups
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
    userCount : number
}]
```

**Answer (when id is specified)**
```
id : number
name : string
userCount : number
users : [{id : number, name : string, admin : boolean}]
items : [{id : number, name : string, description : unused, url : unused, image_url : unused}]
```

### `/api/groups` - **POST**

Create a group. User ids can be query using the `/api/user` endpoint

**Parameters**
```
name : string
users : [{id : number}]
items : [{name : string, description : unused, url : unused, image_url : unused}]
```

**Answer**
```
[errors]: array
```

### `/api/groups/<id>` - **PATCH**

Edit a group

**Parameters**
```
name : string
usersToAdd : [{id : number}]
usersToRemove : [{id : number}]
itemsToAdd : [{name : string, description : unused, url : unused, image_url : unused}]
itemsToRemove : [{id : number}]
```

**Answer**
```
[errors]: array
```

### `/api/groups/<id>` - **DELETE**

Delete a group. Can only be used by group admins.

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
Create a *standalone* item that will be used only once in a poll. See `/api/groups` to create an item that belongs to a group.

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
[errors]: array
```
## Polls
## Users