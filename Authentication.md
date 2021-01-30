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

## Includes 

Whenever the `include` parameter is passed, the requested type will be included in the response object.

```http
GET api/v1/addresses?include=city
```

you can use chaining, in which case cities and states will be added, with another country object aligned.

`include=city.state.country`  

More than one include can be combined using the comma `(,)` to separate

`include=city.state.country,users`  

**P.S**: Remember that whenever the include is in the singular, it will be a simple object, when in the plural an array will be passed.
<br/>

## Translation

The default app language is `en`, and has available `['en','pt']` with possibility to add more. To change the language, you must make a request with a `Locale` header.

```http
GET /api/v1/addresses
```

|  Header  |   Type   | Value |                        Description                   |
| :--- |   :---   |  :--- |  :---  |
| `Locale` | `string` |   pt  | This a option feature, you must provide `en` or `pt` |
<br/>

## Responses

Many API endpoints return the JSON representation of the resources created or edited. However, if an invalid request is submitted, or some other error occurs, returns a JSON response in the following format:

```javascript
{
  "message" : string,
  "error" : string,
  "errors": json
  "data"    : string
}
```

The `message` attribute describes if the transaction was successful or not.

The `error`  attribute contains a message commonly used to indicate errors.

The `errors`  attribute contains a JSON commonly used to indicate validations errors.

The `data` attribute contains any other metadata associated with the response. This will be an escaped string containing JSON data.
<br/>

## Status Codes

API returns the following status codes:

| Code |           Status        |       Description                                                                               |
| :--- | :--- | :--- |
|  200 |          `OK`           | OK                                                                                              |
|  201 |        `CREATED`        | Created successfully                                                                            |
|  202 |       `ACCEPTED`        | Updated successfully                                                                            |
|  204 |       `NO CONTENT`      | Deleted successfully                                                                            |
|  400 |      `BAD REQUEST`      | The server cannot process the request due to a client error (example: malformed request syntax) |
|  401 |      `UNAUTHORIZED`     | Not logged in, no token, expired or invalid token                                               |
|  403 |        `FORBIDEN`       | Logged in, but without permisson                                                                |
|  404 |       `NOT FOUND`       | Route, url or model not found                                                                   |
|  405 |   `METHOD NOT ALLOWED`  | Url exists, but not verb that you are going through (example: POST on the GET route)            |
|  422 |  `UNPROCESSABLE ENTITY` | Validation error                                                                                |
|  429 |     `TO MANY REQUEST`   | Too many requests in a short time                                                               |
|  500 | `INTERNAL SERVER ERROR` | Internal server erro                                                                            |
|  502 |      `BAD GATEWAY`      | When the server has an error, usually when it gave space limit, ram, nginx off                  |
|  503 |  `SERVICE UNAVAILABLE`  | Webservice has been shut down                                                                   |
|  504 |    `GATEWAY TIMEOUT`    | Took longer than the configured execution time limit                                            |

