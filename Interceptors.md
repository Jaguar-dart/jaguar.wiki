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

# Example1: MongoDb interceptor

MongoDb intercpetor shown below implements all of `pre`, `post` and `onException` methods. 

Note how db object is injected into into the request context by returning it in `pre` method.

Note how `post` and `onException` methods are used to clean up the aquired resources.

```dart
/// Interceptor to connect to MongoDb and manage connection pool
///
/// Creates new MongoDb connection on [pre] and closes the connection on [post]
/// or [onException].
///
/// Parameters:
///   [mongoUri]: URI of mongo server
///   [poolSize]: size of the connection pool
///   [writeConcern]: write concern used when connecting to the db
class MongoDb extends Interceptor {
  /// URI of mongo server to connect to
  final String mongoUri;

  /// size of the connection pool
  final int poolSize;

  /// write concern used when connecting to the db
  final mongo.WriteConcern writeConcern;

  /// The connection pool
  MongoDbPool _pool;

  /// The connection
  ManagedConnection<mongo.Db> _managedConnection;

  /// Returns the mongodb connection
  mongo.Db get conn => _managedConnection?.conn;

  MongoDb(this.mongoUri,
      {this.writeConcern: mongo.WriteConcern.ACKNOWLEDGED, this.poolSize: 10});

  /// Establishes a connection to mongodb server on route entry
  Future<mongo.Db> pre(Context ctx) async {
    _pool = new MongoDbPool.Named(mongoUri,
        poolSize: poolSize, writeConcern: writeConcern);
    _managedConnection = await _pool.getConnection();
    return conn;
  }

  /// Closes the connection on route exit
  FutureOr<Response> post(Context ctx, Response inResp) {
    _releaseConn();
    return null;
  }

  /// Closes the connection in case an exception occurs in route chain before
  /// [post] is called
  Future<Null> onException() async {
    _releaseConn();
  }

  /// Releases connection
  void _releaseConn() {
    if (_managedConnection != null) {
      _pool.releaseConnection(_managedConnection);
      _managedConnection = null;
    }
  }
}
```