Address have the following structure:

```text
{
  id                  : bigInt
  name                : string
  email        : int
  email_verified_at         : int
  password        : string
  status      : string
  role_id            : Role
  rememberToken              : City
  timestamps            : timestamps
  softDeletes                :timestamp
}
```

The `city` is a object, their format can be found at their documentation page.

**P.S**: The `user` is a dynamically object, to allow any users table according to your preference. 

## Routes

Bellow the `address` route list:

| METHOD    | URI                   | NAME              |
| --------- | --------------------- | ----------------- |
| GET HEAD  | api/v1/addresses      | addresses.index   |
| POST      | api/v1/addresses      | addresses.store   |
| GET HEAD  | api/v1/addresses/{id} | addresses.show    |
| PUT PATCH | api/v1/addresses/{id} | addresses.update  |
| DELETE    | api/v1/addresses/{id} | addresses.destroy |