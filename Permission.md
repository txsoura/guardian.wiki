Permission has the following structure:

```text
{
  id                  : bigInt
  name                : string|unique
  model        : string
  description         : string
  timestamps            : timestamps
  softDeletes                :timestamp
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