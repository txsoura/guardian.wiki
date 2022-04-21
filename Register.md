# Register

As the login, there are two possibles types of registration:

> Conventional

 This is the conventional API login, where should be provided your information such as `name`,  `email` & `password` in the request body.

> Social

This is an OAuth register, where we get `name`, `email` & `avatar`  from existing social media or service accounts such as Google, Apple, Facebook, and others, so can login automatically.

`Conventional:`

```http
POST /api/v1/auth/register
```

`Social:`

```http
GET /api/v1/auth/{provider}
```

 `Provider` is the social media or service name, for now, the available ones are `facebook` and `google`.