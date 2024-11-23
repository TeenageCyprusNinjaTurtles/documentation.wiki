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