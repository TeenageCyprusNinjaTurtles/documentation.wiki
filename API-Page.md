# Enums
## User Releated
### User Levels
- GUEST: token wasn't provided
- USER: Volunteer
- MAINTAINER: Event Manager
- ADMIN: Admin

# Authorisations
Header `Token` with token received from [/user/auth](https://github.com/TeenageCyprusNinjaTurtles/documentation/wiki/API-Page#userauth) handler

# Endpoints

## User Management

### /user/create
**request**
```json
{
    "name": String,
    "password": String,
    "location": String,
    "level" : Number,
    "email": String,
    "password": String
}
```
**notes**
- level: [User Level](https://github.com/TeenageCyprusNinjaTurtles/documentation/wiki/API-Page#user-levels)
- levels that higher that USER can be created only with admin rights


**response**
- 200 OK: User created
- 208 Already Reported: User already exists
- 204 Error: Something wrong (e.g. empty password)

### /user/auth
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
### /user/get
**request**
```json
{
  "email": String
}
```

**response**
```json
{
    "name": String,
    "location": String,
    "level" : Number,
}
```