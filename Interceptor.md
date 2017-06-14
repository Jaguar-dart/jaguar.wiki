# Concept

Interceptors wrap around a route handlers executing code before and after the route handler is called.

All interceptors must be extended from the base class [`Interceptor`]().

# Pre

The `pre` method of the interceptor is called before the route handler execution. The `pre` method receives `Context` object of the request as method argument.

# Interceptor result

The returned object from `pre` method of the interceptor is automatically injected into the request context. Other following interceptors and route handlers can access these injected results. This enables contract based communication between interceptors and between interceptor and route handler.

For example, mongodb interceptor can establish a database connection in its `pre` method and inject the db object into the context. Other interceptors and route handler can obtain and use this db object.

`getInput` method on `Context` object shall be used to obtain the injected interceptor results.

```dart
MongoDB mongoDb(_) => new MongoDB(mgoUrl);

@WrapOne(#mongoDb)
Response<String> routeHandler(Context ctx) {
  final mgo.Db db = ctx.getInput(MongoDB);  // Query the result of the Interceptor `MongoDB`
  ...
}
```

As can be seen in the above example, the type of the interceptor is used to query its result. If there are multiple interceptors with same type are used on the same route, interceptor `id` can be used to selected the desired interceptor.

```dart
MongoDB adminDb(_) => new MongoDB(adminMgoUrl, id: 'admin');
MongoDB userDb(_) => new MongoDB(userMgoUrl, id: 'user');

@Wrap(const [#adminDb, #userDb])
Response<String> routeHandler(Context ctx) {
  final mgo.Db userDb = ctx.getInput(MongoDB, id: 'user');  // Query result of `MongoDb` interceptor with id `user`
  final mgo.Db adminDb = ctx.getInput(MongoDB, id: 'admin');  // Query result of `MongoDb` interceptor with id `admin`
  ...
}
```

# Post

The `post` method of the interceptor is called after the route handler.

> TODO

# On exception

>TODO

# Cleaning up