# Model & Codecs:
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

In next section, we will see how to insert a document of this model into mongo database.

# Create/insert a document

```dart
const String mongoUrl = 'mongodb://localhost:27017/myproject'; // MongoDb URL
const todoColl = "todo";

@Api(path: '/api/todos')
@WrapOne(#mongo)
class TodoApi {
  MongoDB mongo(Context ctx) => new MongoDb(mongoUrl);

  @Post()
  Future<Response<String>> insert(Context ctx) async {
    mgo.Db db = ctx.getInput(MongoDB);  // Get mongodb connection
    Map body = await ctx.req.bodyAsJsonMap(); // Decode JSON body
    TodoItem todo = jsonSerializer.fromMap(body); // Deserialize the body
    final String id = new mgo.ObjectId().toHexString(); // Make new id
    todo.id = id;
    final coll = db.collection(todoColl); // Get collection for this model
    await coll.insert(mongoSerializer.toMap(todo)); // Insert the document

    Map res = await coll.findOne(mgo.where.id(mgo.ObjectId.parse(id))); // Retrieve the model
    return Response.json(res); // Return JSON response
  }
}
```

# Read/find/get a document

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