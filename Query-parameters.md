Query parameters are name-value pairs sent as part of the request URL following `?` character.

**Example:**

> POST example.com/todo/1234?**name=jaguar&message=hello&at=5**

Query parameters are often used to send post/put data of the request. For example, HTML forms with simple inputs are usually encoded as query parameters. Query parameters are also used to send extra parameters of the request.

# Accessing Query parameters

[`queryParams`][Doc::Context::queryParams] method on [`Context`][Doc::Context] object shall be used to obtain a query parameter by name.

```dart
  server.get('/api/quote', (ctx) {
    final int index = int.parse(ctx.queryParams['index']);
    return quotes[index + 1];
  });
```

# DynamicDottableMap
`queryParams` is of type [`QueryParams`][Doc::QueryParams], which is extended from [`DynamicDottableMap`][Doc::DynamicDottableMap]. This offers some nice features like:

1. Type casting  
2. Accessing Query parameters as properties  

## Type casting

Query parameters can be converted to one of the supported target types (`int`, `num`, `double` and `bool`) using one of the `get*` methods.

```dart
  server.get('/api/quote', (ctx) {
    final int index = ctx.queryParams.getInt('index', 1);
    return quotes[index + 1];
  });
```

Query parameter `index` is converted to `int` using `int.parse` function.

All these methods take an optional `defaultValue` argument, which is returned if the conversion fails.  

## Accessing Query parameters as properties
Class [`QueryParams`][Doc::QueryParams] also supports accessing of query parameters as properties using *dot* notation.

```dart
  server.get('/api/quote', (ctx) {
    final int index = int.parse(ctx.queryParams.index]);
    return quotes[index + 1];
  });
```

# What's next?

In the [next article](https://github.com/Jaguar-dart/jaguar/wiki/Serving-static-files), we will learn how to serve static files using Jaguar.

[Doc::Context]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/Context-class.html
[Doc::Context::queryParams]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/Context/queryParams.html
[Doc::QueryParams]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/QueryParams-class.html
[Doc::DynamicDottableMap]: https://www.dartdocs.org/documentation/jaguar/latest/jaguar/DynamicDottableMap-class.html