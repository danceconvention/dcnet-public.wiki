# General

All mobile endpoints (except auth endpoint) require authenticated session. To set up authenticated session you need to obtain session token and pass it using `dcnetauth` cookie.

## Mobile APIv1

Mobile APIv1, previously available at URL prefix `/eventdirector/rest/mobile`, is no longer supported. All v1 endpoints will return HTTP 404. If you consider using our API, you must switch to v2 (see below).

## Mobile APIv2

API documentation is [available via Swagger](https://danceconvention.net/eventdirector/en/apidocs).

### Authentication

All API endpoints are secured and require a valid server session. Session ID is obtained using authentication endpoint and must be passed to endpoints using either:
- **dcnetauth** cookie: `Cookie: dcnetauth=your-session-id`
- **X-Dcnet-Auth** HTTP header: `X-Dcnet-Auth: your-session-id`
