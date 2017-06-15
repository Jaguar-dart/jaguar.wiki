## Packages Used

* `mongo-dart` : MongoDB client for Dart.
* `jaguar_mongo` : mongo interceptor for Jaguar.

# Establish connection

`open` method on `Db` object is used to establish connection to mongo database. `close` method on `Db` object is used to release the connection at the end of the route handler.

```dart
const String mongoUrl = 'mongodb://localhost:27017/myproject'; // MongoDb URL

@Api(path: '/api/todos')
class TodoApi {
  @Get(path: '/:id')
  Future<Response<String>> getById(Context ctx) async {
    String id = ctx.pathParams.id;
    final db = new mgo.Db('mongodb://localhost:27017/myproject');
    await db.open();
    ...
    await db.close();
    ...
  }
}
```