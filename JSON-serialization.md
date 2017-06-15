Decoding JSON from the request body and writing encoded JSON to the response are some of the most common tasks involved in implementing REST api. It is for this reason, Jaguar has built-in support for JSON serialization. `Request` and `Response` classes provide methods to make JSON serialization easy to use.

## Decoding JSON from request body  

`Request` object provides there methods to decode JSON body from the request:  
1. `bodyAsJsonMap`
    Deserializes request body into Dart Map
2. `bodyAsJsonList`
    Deserializes request body into Dart List
3. `bodyAsJson`
    Deserializes request body into Dart built-in type depending on the body

**Example:**  
```dart
  Future<Response<String>> addBook(Context ctx) async {
    // Decode request body as JSON Map
    final Map<String, dynamic> json = await ctx.req.bodyAsJsonMap();
    ...
  }
```

## JSON encoded Response  

The `Response` class has a `json` static method that takes a Dart built-in object and returns a `Response<String>` with mime type set to `application/json`. It uses `JSON.encode` internally to encode provided Dart built-in object to JSON string.

**Example:**  
```dart
  Future<Response<String>> addBook(Context ctx) async {
    ...
    // myJson is Map or a List
    return Response.json(myJson);
  }
```

## Advanced serialization techniques

In this article, we only discussed about serializing and deserializing to Dart built-in objects. Refer the following article to learn about how to use `jaguar_serializer` to serialize and deserialize any Dart object:

[JSON serialization using jaguar_serializer](https://github.com/Jaguar-dart/jaguar/wiki/JSON-serialization-using-jaguar_serializer)