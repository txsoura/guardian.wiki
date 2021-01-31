The API  is an option to provide a guardian backend that can power your single-page application (SPA). All API routes start with the `/api/v1` prefix, where `v1` is the API version.

## Welcome 
This route is used to test the app & see the version

```http
GET /api/v1/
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

### Auth routes

Bellow the `auth` route list:

| METHOD    | URI                 | NAME          |
| --------- | ------------------- | ------------- |
| GET HEAD  | /users              | users.index   |
| POST      | /users              | users.store   |
| GET HEAD  | /users/{id}         | users.show    |
| PUT PATCH | /users/{id}         | users.update  |
| DELETE    | /users/{id}         | users.destroy |
| PUT PATCH | /users/{id}/approve | users.approve |
| PUT PATCH | /users/{id}/block   | users.block   |
<br/>

## Authorization (ACL)
The authorization is checked automatically in all named routes, according to defined in role permissions.