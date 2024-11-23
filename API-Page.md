# Enums
## User Releated
### User Levels
- GUEST: token wasn't provided
- USER: Volunteer
- MAINTAINER: Event Manager
- ADMIN: Admin


# Endpoints

## User Management

### /create_user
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
- levels that higher that USER can be created only with admin


**response**
- 200 OK: User created
- 208 Already Reported: User already exists
- 204 Error: Something wrong (e.g. empty password)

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
