## Model & codecs:
Lets assume the following model and serializers:

```dart
/// The TodoItem model
class TodoItem {
  /// The id
  String id;

  /// The title of TodoItem
  String title;

  /// The message of TodoItem
  String message;

  /// Finish status of TodoItem
  bool finished;
}

@GenSerializer()
@MongoId(#id)
@EnDecodeField(#id, asAndFrom: '_id')
/// TodoItem serializer for MongoDb
class TodoItemMongoSerializer extends Serializer<TodoItem>
    with _$TodoItemMongoSerializer {
  TodoItem createModel() => new TodoItem();
}

@GenSerializer()
/// TodoItem serializer for JSON
class TodoItemSerializer extends Serializer<TodoItem>
    with _$TodoItemSerializer {
  TodoItem createModel() => new TodoItem();
}

final TodoItemSerializer jsonSerializer = new TodoItemSerializer();

final TodoItemMongoSerializer mongoSerializer = new TodoItemMongoSerializer();
```

In the next section, we will see how we can fetch a document by Id.

## Get document by Id

```dart
const String mongoUrl = 'mongodb://localhost:27017/myproject'; // MongoDb URL
const todoColl = "todo";

@Api(path: '/api/todos')
@WrapOne(#mongo)
class TodoApi {
  MongoDB mongo(Context ctx) => new MongoDb(mongoUrl);

  @Get(path: '/:id')  
  Future<Response<String>> getById(Context ctx) async {    
    String id = ctx.pathParams['id'];  // Get Id from the path parameters
    mgo.Db db = ctx.getInput<mgo.Db>(MongoDb);  // Get mongo database connection
    final coll = db.collection(todoColl);  // Get the collection
    Map got = await coll.findOne(mgo.where.id(mgo.ObjectId.parse(id)));  // Fetch by Id
    TodoItem item = mongoSerializer.fromMap(got);  // Deserialize from Mongo
    Map ret = jsonSerializer.toMap(item);  // Serialize to JSON
    return Response.json(_mgoToJson(ret));  // Return JSON response
  }
}
```