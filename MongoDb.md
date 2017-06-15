## Packages Used

* `mongo-dart` : MongoDB client for Dart.
* `jaguar_mongo` : mongo interceptor for Jaguar.
* `jaguar_serializer_mongo` :jaguar_serializer based serializer for mongo.

# Establish connection

`jaguar_mongo` package provides `MongoDB` interceptor to establish a connection before the route handler and release the connection after the route handler. `MongoDB` interceptor accepts URL to mongo database.

```dart
const String mongoUrl = 'mongo://...'; // MongoDb URL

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

> TODO

> TODO