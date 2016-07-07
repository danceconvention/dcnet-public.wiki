# General

All mobile endpoints (except auth endpoint) require authenticated session. To set up authenticated session you need to obtain session token and pass it using `dcnetauth` cookie.

# Authentication

## Authenticate using cleartext password
* Endpoint: `POST /eventdirector/rest/mobile/auth`
* Contents: `{ username: "username", password: "password" }`
* Response: `{ sessionId: "sessionId", role: "auth_role" }`

Note: you can also use `dcnetauth` cookie directly from response headers.

# User information
## Profile
Currently active user profile
* Endpoint: `GET /eventdirector/rest/mobile/profile`
* Response: 
```json
{
    "id": 123,
    "firstName": "Darth",
    "lastName": "Vader",
    "email": "darthvader@deathstar.com",
    "role": "ADMIN",
    "preferredLang": "en"
}
```
## Events

# Event registration
## Event permissions
## Search for registration
## Event signup information
## Update signup state
## Update attendance status
## Record payment

# Competitions
## Get competitions list
## Checkin competitor for specific contest
## Checkin competitor for all available contests
## Retrieve competitors list for specific contest
## Search for competitor
