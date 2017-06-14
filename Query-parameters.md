## Introduction

Query parameters are sent as name-value pairs as part of the URL following the `?`.

**Example:**

POST example.com/todo/1234?**name=jaguar&message=hello&at=5**

Query parameters are often used to send post/put data of the request. For example, HTML forms with simple inputs are usually encoded as query parameters. 

Query parameters are also used to send extra parameters for the request.

Check the *Query parameters* section below for more information about how to obtain Query parameters using Jaguar.

## Accessing Query parameters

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

## Type conversion
`queryParams` are both extended from `DynamicDottableMap` which is extended from `DottableMap`.

So this object have the following method as convenient :
- `get`
- `getInt`
- `getDouble`
- `getNum`
- `getBool`

This five method take the same type of parameters first the key as a String and second a default value is the key doesn't exist.