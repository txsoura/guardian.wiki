# Login

There are two possibles types of login:

> Conventional

 This is the conventional API login, where should be provided a registered `email` & `password` in the request body.

> Social

This is an OAuth login, where you can login with an existing social media or service account such as Google, Apple, Facebook, and others.

`Conventional:`

```http
POST /api/v1/auth/login
```

`Social:`

```http
GET /api/v1/auth/{provider}
```

 `Provider` is the social media or service name, for now, the available ones are `facebook` and `google`.



This is the excepted response when a login is made successfully:

### Response

```json
{
    "message": "User logged in",
    "access_token": 		 "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9wcGItZ3VhcmRpYW4uaGVyb2t1YXBwLmNvbVwvYXBpXC92MVwvYXV0aFwvbG9naW4iLCJpYXQiOjE2MTc5NzM1NDYsImV4cCI6MTYxODAwMjM0NiwibmJmIjoxNjE3OTczNTQ2LCJqdGkiOiJEeTV0Y0ZhVVVvUU5yN0EwIiwic3ViIjoxLCJwcnYiOiIyM2JkNWM4OTQ5ZjYwMGFkYjM5ZTcwMWM0MDA4NzJkYjdhNTk3NmY3In0.zCa_DQS7awBRdJwZJbt6TndXY39D-OLZ1Exr29XP0Iw",
    "token_type": "bearer",
    "expires_in": 28800
}
```

**PS:** When the two factors are enabled, this successful `response` will only appear after factor confirmation.