`multipart/form-data` is usually used to upload forms with file fields. Jaguar has built-in support to parse HTTP requests with content type `multipart/form-data`. [`bodyAsFormData`][Doc::Request::bodyAsFormData] method on [`Request`][Doc::Request] object parses the body and returns form-data as `Map<String, FormField>`.

**Example:**
```dart
@Post(path: '/book/')
Future<Response<String>> updateBook(Context ctx) async {
  Map<String, FormField> body = await ctx.req.bodyAsFormData();
  ...
}
```

## Form fields

`bodyAsFormData` can decode form-data fields in 3 ways:

1. `StringFormField` 
Field has `String` value
2. `BinaryFileFormField` 
Field has `Stream<List<int>>` value
3. `TextFileFormField`
Field has `Stream<String>` value

**Example:**
```dart
@Post(path: '/upload/')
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

[Doc::Request]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/Request-class.html
[Doc::Request::bodyAsFormData]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/Request/bodyAsFormData.html