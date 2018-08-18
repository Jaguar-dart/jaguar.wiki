## Reading cookies from request

Cookies sent by the client can be read from the request using [`cookies`][Jaguar::Context::cookies] member of [`Context`][Jaguar::Context] object. It exposes cookies as a `Map` of cookie name to [`Cookie`][Dart:io:Cookie].

```
String token = ctx.cookies['token']?.value;
```

## Setting cookie to response

A new cookie can be set or an old cookie updated using [`cookies`][Jaguar::Response::cookies] member of [`Response`][Jaguar::Response] object. It exposes cookies as a list of [`Cookie`][Dart:io:Cookie].

```
ctx.response.cookies.add(Cookies('token', token));
```

[Jaguar::Context]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.context/Context-class.html
[Jaguar::Context::cookies]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.context/Context/cookies.html
[Jaguar::Response]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.response/Response-class.html
[Jaguar::Response::cookies]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.response/Response/cookies.html
[Dart:io:Cookie]: https://api.dartlang.org/dev/2.0.0-dev.63.0/dart-io/Cookie-class.html
