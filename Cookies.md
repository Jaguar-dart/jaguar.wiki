## Reading cookies from request

Cookies sent by the client can be read from the request using [`cookies`][Jaguar::Context::cookies] member of [`Context`][Jaguar::Context] object. It exposes cookies as a `Map` of cookie name to [`Cookie`][Dart:io:Cookie].

```dart
String token = ctx.cookies['token']?.value;
```

## Setting cookie to response

A new cookie can be set or an old cookie updated using [`cookies`][Jaguar::Response::cookies] member of [`Response`][Jaguar::Response] object. It exposes cookies as a list of [`Cookie`][Dart:io:Cookie].

```dart
ctx.response.cookies.add(Cookies('token', token));
```

**NOTE:** Request cookies and response cookies are not same thing. Request cookies are read from the request header `Cookie` sent by the client. Response cookies are list of `Cookies` used to set new cookies or update existing cookies using the `Set-Cookie` response header. The client reads the `Set-Cookie` header, updates its cookie store accordingly and sends its cookies using `Cookie` request header in the following requests. More information can be found in [Mozilla developer site](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies).

## Removing a cookie

Due to how cookies work, it is not possible to remove cookies directly. One must either set the cookie to empty or use expires to remove the cookie. [`deleteCookie`][Jaguar::Response::deleteCookie] member of `Response` class does it for you.

For example, to remove a cookie named 'token':

```dart
ctx.response.deleteCookie('token');
```

[Jaguar::Context]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.context/Context-class.html
[Jaguar::Context::cookies]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.context/Context/cookies.html
[Jaguar::Response]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.response/Response-class.html
[Jaguar::Response::cookies]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.response/Response/cookies.html
[Jaguar::Response::deleteCookie]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.response/Response/deleteCookie.html
[Dart:io:Cookie]: https://api.dartlang.org/dev/2.0.0-dev.63.0/dart-io/Cookie-class.html
