```mermaid
flowchart TD
    AProxy[Auth-Proxy]
    AuthService[Auth-Service]
    EventsService[Events-Service]
    Ingress[api.dogoodr.live]
    Redis[Redis Tokens Storage]
    Databse[PostgreSQL DB]

  subgraph Auth-Proxy
    AProxy-->Redis
  end  
  Ingress --> Auth-Proxy

  Auth-Proxy --> AuthService
  AuthService --> Databse
  Auth-Proxy --> EventsService
  EventsService --> Databse
```

### Additional Headers from Auth-Proxy
- X-User-Email: User E-Mail
- X-User-Level: User Level


## ENV Variables
### Auth-Proxy
|name|default|
|-----|------|
|AUTH_PROXY_PORT|8081|
|AUTH_PROXY_HOST|localhost|
|REDIS_HOST|127.0.0.1|
|REDIS_PORT|6379|
|AUTH_SERVICE_HOST|127.0.0.1|
|AUTH_SERVICE_PORT|5432|
|EVENT_SERVICE_HOST|127.0.0.1|
|EVENT_SERVICE_PORT|5001
***
|

### Auth-Service
|name|default|
|----|-------|
|LISTEN_HOST|localhost|
|LISTEN_PORT|5000|
|DATABASE_HOST|localhost|
|DATABASE_PORT|5432|
|DATABASE_USER|postgres|
|DATABASE_PASS|cHt0UFBbszX0YK7|
|DATABASE_POOL|1|


### Auth-Service
|name|default|
|----|-------|
|LISTEN_HOST|localhost|
|LISTEN_PORT|5001|
|DATABASE_HOST|localhost|
|DATABASE_PORT|5432|
|DATABASE_USER|postgres|
|DATABASE_PASS|cHt0UFBbszX0YK7|
|DATABASE_POOL|15|