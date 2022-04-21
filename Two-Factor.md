# Two Factor

This resource is to make the system safer, wherein certain actions, will be sent a verification code to the defined provider by the user (for now the available providers are `SMS` and `mail`), and before confirmation, the action won't be executed.

`Send:`

```http
POST /api/v1/auth/two-factor/send
```

`Verify:`

```http
GET /api/v1/auth/two-factor/verify
```

 **PS:** On `verify` the code sent, should be provided in the request body.
