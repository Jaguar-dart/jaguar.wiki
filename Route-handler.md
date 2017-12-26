A Route handler is a function or method that processes an incoming HTTP [`Request`][Doc::Request] and sends back the resulting [`Response`][Doc::Response]. 

To achieve this, the prototype of route handler is of the form:

```dart
typedef FutureOr<dynamic> RouteFunc(Context ctx);
```

The [`Context`][Doc::Context] encapsulates the entire context of a HTTP request. Among other things, it contains the [`Request`][Doc::Request] object of the current HTTP request as member [`req`][Doc::Context::req].

Note that the return type of the route handler is not `dynamic` as opposed to the expected [`Response`][Doc::Response]. This is because, in cases where the return value is not [`Response`][Doc::Response], Jaguar will automatically build a `Response` object from the returned value. 

Here is an example of adding a simple route handler function to Jaguar server at route path `/hello`:

```dart
import 'package:jaguar/jaguar.dart';

main() async {
  final server = new Jaguar(); // Serves the API at localhost:8080 by default
  // Add a route handler for 'GET' method at path '/hello'
  server.get('/hello', (Context ctx) => 'Hello world!');
  await server.serve();
}
```

[Doc::Request]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/Request-class.html
[Doc::Response]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/Response-class.html
[Doc::Context]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/Context-class.html
[Doc::Context::Req]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/Context/req.html