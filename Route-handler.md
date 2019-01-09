A [RouteHandler][Doc::RouteHandler] is a function, method or closure that processes an incoming HTTP [`Request`][Doc::Request] and returns the [`Response`][Doc::Response]. The prototype of [route handler][Doc::RouteHandler] is:

```dart
typedef FutureOr<dynamic> RouteHandler(Context ctx);
```

The [`Context`][Doc::Context] encapsulates the entire context of a HTTP request. Among other things, it exposes the HTTP [`Request`][Doc::Request] as member [`req`][Doc::Context::req].

Here is an example of adding a simple route handler function to Jaguar server at HTTP path `/hello`:

```dart
import 'package:jaguar/jaguar.dart';

main() async {
  final server = Jaguar(); // Serves the API at localhost:8080 by default
  // Add a route handler for 'GET' method at path '/hello'
  server.get('/hello', (Context ctx) => 'Hello world!');
  await server.serve();
}
```

Note that the return type of the route handler is `dynamic` and not the expected [`Response`][Doc::Response]. This is because, in cases where the return value is not [`Response`][Doc::Response], Jaguar will automatically build a `Response` object from the returned value. 

# What's next?

In this article, we saw how to invoke a route handler when the request uri exactly matches `/hello`. 

In the [next article](https://github.com/Jaguar-dart/jaguar/wiki/Powerful-path-matching), *Path matching*, we will learn to take advantage of Jaguar's powerful path matching techniques to invoke route handlers based on regular expressions and globs.

[Doc::Request]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.http.request/Request-class.html
[Doc::Response]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.response/Response-class.html
[Doc::Context]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.context/Context-class.html
[Doc::Context::Req]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.context/Context/req.html
[Doc::RouteHandler]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.mux/RouteHandler.html