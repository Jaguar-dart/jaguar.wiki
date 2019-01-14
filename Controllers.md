Controllers are declarative way to write route handlers in Jaguar (as an alternative to [mux-based](https://github.com/Jaguar-dart/jaguar/wiki/Route-handler) routing). Each route handler is implemented as a method in the Controller class. The route handlers shall be annotated with one of the HTTP method annotations for Jaguar to recognize them. The controller class itself shall be annotated with `GenController`.

```dart
@GenController(path: '/library')
class LibraryApi extends Controller {
  @Get(path: '/all')
  Future<List<Book>> getAll(Context ctx) => books;

  @Post(path: '/add')
  Future<void> add(Context ctx) {
    // TODO
  }
}
```

## Interceptors

`Controller` class's [`before`](https://pub.dartlang.org/documentation/jaguar/latest/http_controller_controller/Controller/before.html) method is called before any of the route handlers in the controller is executed. Here, you can directly execute other interceptors, register interceptors to be executed before or after the route handler execution using [`before`](https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.context/Context/before.html) and [`after`](https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.context/Context/after.html) methods of `Context` class.

```dart
@GenController(path: '/library')
class LibraryApi extends Controller {
  @Get(path: '/all')
  Future<List<Book>> getAll(Context ctx) => books;

  Future<void> before(Context ctx) async {
    await mongoPool(ctx);
    await Authorizer.authorize(ctx);
    ctx.after((_) => print("After"));
  }
}
```

## Adding your controller to the server

There are two ways to add your controller class to Jaguar server:

1. Reflected
2. Source generated

Reflection is easier of the two methods to add Controllers to Jaguar server, so it is best to use when you are getting started with Jaguar. Source generated method however performs slightly better.

## Reflected

[`jaguar_reflect`](https://pub.dartlang.org/packages/jaguar_reflect) package provides [`reflect`](https://pub.dartlang.org/documentation/jaguar_reflect/latest/jaguar_reflect/reflect.html) method which can be used to compile [`Route`](https://pub.dartlang.org/documentation/jaguar/latest/jaguar.mux/Route-class.html) specs from your controller class. The returned Route specs can be added to Jaguar server using the [`add`](https://pub.dartlang.org/documentation/jaguar/latest/jaguar.mux/GroupBuilder/add.html) method.

```dart
import 'package:jaguar_reflect/jaguar_reflect';

main() async {
  final server = Jaguar();
  server.add(reflect(LibraryApi()));
}
```

## Source generated

> TODO

# Examples and tutorials

+ [Controllers example using reflection](https://github.com/jaguar-examples/boilerplate/blob/master/bin/server.dart)