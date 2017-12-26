Path parameters are segments of the request path that can be parsed for usage in route handlers.

**Example:**

GET example.com/todo/**1234**?name=jaguar&message=hello&at=5

One of many applications of Path parameters is encoding ID of the resource being accessed. In the above example, a todo item with id `1234` is requested. 

# Defining path variable

Starting a path segment with character `:` informs Jaguar that this segment is a path variable.

```dart
  server.get('/api/quote/:index', (ctx) => ...);
```

The `:index` variable above will match anything except a slash. For example, `/api/quote/123` and `/api/quote/abc` would both be matched by the route above.

All the path variables can be accessed using `pathParams` member of `Context` instance. `pathParams` is an instance of `PathParams`.

```dart
main(List<String> args) async {
  final quotes = <String>[
    'But man is not made for defeat. A man can be destroyed but not defeated.',
    'When you reach the end of your rope, tie a knot in it and hang on.',
    'Learning never exhausts the mind.',
  ];

  final server = new Jaguar();
  server.get('/api/quote/:index', (ctx) {
    final int index = int.parse(ctx.pathParams['index']);
    return quotes[index + 1];
  });
  await server.serve();
}
```

# Multiple path variables

There could be multiple variables in the same path.

```dart
main(List<String> args) async {
  final server = new Jaguar();
  server.get('/api/addition/:a/:b', (ctx) {
    final int a = int.parse(ctx.pathParams['a']);
    final int b = int.parse(ctx.pathParams['b']);
    return a + b;
  });
  await server.serve();
}
```

Given the request URL `/api/addition/15/10`, variables `:a` and `:b` shall match `15` and `10` respectively.

## DynamicDottableMap
`pathParams` is of type `PathParams`, which is extended from `DynamicDottableMap`. This offers some nice features like:
1. Type conversion  
2. Path parameters as properties  

### Type conversion
`DynamicDottableMap` provides convenience methods to convert path parameter value to built-in type.

* `get`  
Returns path parameter as `String`
* `getInt`
Converts and returns path parameter as `int`
* `getDouble`
Converts and returns path parameter as `double`
* `getNum`
Converts and returns path parameter as `num`
* `getBool`
Converts and returns path parameter as `bool`

All these methods take an optional `defaultValue` argument, which is returned if the conversion of the path parameter fails.

**Example:**
```dart
  @Put(path: '/book/:id')
  Future<Response<String>> updateBook(Context ctx) async {
    // get the path parameter by name
    int id = ctx.pathParams.getInt('id', 0);
  }

### Path parameters as properties
`DynamicDottableMap` allows accessing path parameter values like they are properties on the `pathParams` object.

**Example:**
```dart
  @Put(path: '/book/:id')
  Future<Response<String>> updateBook(Context ctx) async {
    // get the path parameter as property
    String id = ctx.pathParams.id;
  }
```

## Glob path segment
A star can be used to match all the following path segments.

**Example:**
```dart
  @Get(path: '/v1/*')
  Response<Uri> info(Context ctx) => new Response(Uri.parse('http://www.example.com/'));
```

Route handler in the above example will match any path beginning with `/v1/`.

## Captured Glob variable
Starred path variable can be used to match all the remaining path segments while also capturing the path segments it matches.

**Example:**
```dart
  @Get(path: '/public/:path*')
  Response<JaguarFile> info(Context ctx) =>
      new Response<JaguarFile>(new JaguarFile('files/' + ctx.pathParams.path));
```

For example, in the case above, route will match any path beginning with `/public/`. The part of the path following `/public/` will be stored in the path parameter `path`. If the request URL is `/public/media/profile.png`, `path` path parameter will hold value `media/profile.png`.

# References

* [Route paths and path variables in Jaguar.dart](https://medium.com/@tejainece/route-paths-and-path-variables-in-jaguar-dart-344525b94542)