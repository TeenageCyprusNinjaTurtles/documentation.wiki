## Common
### ErrorEnum
- OK
- DOESNT_EXISTS
- ACCESS_ERROR


## User Releated
### User Levels
- 0: GUEST token wasn't provided
- 1: USER: Volunteer
- 2: MAINTAINER: Event Manager
- 3: ADMIN: Admin

### UserObject
```json
    "name": "String",
    "location": "String",
    "level" : "Number",
    "email": "String",
    "organization" "String?" 
    "phone": "String"
```


# Authorisations
Header `X-Auth-Token` with token received from [/user/auth](https://github.com/TeenageCyprusNinjaTurtles/documentation/wiki/API-Page#userauth) handler

# Endpoints

## User Management

### /user/create
**request**
```json
{
    "user": UserObject,
    "password": String,
}
```
**notes**
- level: [User Level](https://github.com/TeenageCyprusNinjaTurtles/documentation/wiki/API-Page#user-levels)
- levels that higher that USER can be created only with admin rights


**response**
{
    "result": ErrorEnum
}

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
   "expiration": Number
}
```
**internal response**
```json
{
   "token": String,
   "level": UserLevel,
   "email": String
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
   "user": UserObject
}
```


## Event Management
### /event/create
**request**
```json
{
    "name": String,
    "location": String,
    "start": String, #%Y-%m-%d %H:%M:%S
    "duration": String,
    "description": String    
}
```
**response**
```json
{
    "id": String
}
```
### /event/delete
**request**
```json
{
    "id": String
}
```
**response**
```json
{
    "result": String
}
```

**notes**
- Result from [Errors](https://github.com/TeenageCyprusNinjaTurtles/documentation/wiki/API-Page#errors)
- Could be done only by creator or admin
### /event/update
**request**
```json
{
    "id": String,
    "name": String,
    "location": String,
    "start": String,
    "duration": String,
    "description": String    
}
```
**response**
```json
{
    "result": String
}
```
**notes**
- Result from [Errors](https://github.com/TeenageCyprusNinjaTurtles/documentation/wiki/API-Page#errors)
- Could be created only by creator or admin
### /event/get_one
**request**
```json
{
    "id": String
}
```
**response**
```json
{
    "name": String,
    "location": String,
    "start": String,
    "duration": String,
    "description": String    
}
```
### /event/get_many
**request**
```json
{
    "name": String[],
    "location": String[],
    "startFrom": String
    "durationMax": String,
    "skills": String[],
    "creator": String[]
}
```
**response**
```json
{
    "events": EventObject[]
}
```
**notes**
- Event Object result of `/event/get`