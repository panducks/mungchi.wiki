- [Auth](#auth)
  - [Sign in with IDP](#sign-in-with-idp)
  - [Sign in with cookie](#sign-in-with-cookie)

# Auth

## Sign in with IDP

```mermaid
sequenceDiagram
    participant UI
    participant IDP
    participant Gateway
    participant Gateway DB
    participant Profile

    UI ->> IDP: Request OAuth2.0 flow
    IDP ->> IDP: Authenticate
    IDP ->> UI: Redirect with tokens
    UI ->> Gateway: POST /tokens
    Gateway ->> Gateway DB: Upsert user
    Gateway ->> Gateway: Generate random nickname
    Gateway ->> Profile: Upsert user profile
    Gateway ->> UI: Response mungchi token
```

## Sign in with cookie
```mermaid
sequenceDiagram
    participant UI
    participant Gateway

    UI ->> Gateway: POST /tokens/verify
    Gateway ->> UI: Response verified token body
```