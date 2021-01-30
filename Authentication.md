Guardian has the three (3) types of authentication bellow:

# API
## Welcome 
This routes, are used to test the app & see the app version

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

## Authorization

All private API routes require a bearer token in header.

```http
GET /api/v1/addresses
```

|      Header     |   Type   |      Value       |                     Description                |
|      :---       |   :---   |       :---       |               :---                             |
| `Authorization` | `string` | Bearer {{token}} | **Required**. Your bearer authentication token |
<br/>


# Access token
## Welcome 
This routes, are used to test the app & see the app version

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

## Authorization

All private API routes require a bearer token in header.

```http
GET /api/v1/addresses
```

|      Header     |   Type   |      Value       |                     Description                |
|      :---       |   :---   |       :---       |               :---                             |
| `Authorization` | `string` | Bearer {{token}} | **Required**. Your bearer authentication token |
<br/>

# Integrate
## Welcome 
This routes, are used to test the app & see the app version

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

## Authorization

All private API routes require a bearer token in header.

```http
GET /api/v1/addresses
```

|      Header     |   Type   |      Value       |                     Description                |
|      :---       |   :---   |       :---       |               :---                             |
| `Authorization` | `string` | Bearer {{token}} | **Required**. Your bearer authentication token |
<br/>