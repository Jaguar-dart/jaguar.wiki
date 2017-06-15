`multipart/form-data` is usually used to upload forms with file fields. Jaguar has built-in support to parse HTTP requests with content type `multipart/form-data`. `bodyAsFormData` method on `Request` object parses the body and returns form-data as `Map<String, FormField>`.

**Example:**
```dart
@Post(path: '/book/')
Future<Response<String>> updateBook(Context ctx) async {
  Map<String, FormField> = await ctx.req.bodyAsFormData();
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
@Post(path: '/book/')
Future<Response<String>> updateBook(Context ctx) async {
  Map<String, FormField> = await ctx.req.bodyAsFormData();
  
  ...
}
```

> TODO