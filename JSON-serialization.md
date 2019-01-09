Decoding JSON request body and writing JSON response are basic tasks of REST APIs. It is for this reason, Jaguar has built-in support for JSON serialization. [`Context`][Doc::Context] and [`Response`][Doc::Response] classes provide methods to make JSON serialization easy to use.

# Decoding JSON request  

[`Context`][Doc::Context] object provides there methods to decode JSON body from the request:  
1. [`bodyAsJsonMap`][Doc::Request::bodyAsJsonMap]
    Deserializes request body into Dart Map
2. [`bodyAsJsonList`][Doc::Request::bodyAsJsonList]
    Deserializes request body into Dart List
3. [`bodyAsJson`][Doc::Request::bodyAsJson]
    Deserializes request body into a [Dart built-in type](https://www.dartlang.org/guides/language/language-tour) depending on the body

```dart
  server.post('/api/book', (Context ctx) async {
    // Decode request body as JSON Map
    final Map<String, dynamic> json = await ctx.req.bodyAsJsonMap();
    Book book = new Book.fromMap(json);
    // TODO ...
  });
```

# Write JSON Response  

The [`Response`][Doc::Response] class has a [`json`][Doc::Response::json] static method that takes a Dart built-in object and returns a `Response<String>` with mime type set to `application/json`. It uses `JSON.encode` internally to encode provided Dart built-in object to JSON string.

```dart
  server.post('/api/book', (Context ctx) async {
    Book book;
    // TODO ...
    // Encode Map to JSON
    return Response.json(book.toMap());
  });
```

# What's next?

In this article, we only discussed serializing and deserializing to Dart built-in types. 

In the [next article](https://github.com/Jaguar-dart/jaguar/wiki/JSON-PODO-serialization), we will learn how to use `jaguar_serializer` package to serialize any PODO Dart object.

[Doc::Context]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.context/Context-class.html
[Doc::Request]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.http.request/Request-class.html
[Doc::Response]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.response/Response-class.html
[Doc::Request::bodyAsJson]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.context/Context/bodyAsJson.html
[Doc::Request::bodyAsJsonMap]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.context/Context/bodyAsJsonMap.html
[Doc::Request::bodyAsJsonList]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.context/Context/bodyAsJsonList.html
[Doc::Response::json]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.response/Response/json.html