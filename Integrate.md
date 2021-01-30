Integrate is an option to integrate the guardian with other applications as a microservice in the same major ecosystem, where the connected applications have total control of guardian resources without restrictions.
All Integrate routes start with the `/app/token` prefix, where `app` is the registered app prefix in services & `token` is the generated app token in `.env`.

## Welcome 
This route is used to test the app & see the version

```http
GET /app/token/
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

All private API routes require a bearer token in the header.

```http
GET /api/v1/addresses
```

|      Header     |   Type   |      Value       |                     Description                |
|      :---       |   :---   |       :---       |               :---                             |
| `Authorization` | `string` | Bearer {{token}} | **Required**. Your bearer authentication token |
<br/>

## Authorization (ACL)
The authorization is checked automatically in all named routes, according to defined in role permissions.