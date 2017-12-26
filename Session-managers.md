[`SessionManager`][Doc::SessionManager] are responsible for parsing, loading and saving the session data into the session store. An instance of [`Jaguar`][Doc::Jaguar] server has exactly one global instance of `SessionManager`. This instance is responsible for:

1. Parsing the session from the request
2. Loading the session from back-end (if there exists one)
3. Writing back the updates session data at the end of the request chain

The `SessionManager` for a `Jaguar` server can be initialized during the construction of `Jaguar` object using [`sessionManager`][Doc::Jaguar::sessionManager] named parameter. By default, [`CookieSessionManager`][Doc::CookieSessionManager] is used.

```dart
import 'package:jaguar_session_jwt/jaguar_session_jwt.dart';

main() async {
  final jaguar = new Jaguar(sessionManager: new JwtCookieSession(jwtConfig));
  jaguar.addApiReflected(new LibraryApi());
  await jaguar.serve();
}
```
[Doc::CookieSessionManager]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/CookieSessionManager-class.html
[Doc::Jaguar]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/Jaguar-class.html
[Doc::SessionManager]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/SessionManager-class.html
[Doc::Jaguar::sessionManager]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/Jaguar/sessionManager.html

# Session storage

## On HTTP request
The session data can either be stored in request cookies or headers itself. This is simpler to get going and doesn't need any backend database.

## On the server
Alternatively, session identifier can be stored on request cookies or headers, while the actual session data is stored in Dart Map or a database (ex: MongoDb, PostgreSQL, Reddis, etc).

# SessionManager

`SessionManager` is responsible for:
1. Parsing session identifier & information from the HTTP request
2. Writing session identifier & information to HTTP response
3. Loading and storing session data from session store

## Parsing and writing response

### Parsing

`parseRequest` parses the request and obtains the session information provided the `Request` object. Usually called
before route handler execution, authenticator and authorizer, so that parsed data is available for further use.

### Writing response

`writeResponse` writes session information to the provided `Response` object. Usually called at the end of the route
chain.

## Managing session

This section explains how to create, update and delete a session.

### Creating session

`createSession` creates a new session with given session data. *Might* delete the existing session if it had any.

### Update session

`updateSession` updates the existing session by adding the provided key-value pair to the output session information.

### Delete session

`deleteSession` deletes the existing session.

## Accessing session values

### InValue

**InValues** are read-only key-value session data that are parsed from the request. InValues can be accessed using
`getInValue` method or `inValues` member.

### Out value

**OutValues** is the new session data that will be written to the response. OutValues can be accessed using `outValues`
member.