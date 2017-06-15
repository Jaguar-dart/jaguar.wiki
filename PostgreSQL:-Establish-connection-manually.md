## Packages used

* `postgresql` : PostgreSQL client for Dart

## Establish connection

`connect` global method in `postgresql` package is used to establish connection to PostgreSQL database. `close` method on `Connection` object shall be used to release the connection.

```dart
const String postgreUrl = "postgres://postgres:dart_jaguar@localhost/todos";

@Api(path: '/api/todos')
class TodoApi {
  @Get(path: '/:id')
  Future<Response<String>> getById(Context ctx) async {
    String id = ctx.pathParams.id;
    final pg.Connection db = pg.connect(postgreUrl);
    ...
    db.close();
    ...
  }
}
```