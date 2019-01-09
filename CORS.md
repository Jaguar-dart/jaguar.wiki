[CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) support for Jaguar is provided by [jaguar_cors](https://pub.dartlang.org/packages/jaguar_cors) package.

jaguar_cors packages provides [`Cors`](https://pub.dartlang.org/documentation/jaguar_cors/latest/jaguar_cors/Cors-class.html) interceptor to add CORS support to routes. `Cors` interceptor is configured by [`CorsOptions`](https://pub.dartlang.org/documentation/jaguar_cors/latest/jaguar_cors/CorsOptions-class.html) class.

Here is a simple example:
```dart
final options = CorsOptions(
    allowedOrigins: ['http://example.com', 'http://example1.com'],
    allowAllMethods: true,
    allowAllHeaders: true);
server.get('/origins', (_) => 'origins', before: [Cors(options)]);
```

`jaguar_cors` package exposes a convenience method `cors` for usage in Jaguar `Controller`s:
```dart
@GenController(path: '/api')
class Routes extends Controller {
  @HttpMethod(methods: const ['POST', 'OPTIONS'])
  Future<Response<String>> post(Context ctx) async {
    if (ctx.req.method != 'POST') return null;
    return Response.json(await ctx.bodyAsJson());
  }

  @override
  void before(Context ctx) {
    cors(ctx, corsOptions);
  }
}
```

# Configuration

`Cors` interceptor is configured by `CorsOptions` class. `CorsOptions` class provides various fields/parameters to configure which requests are allowed on the route.

## HTTP method

By default, all HTTP methods are disallowed. [`allowedMethods`](https://pub.dartlang.org/documentation/jaguar_cors/latest/jaguar_cors/CorsOptions/allowedMethods.html) parameter lets you configure which HTTP methods are allowed on this route when a cross-origin request is made. [`allowAllMethods`](https://pub.dartlang.org/documentation/jaguar_cors/latest/jaguar_cors/CorsOptions/allowAllMethods.html) generously allows all methods. 

## Origin

By default, all origins are disallowed. [`allowedOrigins`](https://pub.dartlang.org/documentation/jaguar_cors/latest/jaguar_cors/CorsOptions/allowedOrigins.html) parameter lets you configure which origins are allowed on this route when a cross- origin request is made. [`allowAllOrigins`](https://pub.dartlang.org/documentation/jaguar_cors/latest/jaguar_cors/CorsOptions/allowAllOrigins.html) generously allows requests from all origins.

## Headers

By default, all headers are disallowed. [`allowedHeaders`](https://pub.dartlang.org/documentation/jaguar_cors/latest/jaguar_cors/CorsOptions/allowedHeaders.html) parameter lets you configure which headers are allowed to be sent to this route when a cross- origin request is made. [`allowAllHeaders`](https://pub.dartlang.org/documentation/jaguar_cors/latest/jaguar_cors/CorsOptions/allowAllHeaders.html) generously allows all headers to be sent.

## Response headers

By default, all response headers are hidden. [`exposeHeaders`](https://pub.dartlang.org/documentation/jaguar_cors/latest/jaguar_cors/CorsOptions/exposeHeaders.html) parameter lets you configure which response headers are exposed when a cross- origin request is made. [`exposeAllHeaders`](https://pub.dartlang.org/documentation/jaguar_cors/latest/jaguar_cors/CorsOptions/exposeAllHeaders.html) generously exposes all response headers.

# Examples

+ [CORS example application](https://github.com/jaguar-examples/cors)

# Whats next?

While you are at security, take a look at how Jaguar solves [`HTTPS`](https://github.com/Jaguar-dart/jaguar/wiki/HTTPS).