[CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) support for Jaguar is provided by [jaguar_cors](https://pub.dartlang.org/packages/jaguar_cors) package.

jaguar_cors packages provides [`Cors`]() interceptor to add CORS support to routes. `Cors` interceptor is configured by [`CorsOptions`]() class.

Here is a simple example:
```
    final options = CorsOptions(
        allowedOrigins: ['http://example.com', 'http://example1.com'],
        allowAllMethods: true,
        allowAllHeaders: true);
    server.get('/origins', (_) => 'origins', before: [Cors(options)]);
```

`jaguar_cors` package exposes a convenience method `cors` for usage in Jaguar `Controller`s:
```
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
> TODO