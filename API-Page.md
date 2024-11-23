# User Management
## User Management
### /create_user
**request**
```json
{
    "name": String,
    "password": String,
    "location": String,
    "email": String,
    "password": String
}
```

**response**
- 200 OK: User created
- 208 Already Reported: User already exists
- 204 Error: Something wrong (e.g. empty password)
```
### /auth
**request**
```json
{
   "email": String,
   "password": String
}
```
**response**
- Success
```json
{
   "token": String,
   "expiration": String
}
```
- Fail
```json
{
   "error": String
}
```