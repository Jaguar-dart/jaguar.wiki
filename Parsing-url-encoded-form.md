Jaguar has built-in support to parse HTTP requests with content type `application/x-www-form-urlencoded`. [`bodyAsUrlEncodedForm`][Doc::Request::bodyAsUrlEncodedForm] method on [`Context`][Doc::Context] object parses the body and returns the form as `Map<String, String>`.

```dart
server.post('/api/contact/add', (ctx) async {
  final Map<String, String> map = await ctx.bodyAsUrlEncodedForm(); // The magic!
  // TODO ...
});
```

# Example projects

1. [form_data](https://github.com/jaguar-examples/form_example)  
Example showcasing usage of x-www-form-urlencoded in Jaguar.

# What's next?

In the [next article](https://github.com/Jaguar-dart/jaguar/wiki/Parsing-Multipart-form), learn how to decode Multipart forms using Jaguar.

[Doc::Context]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.context/Context-class.html
[Doc::Request]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.http.request/Request-class.html
[Doc::Request::bodyAsUrlEncodedForm]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.context/Context/bodyAsUrlEncodedForm.html