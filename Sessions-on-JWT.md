Package [jaguar_session_jwt](https://pub.dartlang.org/packages/jaguar_session_jwt) provides:

1. `SessionManager` to parse and store sessions from JWT
2. `JwtConfig` to configure
  1. Claims to issue a token
  2. `HMAC private key` to issue and verify tokens
3. `JwtValidationConfig` to validate a token received

# Using Jwt Session manager

To store sessions as JWT instead of default Jaguar sessions, replace the default `JaguarSessionManager` with an instance of  `JwtSession` in `Jaguar` using `sessionManager` parameter of constructor:

```dart
main() async {
  final server = Jaguar(sessionManager: JwtSession(jwtConfig));
  // add routes here
  await server.serve();
}
```

> TODO

# What's next?

> TODO