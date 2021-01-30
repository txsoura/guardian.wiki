The Access Token is an option that offers a token that will be consumed by third parties. All Access Token routes start with the `/access/tokens/v1` prefix, where `v1` is the Access Token version.

## Welcome 
This route is used to test the app & see the version

```http
GET /access/tokens/v1/
```

### Response
```javascript
 {
   "name":"app name",
   "version":"0.12.11.1",
   "locale":"pt"
 }
```
<br/>

## Authentication

All Access Token routes require a token in the header.

```http
GET /access/tokens/v1/addresses
```

|      Header     |   Type   |      Value       |                     Description                |
|      :---       |   :---   |       :---       |               :---                             |
| `Authorization` | `string` | {{access_token}} | **Required**. Your access token |
<br/>

## Authorization (ACL)
The authorization is checked automatically in all routes, according to defined in token abilities.