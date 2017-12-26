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

Decoding JSON requests can't be simpler than using one of the built-in [`bodyAsJson`][Doc::Request::bodyAsJson], 
[`bodyAsJsonMap`][Doc::Request::bodyAsJsonMap] or [`bodyAsJsonList`][Doc::Request::bodyAsJsonList] methods on 
[`Request`][Doc::Request] object.

```dart
Future<Null> main(List<String> args) async {
  final server = new Jaguar();
  server.post('/api/book', (Context ctx) async {
    // Decode request body as JSON Map
    final Map<String, dynamic> json = await ctx.req.bodyAsJsonMap();
    Book book = new Book.fromMap(json);
    // Encode Map to JSON
    return Response.json(book.toMap());
  });

  await server.serve();
}
```

### URL encoded Form requests

A single line is all it takes to obtain a form as a `Map<String, String>` using method [`bodyAsUrlEncodedForm`][Doc::Request::bodyAsUrlEncodedForm] 
on [`Request`][Doc::Request] object.

```dart
main(List<String> arguments) async {
  final server = new Jaguar(port: 8005);

  server.post('/api/add', (ctx) async {
      final Map<String, String> map = await ctx.req.bodyAsUrlEncodedForm(); // The magic!
      contacts.add(Contact.create(map));
      return Response.json(contacts.map((ct) => ct.toMap).toList());
    });


  await server.serve();
}
```

### Multipart form requests

`bodyAsFormData` method on `Request` object parses and returns multipart forms as `Map`<`String`, `FormField`>.

```dart
  server.post('/upload', (ctx) async {
    final Map<String, FormField> formData = await ctx.req.bodyAsFormData();
    BinaryFileFormField pic = formData['pic'];
    File file = new File('bin/data/' + pic.filename);
    IOSink sink = file.openWrite();
    await sink.addStream(pic.value);
    await sink.close();
    return Response.redirect(Uri.parse("/"));
  });
```

## Headers

> TODO

## Cookies

> TODO

## Session

> TODO