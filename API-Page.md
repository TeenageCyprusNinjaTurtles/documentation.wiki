# Enums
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
    "password": "String",
    "organization" "String?" 
    "phone": "String"
```

## Events Releated
### Errors
- OK
- DOESNT_EXISTS
- ACCESS_ERROR

# Authorisations
Header `Token` with token received from [/user/auth](https://github.com/TeenageCyprusNinjaTurtles/documentation/wiki/API-Page#userauth) handler

# Endpoints

## User Management

### /user/create
**request**
```json
{
    UserObject...
    "password": String,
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
   UserObject
}
```


## Event Management
### /event/create
**request**
```json
{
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
### /event/get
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
### /events/get
**request**
```json
{
    "name": String[],
    "location": String[],
    "startFrom": String
    "durationMax": String,
    "skills": String[]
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