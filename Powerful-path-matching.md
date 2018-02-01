Besides vanilla *exact* path matching we saw in [an earlier article](https://github.com/Jaguar-dart/jaguar/wiki/Route-handler), Jaguar also supports advanced techniques to invoke route handlers based on regular expression matching and globs. We will explore these techniques in this article.

# Variable path segment

Starting a path segment with character `:` informs Jaguar that this segment should match any value. 

```dart
  server.get('/api/user/:/setting', (ctx) => 'Invoked path ${ctx.uri.path}!');
```

For example, the route handler above will be invoked for the following request paths:

* `/api/user/1/setting`
* `/api/user/123/setting`
* `/api/user/abc/setting`

# Regex path segments

Variable path segments can be further extended to match based on Regex patterns. To achieve this, we must, 
 
1. Provide a name for the variable path segment  
2. Associate a Regex pattern to it using `pathRegEx` parameter  

```dart
  server.get('/api/user/:id/setting',
      (ctx) => 'Settings requested for user ${ctx.pathParams['id']}!',
      pathRegEx: {'id': r'^[0-9]{1,3}$'});
```

Observe how:

1. The path segment is given the name `id` in /api/user/**:id**/setting  
2. The Regex pattern `'^[0-9]{1,3}$'` is associated to path variable `id`

The route handler above will be invoked for the following request paths:

* `/api/user/1/setting`
* `/api/user/123/setting`

And not for the following request paths:

* `/api/user/abc/setting`

# Glob matching

The glob path segment (`*`) can be used as the last path segment to match all the following path segments.

```dart
server.get('/api/v1/*', (_) => 'v1 API deprecated!');
```

# What's next?

In the [next article](https://github.com/Jaguar-dart/jaguar/wiki/Path-parameters), we will learn how to capture the values of the path variables using path parameters.