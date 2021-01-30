Role has the following structure:

```text
{
  id                  : bigInt
  name                : string|unique
  description         : string
  timestamps            : timestamps
  softDeletes                :timestamp
}
```

## Routes

Bellow the `role` route list:

| METHOD    | URI         | NAME          |
| --------- | ----------- | ------------- |
| GET HEAD  | /roles      | roles.index   |
| POST      | /roles      | roles.store   |
| GET HEAD  | /roles/{id} | roles.show    |
| PUT PATCH | /roles/{id} | roles.update  |
| DELETE    | /roles/{id} | roles.destroy |