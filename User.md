
## Create a User via Admin-Console
You can create a user by typing this cmd:
```
$ user create [name] [password]
```
Now you have successfully created one user

## Manually

Here is the default configuration:

```json
{
    "displayname": "[username]",
    "password_hash": "[password_hash]",
    "path": "./data/",
    "tokens": [

    ],
    "user_path": "./data/config/[uuid]",
    "uuid": "[uuid]"
}
```

This information must be entered by hand.
 - [username] 
 - [uuid]
 - [password_hash] must be a md5 hash

# Login

Any User can be logged in using the POST request on the following URL:
```
http://[host]:[port]/login
```
As the Body for the request chose:
```
{
    "username": [username],
    "password": [password_hash]
}
```



# File 
the new user must be saved under this path.
```
 ./data/users/[uuid].json
```
