[`SessionManager`][Doc::SessionManager] is responsible for parsing, loading and saving the session data into the session store. An instance of [`Jaguar`][Doc::Jaguar] server has exactly one global instance of `SessionManager`. This instance is responsible for:

1. Parsing the session from the request
2. Loading the session from back-end (if there exists one)
3. Writing back the updated session data at the end of the request chain

# Configuration

The `SessionManager` of a `Jaguar` server can be initialized during the construction of `Jaguar` object using [`sessionManager`][Doc::Jaguar::sessionManager] named parameter. By default, [`CookieSessionManager`][Doc::CookieSessionManager] is used.

```dart
import 'package:jaguar_session_jwt/jaguar_session_jwt.dart';

main() async {
  final jaguar = new Jaguar(sessionManager: new JwtCookieSession(jwtConfig));
  jaguar.addApiReflected(new LibraryApi());
  await jaguar.serve();
}
```

# Extendable session infrastructure

This enables adding custom session back-ends by implementing `SessionManager` interface. A few such interfaces already exists to make developer's life easier:

1. [Cookie sessions][Doc::CookieSessionManager]
2. [JWT sessions stored on Cookie](https://www.dartdocs.org/documentation/jaguar_session_jwt/latest/jaguar_session/JwtCookieSession-class.html)
3. [JWT sessions stored on authorization header](https://www.dartdocs.org/documentation/jaguar_session_jwt/latest/jaguar_session/JwtHeaderSession-class.html)
4. [MongoDB as session store](https://www.dartdocs.org/documentation/jaguar_session_mongo/latest/jaguar_session_mongo/MgoCookieSession-class.html)

In this article, we will explore only `CookieSessionManager`. The remaining `SessionManagers` shall be discussed in upcoming articles.

# CookieSessionManager

`CookieSessionManager` is the default session manager used by Jaguar. It is a stateless session manager since it stores all the data on a cookie. 

`expiry` named argument configures duration after which the session expires. `cookieName` named argument configures cookie on which the session data is stored.

## Security

It provides option to sign and verify session data for security against tampering of session data by the client. This can be configured using `hmacKey` named argument during construction.

```dart
  final String secretKey = "dfgdgerotewrk6ertrew4567656785678ghdfghdf56745674567";
  final jaguar = new Jaguar(sessionManager: new CookieSessionManager(hmacKey: secretKey));
  jaguar.addApiReflected(new LibraryApi());
  await jaguar.serve();
```

# What's next?

In the [next article](https://github.com/Jaguar-dart/jaguar/wiki/JWT-sessions), we will learn how to use JWT tokens for session storage in Jaguar.

[Doc::CookieSessionManager]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/CookieSessionManager-class.html
[Doc::Jaguar]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/Jaguar-class.html
[Doc::SessionManager]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/SessionManager-class.html
[Doc::Jaguar::sessionManager]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/Jaguar/sessionManager.html