Role Permission has the following structure:

```php
{
  id: int,
  acl_role_id: int,
  acl_role: Role,
  acl_role_permission_id: int,
  acl_role_permission: Permission,
  created_at: dateTime,
  updated_at: dateTime,
  deleted_at: dateTime
}
```

The `Role` and `Permission` are objects, their format can be found on their documentation page.

## Routes

Bellow the `role permission` route list:

| METHOD   | URI                          | NAME                      |
| -------- | ---------------------------- | ------------------------- |
| GET HEAD | /roles/{id}/permissions      | roles.permissions.index   |
| POST     | /roles/{id}/permissions      | roles.permissions.store   |
| DELETE   | /roles/{id}/permissions/{id} | roles.permissions.destroy |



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

