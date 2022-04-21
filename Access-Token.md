Access Token has the following structure:

```php
{
  id: int,
  name: string,
  token: string,
  expiration: dateTime,
  last_used_at: dateTime,
  user_id: int,
  user: User,
  abilities: json,
  created_at: dateTime,
  updated_at: dateTime,
  deleted_at: dateTime
}
```

The `User` is an object, their format can be found on their documentation page.

## Routes

Bellow the `access token` route list:

| METHOD    | URI             | NAME           |
| --------- | --------------- | -------------- |
| GET HEAD  | /me/tokens      | tokens.index   |
| POST      | /me/tokens      | tokens.store   |
| GET HEAD  | /me/tokens/{id} | tokens.show    |
| PUT PATCH | /me/tokens/{id} | tokens.update  |
| DELETE    | /me/tokens/{id} | tokens.destroy |



### Response

```json
{
  "id": 1,
  "name": "12345678",
  "token": "$2y$10$VVUEOC7Vs0QXbRKdiJeHneEfIOvkiQzq4FhkiOgT7u0oqnzrNHL9C",
  "abilities": "12345678",
  "expiration": "2021-01-19T00:00:00.000000Z",
  "last_used_at": "2021-03-30T14:11:03.000000Z",
  "created_at": "2021-04-08T19:52:46.000000Z",
  "updated_at": "2021-04-08T19:52:46.000000Z",
  "deleted_at": null
}
```

