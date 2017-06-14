# Concept

An Interceptor wraps a route handler, meaning it executes before and after the route handler in the context of the current request. Routinue steps done in route handlers can be stripped out into interceptors, thus keeping the route handler concise and easy to read. Each route can be wrapped with multiple interceptors. Interceptors execute strictly in the order in which they are defined.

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

The `post` method of the interceptor is called after the route handler execution. Post method is often used to:

1. Alter the `Response` of the request
    1. Response value itself. For example: serialization of dart objects.
    2. Add headers
    3. Add cookies
    4. etc
2. Release resources aquired in interceptor constructor or `pre` method
    1. Database connection
    2. Locks
    3. etc

# Chaining

Each route can be wrapped with multiple interceptors. Interceptors execute strictly in the order in which they are defined.

For example, lets assume route `getUser` has `mongoDb`, `authoriser` and `throttle` interceptors wrapped around it. The execution flow would look like:

> mongoDb.pre   
> &nbsp;&nbsp;&nbsp;&nbsp;authoriser.pre  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;throttle.pre  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**getUser**  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;throttle.post    
> &nbsp;&nbsp;&nbsp;&nbsp;authoriser.post    
> mongoDb.post  

# On exception

`onException` method of `Interceptor` is called when the `post` method hasn't been called yet and an exception has been thrown in the route chain. `onException` method offers a way to release any resources aquired in interceptor constructor or `pre` method.

`onException` along with `post` in Jaguar provides a safe environment that doesn't leak memory, database connections, etc.