Not only does Jaguar supports sessions out-of-the-box, it also does the parsing and updating of the session data for you auto-magically.

An object of type [`Session`][Doc::Session] holds session data for a particular request. This object for current request can be accessed through [`session`][Doc::Context::session] member of [`Context`][Doc::Context] object.

Getting the `Session` object of current request:

```dart
  server.get('/api/add/:item', (ctx) async {
    final Session session = await ctx.session;
    // ...
  });
```

# Accessing session value

[`Session`][Doc::Session] object provides the subscript operator to access session values by key.

```dart
  server.get('/api/add/:item', (ctx) async {
    final Session session = await ctx.session;
    final String oldItem = session['item']; // Get session value for key 'item'
    // ...
  });
```

# Updating session value

[`Session`][Doc::Session] object provides the subscript operator, [`add`][Doc::Session::add] and [`addAll`][Doc::Session::addAll] method to set/add new data to the session.

```dart
server.get('/api/set/:item', (ctx) async {
  final Session session = await ctx.session;
  session['item'] = ctx.pathParams.item;
  // ...
});
```

[`remove`][Doc::Session::remove] methods remove a specific session key, while [`clear`][Doc::Session::clear] methods clears all data in the session.

# Example

```dart
main() async {
  final server = new Jaguar();
  server.get('/api/add/:item', (ctx) async {
    final Session session = await ctx.req.session;
    final String newItem = ctx.pathParams.item;

    final List<String> items = (session['items'] ?? '').split(',');

    // Add item to shopping cart stored on session
    if (!items.contains(newItem)) {
      items.add(newItem);
      session['items'] = items.join(',');
    }

    return Response.redirect('/');
  });
  server.get('/api/remove/:item', (ctx) async {
    final Session session = await ctx.req.session;
    final String newItem = ctx.pathParams.item;

    final List<String> items = (session['items'] ?? '').split(',');

    // Remove item from shopping cart stored on session
    if (items.contains(newItem)) {
      items.remove(newItem);
      session['items'] = items.join(',');
    }

    return Response.redirect('/');
  });
  await server.serve();
}
```

# Example projects

1. [Simple example using vanilla Sessions](https://github.com/jaguar-examples/session_vanilla)

# What's next?

In the [next article](https://github.com/Jaguar-dart/jaguar/wiki/Session-managers), we will explore the session management infrastructure of Jaguar.

Alternatively, readers can jump ahead to Authentication article.

[Doc::Session]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.http.session/Session-class.html
[Doc::Session::add]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.http.session/Session/add.html
[Doc::Session::addAll]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.http.session/Session/addAll.html
[Doc::Session::remove]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.http.session/Session/remove.html
[Doc::Session::clear]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.http.session/Session/clear.html
[Doc::Context]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.context/Context-class.html
[Doc::Context::session]: https://pub.dartlang.org/documentation/jaguar/latest/jaguar.src.http.context/Context/session.html