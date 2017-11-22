# OAuth2 
## get token 
GET or POST http://localhost:9096/oauth2/token
Header Content-Type: application/x-www-form-urlencoded

`client_id:1`
`client_secret:ns4IbpusSR+sXB0QRsoR1ze5KisuvZPwBde3EBEMCmeCiBZuf755aIOk8umzyp9IT1IdDORkNFzBrslneRScFA==`
`scope:read`
`password:test`
`grant_type:password`
`username:test`

Result:
{
    "access_token": "GWHUY5WJN8G5AQZ7KSTPKA",
    "expires_in": 7200,
    "refresh_token": "LVZK-OT5VHCWHVQ9XQ6G2A",
    "scope": "read",
    "token_type": "Bearer"
}

verify token
http://localhost:9096/api/authorize
Headres
Authorization: Bearer KREDO52TPSSDVIWAFGCJTQ
Result:
{
    "ClientID": "1",
    "UserID": "",
    "RedirectURI": "",
    "Scope": "read write",
    "Code": "",
    "CodeCreateAt": "0001-01-01T00:00:00Z",
    "CodeExpiresIn": 0,
    "Access": "KREDO52TPSSDVIWAFGCJTQ",
    "AccessCreateAt": "2017-11-22T22:16:13.001873+06:00",
    "AccessExpiresIn": 7200000000000,
    "Refresh": "",
    "RefreshCreateAt": "0001-01-01T00:00:00Z",
    "RefreshExpiresIn": 0
}

install go get github.com/parkhomchik/oauth2

install postgres
