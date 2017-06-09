## Decoding json

Decoding json is simple in jaguar.

In order to do that we have create some method on the `Request` object called `bodyAsJson`, `bodyAsJsonMap` and `bodyAsJsonList`.

`bodyAsJson` return a `dynamic` object so it can be a `List` or a `Map`

`bodyAsJsonMap` return a `Map`

and `bodyAsJsonList` return a `List` 

Here is an example :
```dart
...
  Future<Response<String>> addBook(Context ctx) async {
    // Decode request body as JSON Map
    final Map<String, dynamic> json = await ctx.req.bodyAsJsonMap();
    ...
  }
...
```

## Encoding json

Encoding json is also simple.

The Response object has a `json` method that allow you to easily send json.

This method take a parameter that must be a `List` or a `Map`.

The method use `JSON.encode` under the hood so you can pass a `Map` or a `List` to the `Response.json` function.

Here is an example :
```dart
...
  Future<Response<String>> addBook(Context ctx) async {
    ...
    // myJson is Map or a List
    return Response.json(myJson);
  }
...
```