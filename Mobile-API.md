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
Dance events available to active user (i.e. user is either registered for the event, or owns event, or has staff permissions for the event).
* Endpoint: `GET /eventdirector/rest/mobile/events`
* Response
```json
[
    {
        "id": 12345678,
        "name": "WCS & Zouk Champs 2017",
        "startDate": "2017-02-23T00:00:00.000+0000",
        "endDate": "2017-02-27T00:00:00.000+0000",
        "websiteUrl": "http://event.website.url/",
        "description": "Event description",
        "location": "Event location",
        "currency": "RUB"
    },
```

# Event registration
## Event permissions
Retrieve an array of event permission for current user
* Endpoint: `GET/eventdirector/rest/mobile/event/{event_id}/permissions`
* Response: `[ { permission: "EVENT_OWNER" }, ... ]`

## Search for registration
Search for registration
* Endpoint: `GET /eventdirector/rest/mobile/event/{event_id}/search?q=search_text`
* Response: array of event signups (see below)

## Event signup information
Retrieve event signup information
* Endpoint: `GET /eventdirector/rest/mobile/event/{event_id}/signup/{user_id}`
* Response:
```json
{
    "eventId": 12345,
    "participantId": 789109,
    "bibNumber": 666,
    "participantName": "Firstname Lastname",
    "amountPaid": 220,
    "amountOwed": 0,
    "amountInvoiced": 220,
    "selectedPass": "Weekend Pass [RUB 270.00]",
    "contestSignups": [
            {
                "contestId": 541441,
                "contestName": "WSDC Novice WCS Jack-N-Jill",
                "partnerName": null,
                "participantId": 459923,
                "eventId": 541940,
                "divisionType": "RANDOM_PARTNER",
                "role": "FOLLOWER"
            },
            {
                "contestId": 541444,
                "contestName": "Novice WCS Strictly Swing",
                "partnerName": "James Patrick",
                "participantId": 459923,
                "eventId": 541940,
                "divisionType": "OPEN_COUPLE",
                "role": "FOLLOWER"
            },
            {
                "contestId": 542074,
                "contestName": "BSDC Novice Zouk Jack-N-Jill",
                "partnerName": null,
                "participantId": 459923,
                "eventId": 541940,
                "divisionType": "RANDOM_PARTNER",
                "role": "FOLLOWER"
            },
            {
                "contestId": 542110,
                "contestName": "Amateur Zouk Showcase Routine",
                "partnerName": "David Phan",
                "participantId": 459923,
                "eventId": 541940,
                "divisionType": "PERM_COUPLE",
                "role": "FOLLOWER"
            }
    ],
    "availableStateTransitions": [
        "APPROVED",
        "CANCELLED"
    ],
    "status": "PAID",
    "attended": false
}
```

## Update signup state
Update signup state (check `availableStateTransitions` for registration for eligible values)
* Endpoint: `POST /eventdirector/rest/mobile/event/{event_id}/signup/{user_id}/state
* Contents: `{ targetState: "STATE_NAME" }`
* Response: event signup info (see above)

## Update attendance status
Toggle attendance status for specified user (attended/not attended). Doesn't require any input.
* Endpoint: `POST /eventdirector/rest/mobile/event/{event_id}/signup/{user_id}/toggleattendance`
* Contents: none
* Response: event signup info (see above)

## Record payment 
Record payment for participant
* Endpoint: `POST /eventdirector/rest/mobile/event/{event_id}/payment`
* Contents: `{ eventId: 12345, participantId: 34876234, paymentAmount: 1234.56, comment: "comment" }`
* Response: event signup info (see above)

# Competitions
## Get competitions list
Get list of available competitions
* Endpoint: `GET /eventdirector/rest/mobile/event/{event_id}/contests`
* Response:
```json
[
    {
        "id": 541441,
        "name": "WSDC Novice WCS Jack-N-Jill",
        "divisionType": "RANDOM_PARTNER",
        "eventId": 541940
    },
    {
        "id": 541442,
        "name": "WSDC Intermediate WCS Jack-N-Jill",
        "divisionType": "RANDOM_PARTNER",
        "eventId": 541940
    },
...
]
```

## Retrieve competitors list for specific contest
Retrieve list of competitors for specified competition
* Endpoint: `GET /eventdirector/rest/mobile/event/{event_id}/contest/{contest_id}/competitors`
* Response:
```json
[
    {
        "firstName": "first",
        "lastName": "last",
        "participantName": "first last",
        "cityAndState": "city",
        "country": "AU",
        "partnerName": null,
        "partnerCity": null,
        "partnerCountry": null,
        "registrationDate": "2016-06-16T15:28:09.138+0000",
        "participantId": 459923,
        "bibNumber": 200,
        "role": "FOLLOWER",
        "eventName": "WCS & Zouk Champs 2017",
        "contestName": "WSDC Novice WCS Jack-N-Jill",
        "teamName": null,
        "eventId": 541940,
        "checkedIn": false,
        "contestId": 541441,
        "signupStatus": "PAID"
    },
...
]
```

## Search for competitor
* Endpoint: `GET /eventdirector/rest/mobile/event/{event_id}/contest/{contest_id}/search?q={search_text}`
* Response: same as competitor list
* Note: you can search for the part of bib number, or first name, or last name. Transliteration of cyrillic names is supported implicitly.

## Checkin competitor for specific contest
Check in specified participant for the competition. Returns contest entrance information.
* Endpoint: `POST /eventdirector/rest/mobile/event/{event_id}/contest/{contest_id}/checkin`
* Contents: `{ participantId: 12345, bibNumber: 234, checkinAll: true }`
* Response: `{ bibNumber: 234, entranceId: 7892340, participantName: "Firstname Lastname" }`
* Note: `checkinAll` parameter is ignored; there's another endpoint for checkin in for all available competitions.

## Checkin competitor for all available contests
Check in specified participant for all all competitions currently in "check-in" state
* Endpoint: `POST /eventdirector/rest/mobile/event/{event_id}/activecontests/checkin`
* Contents: same as above
* Response: array of contest entrances checked in.
