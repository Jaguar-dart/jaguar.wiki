A `Request` object is a per-request object that encapsulates the data sent from the client. Some of the important attributes of a `Request` object are:

1. `uri`: The request uri/path of the request
2. `method`: The HTTP method of the request
3. Body accessor methods
4. `headers`: The HTTP headers of the request
5. `cookies`: The cookies sent with the request
6. `session`: The session object of the request

## Request path and method

The path and method of the request are exposed through `uri` and `method` members of the `Request` object respectively.

Given the following route:

```dart
  server.get('/hello', (Context ctx) {
    print(ctx.req.uri);
    print(ctx.req.method);
    return 'Hello world!';
  });
```

a HTTP request with path `http://localhost:8080/hello?key1=value1&key2=value2` and method `GET` would print:

> /hello?key1=value1&key2=value2
> GET

## Body accessor method

Jaguar provides simple oneliner methods to access body of the HTTP request in various useful forms.

### JSON requests

> TODO

### URL encoded Form requests

> TODO

### Multipart form requests

> TODO

## Headers

> TODO

## Cookies

> TODO

## Session

> TODO