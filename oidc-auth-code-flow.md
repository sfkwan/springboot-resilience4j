```mermaid
---
title: OIDC Authorization Code Flow
---
sequenceDiagram
  autonumber
  actor User
  participant Browser
  participant Web as Single page application <br>Domain: [xxx].dummy.com
  participant API as API gateway <br>Domain: [api-yyy].dummy.com
  participant OIDC as OIDC integrator service
  participant IDP as Identity provider
  participant BE as Backend service

  User->>Browser: Login
  Browser->>Web: Login

  Web->>API: Get /login?redirect_uri=<redirect_uri>&state=<state>
  activate API
  API->>OIDC: Get /login?redirect_uri=<redirect_uri>&state=<state>
  OIDC-->>API: HTTP 302 /oauth2/authorize?client_id=<client_id>&response_type=code<br/>&redirect_uri=<redirect_uri>&response_mode=query&scope=openid&state=<state>
  API-->>Web: Return login URL
  deactivate API
  Web-->>Browser: Return login URL
  Browser->>IDP: GET /oauth2/authorize?client_id=<client_id>&response_type=code<br/>&redirect_uri=<redirect_uri>&response_mode=query&scope=openid&state=<state>
  IDP-->>IDP: User login
  IDP-->>Browser: HTTP 302 /<redirect_uri>?code=<auth_code>&state=<state>

  Browser->>Web: HTTP GET /<redirect_uri>?code=<auth_code>&state=<state>
  Web->>Web: Check <state> matches the one sent in the initial request
  alt not match <state> in the initial request
    Web -->> Browser: Http 401
  else match <state> in the initial request
    Web->>API: POST /token
    Note over Web, API: Request body:<br/>code=<auth_code><br/>redirect_uri=<redirect_uri><br/>

    activate API
    API->>OIDC: POST /token
    OIDC->>IDP: POST /oauth2/token
    Note over OIDC, IDP: Token request body:<br/>code=<auth_code><br/>redirect_uri=<redirect_uri><br/>grant_type=authorization_code<br/>client_id=<client_id><br/>client_secret=<client_secret><br/>Only required for confidential clients (web apps)
    API-->>Web: Return login URL
    IDP-->>OIDC: Return access token + ID token + refresh token
    OIDC-->>API: Set access token + ID token + refresh token in cookies with HttpOnly and Secure flags <br/>Only accessible by the server
    API-->>Web: Return access token + ID token + refresh token in cookies
    deactivate API

    Web->>API: Access backend service
    Note over Web, API: Access token will be automatically included in requests to the backend service <br/>because OIDC integrator service and Backend service is under the same domain.

    activate API
    API->>API: Validate access token
    alt access token signature validation passed
      API->>BE: Access backend service
      BE-->>API: Return secured resource
      API-->>Web: Return secured resource
    else access token signature validation failed
      API-->>Web: Http 401
    end
    deactivate API
  end
```
