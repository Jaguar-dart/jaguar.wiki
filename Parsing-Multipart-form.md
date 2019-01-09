`multipart/form-data` is usually used to upload forms with file fields. Jaguar has built-in support to parse HTTP requests with content type `multipart/form-data`. [`bodyAsFormData`][Doc::bodyAsFormData] method on [`Context`][Doc::Context] object parses the body and returns the form-data as `Map<String, FormField>`.

```dart
Future<Response> updateBook(Context ctx) async {
  Map<String, FormField> body = await ctx.bodyAsFormData();
  ...
}
```

# Form fields

[`bodyAsFormData`][Doc::bodyAsFormData] can decode 3 types of form-data fields:

1. [`StringFormField`][Doc::StringFormField]  
Field has `String` [`value`][Doc::StringFormField::value]
2. [`BinaryFileFormField`][Doc::BinaryFileFormField]  
Field has `Stream<List<int>>` [`value`][Doc::BinaryFileFormField::value]
3. [`TextFileFormField`][Doc::TextFileFormField]  
Field has `Stream<String>` [`value`][Doc::TextFileFormField::value]

# BinaryFileFormField example

```dart
Future<Redirect> upload(Context ctx) async {
  final Map<String, FormField> formData = await ctx.bodyAsFormData();
  final BinaryFileFormField pic = formData['pic'];
  await pic.writeTo('bin/data/' + pic.filename);
  return Redirect(Uri.parse("/"));
}
```

# Example projects

1. [Upload files](https://github.com/jaguar-examples/upload_file)  
Example showing how to leverage `bodyAsFormData` and `BinaryFormField` to upload files to the server.

# What's next?

In the [next article](https://github.com/Jaguar-dart/jaguar/wiki/Sessions), we will learn about Sessions and managing sessions in Jaguar.

[Doc::Context]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.context/Context-class.html
[Doc::bodyAsFormData]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.context/Context/bodyAsFormData.html
[Doc::StringFormField]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.http.request/StringFormField-class.html
[Doc::BinaryFileFormField]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.http.request/BinaryFileFormField-class.html
[Doc::TextFileFormField]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.http.request/TextFileFormField-class.html
[Doc::StringFormField::value]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.http.request/StringFormField/value.html
[Doc::BinaryFileFormField::value]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.http.request/BinaryFileFormField/value.html
[Doc::TextFileFormField::value]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.http.request/TextFileFormField/value.html