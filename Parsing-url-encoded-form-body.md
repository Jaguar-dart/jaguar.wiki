Jaguar has built-in support to parse HTTP requests with content type `application/x-www-form-urlencoded`. `bodyAsUrlEncodedForm` method on `Request` object parses the body and returns URL encoded form as `Map<String, String>`.

**Example:**
```dart
@Post(path: '/book/')
Future<Response<String>> updateBook(Context ctx) async {
  Map<String, String> body = await ctx.req.bodyAsUrlEncodedForm();
  String name = body['name'];
  ...
}
```