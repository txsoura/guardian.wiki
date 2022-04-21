Two Factor Recovery has the following structure:

```php
{
  id: int,
  used: boolean,
  code: string,
  user_id: int,
  user: User,
  created_at: dateTime,
  updated_at: dateTime,
  deleted_at: dateTime,
}
```

The `User`  is an object, their format can be found on their documentation page.


