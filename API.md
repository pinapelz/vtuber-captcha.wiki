Below are the current API endpoints supported:
[Authenticating Against the API](placeholder)

## `/affiliation/<org>`
Returns a captcha asking user to identify which of the VTubers are affiliated with a particular organization or group

**Path Parameters**
- `<org>`: Refer to organization page for a list of supported terms
**Query Parameters**
- `server_auth`: false if answers to captcha should be sent to response, true if you would like the API to store the answer and authenticate against it. 
    - Default: `false`
    - Enums: `true, false`

