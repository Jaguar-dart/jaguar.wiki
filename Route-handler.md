A Route handler is a function or method that processes an incoming HTTP [`Request`][] and send back the resulting [`Response`][]. To achieve this, the function prototype of route handler is of the form:

```dart
typedef FutureOr<dynamic> RouteFunc(Context ctx);
```