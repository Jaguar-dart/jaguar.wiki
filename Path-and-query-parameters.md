## Introduction

### Path parameters

Path parameters are segments of the request path that can be parsed for usage in route handlers and interceptors.

GET example.com/todo/**1234**?name=jaguar&message=hello&at=5

One of many applications of Path parameters is encoding ID of the resource being accessed. In the above example, a todo item with id `1234` is requested. To extract the ID from the path, one can specify the route as:

```
@Get(path: '/todo/:id')
```

Check the *Pathparameters* section below for more information about how to specify and obtain Path parameters using Jaguar.

### Query parameters

Query parameters are sent as part of the URL following the `?`.

POST example.com/todo/1234?**name=jaguar&message=hello&at=5**

Query parameters are often used to send post/put data of the request. For example, HTML forms with simple inputs are usually encoded as query parameters. 

Query parameters are also used to send extra parameters for the request.

Check the *Query parameters* section below for more information about how to obtain Query parameters using Jaguar.

## Path parameters

To get path parameter we will use `queryParams` object in the `Context` object.

Here is an example :
```dart
...
  @Post(path: '/update_book/:id')
  Future<Response<String>> updateBook(Context ctx) async {
    // get the pathParams id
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
  Future<Response<String>> getBooks(Context ctx) async {
    // get the queryParams from
    int from = ctx.queryParams.getInt('from');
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