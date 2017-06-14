## Introduction

Path parameters are segments of the request path that can be parsed for usage in route handlers and interceptors.

**Example:**

GET example.com/todo/**1234**?name=jaguar&message=hello&at=5

One of many applications of Path parameters is encoding ID of the resource being accessed. In the above example, a todo item with id `1234` is requested. To extract the ID from the path, one can specify the route as:

```
@Get(path: '/todo/:id')
```

Check the *Pathparameters* section below for more information about how to specify and obtain Path parameters using Jaguar.

## Accesing Path parameters in Jaguar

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

## Type conversion
`pathParams` are both extended from `DynamicDottableMap` which is extended from `DottableMap`.

So this object have the following method as convenient :
- `get`
- `getInt`
- `getDouble`
- `getNum`
- `getBool`

This five method take the same type of parameters first the key as a String and second a default value is the key doesn't exist.