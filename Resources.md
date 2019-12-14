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


