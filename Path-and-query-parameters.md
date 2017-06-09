## Path parameters

To get path parameter we will use `queryParams` object in the `Context` object.

Here is an example :
```dart
...
  @Post(path: '/update_book/:id')
  Future<Response<String>> updateBook(Context ctx) async {
    // get the queryParams id
    String id = ctx.pathParams.get('id');
  }
...
```

## Query parameters

To get query parameter we will also use `pathParams` that is also inside the `Context` object.

Here is an example :
```dart
...
  @Get(path: '/books')
  Future<Response<String>> updateBook(Context ctx) async {
    // get the queryParams from
    String from = ctx.queryParams.getInt('from');
  }
...
```

`pathParams` and `queryParams` are both extended from `DynamicDottableMap` which is extended from `DottableMap`.

So this object have the following method as convenient :
- `get`
- `getInt`
- `getDouble`
- `getNum`
- `getBool`

This five method take the same type of parameters first the key as a String and second a default value is the key doesn't exist.