Permission has the following structure:

```php
{
  id: int,
  name: string,
  model: string,
  description: string,
  created_at: dateTime,
  updated_at: dateTime,
  deleted_at: dateTime
}
```

## Routes

Bellow the `permission` route list:

| METHOD    | URI               | NAME                |
| --------- | ----------------- | ------------------- |
| GET HEAD  | /permissions      | permissions.index   |
| POST      | /permissions      | permissions.store   |
| GET HEAD  | /permissions/{id} | permissions.show    |
| PUT PATCH | /permissions/{id} | permissions.update  |
| DELETE    | /permissions/{id} | permissions.destroy |



### Response

```json
{
  "id": 1,
  "name": "permissions.index",
  "model": "permission",
  "description": "Show all permissions",
  "created_at": "2021-03-15T01:35:47.000000Z",
  "updated_at": "2021-03-15T01:35:47.000000Z",
  "deleted_at": null
}
```

