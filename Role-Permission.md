Role Permission has the following structure:

```text
{
  id                  : bigInt
  acl_role_id                : Role
  acl_role_permission_id         : Permission
  timestamps            : timestamps
  softDeletes                :timestamp
}
```

## Routes

Bellow the `role permission` route list:

| METHOD    | URI                          | NAME                      |
| --------- | ---------------------------- | ------------------------- |
| GET HEAD  | /roles/{id}/permissions      | roles.permissions.index   |
| POST      | /roles/{id}/permissions      | roles.permissions.store   |
| DELETE    | /roles/{id}/permissions/{id} | roles.permissions.destroy |