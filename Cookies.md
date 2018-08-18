## Reading cookies from request

Cookies sent by the client can be read from the request using [`cookies`][Jaguar::Context::cookies] member of [`Context`][Jaguar::Context] object. It exposes cookies as a `Map` of cookie name to `Cookie`.

```
String token = ctx.cookies['token']?.value;
```

## Setting cookie to response

A new cookie can be set or an old cookie updated using [`cookies`][Jaguar::Response::cookies] member of [`Response`][Jaguar::Response] object. It exposes cookies as a list of `Cookies`.

```
ctx.response.cookies.add(Cookies('token', token));
```