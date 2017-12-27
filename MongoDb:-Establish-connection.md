# Without using interceptor

## Packages Used

* `mongo-dart` : MongoDB client for Dart.

## Establish connection

`open` method on `Db` object is used to establish connection to mongo database. `close` method on `Db` object is used to release the connection at the end of the route handler.

```dart
const String mongoUrl = 'mongodb://localhost:27017/myproject'; // MongoDb URL

@Api(path: '/api/todos')
class TodoApi {
  @Get(path: '/:id')
  Future<Response<String>> getById(Context ctx) async {
    String id = ctx.pathParams.id;
    final db = new mgo.Db(mongoUrl);
    await db.open();
    ...
    await db.close();
    ...
  }
}
```

# Using interceptor

## Packages Used

* `mongo-dart` : MongoDB client for Dart.
* `jaguar_mongo` : mongo interceptor for Jaguar.

## Establish connection

`jaguar_mongo` package provides `MongoDB` interceptor to establish a connection before the route handler and release the connection after the route handler. `MongoDB` interceptor accepts URL to mongo database.

```dart
const String mongoUrl = 'mongodb://localhost:27017/myproject'; // MongoDb URL

@Api(path: '/api/todos')
@WrapOne(#mongo)
class TodoApi {
  MongoDB mongo(Context ctx) => new MongoDb(mongoUrl);

  @Post()
  Future<Response<String>> insert(Context ctx) async {
    final mgo.Db db = ctx.getInput(MongoDB);
    ...
  }
}
```

# References

> TODO

# What's next?

In the next article, we will learn how to perform CRUD operations on MongoDb.