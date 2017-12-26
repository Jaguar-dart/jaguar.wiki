`multipart/form-data` is usually used to upload forms with file fields. Jaguar has built-in support to parse HTTP requests with content type `multipart/form-data`. [`bodyAsFormData`][Doc::Request::bodyAsFormData] method on [`Request`][Doc::Request] object parses the body and returns form-data as `Map<String, FormField>`.

```dart
Future<Response<String>> updateBook(Context ctx) async {
  Map<String, FormField> body = await ctx.req.bodyAsFormData();
  ...
}
```

# Form fields

[`bodyAsFormData`][Doc::Request::bodyAsFormData] can decode 3 types of form-data fields:

1. [`StringFormField`][Doc::StringFormField]  
Field has `String` [`value`][Doc::StringFormField::value]
2. [`BinaryFileFormField`][Doc::BinaryFileFormField]  
Field has `Stream<List<int>>` [`value`][Doc::BinaryFileFormField::value]
3. [`TextFileFormField`][Doc::TextFileFormField]  
Field has `Stream<String>` [`value`][Doc::TextFileFormField::value]

# BinaryFileFormField example

```dart
Future<Response<String>> upload(Context ctx) async {
  Map<String, FormField> body = await ctx.req.bodyAsFormData();
  if(body['file'] is! BinaryFormField) {
    throw new Exception("Invalid data submitted!");
  }
  final BinaryFormField fileField = body['file'];
  // Save the file
  File file = new File('bin/data/' + fileField.filename);
  IOSink sink = file.openWrite();
  await sink.addStream(fileField.value);
  await sink.close();
  ...
}
```

# Example projects

1. [Upload files](https://github.com/jaguar-examples/upload_file)  
Example showing how to leverage `bodyAsFormData` and `BinaryFormField` to upload files to the server.

# What's next?

In the [next article](), we will learn about Sessions and managing sessions in Jaguar.

[Doc::Request]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/Request-class.html
[Doc::Request::bodyAsFormData]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/Request/bodyAsFormData.html
[Doc::StringFormField]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/StringFormField-class.html
[Doc::BinaryFileFormField]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/BinaryFileFormField-class.html
[Doc::TextFileFormField]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/TextFileFormField-class.html
[Doc::StringFormField::value]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/StringFormField/value.html
[Doc::BinaryFileFormField::value]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/BinaryFileFormField/value.html
[Doc::TextFileFormField::value]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/TextFileFormField/value.html