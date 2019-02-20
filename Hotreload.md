Hot reload enables quick debugging, experimentation and bug fixing by restarting the application whenever a change is detected in one of the source files. Use [`jaguar_hotreload`](https://pub.dartlang.org/packages/jaguar_hotreload) package to add hot reload feature to your server application.

```dart
main() async {
  final reloader = HotReloader(debounceInterval: const Duration(seconds: 10));
  reloader.addPath('.');
  await reloader.go();

  final server = Jaguar();
  server.get('/hello', (Context ctx) => 'Hello world!');
  await server.serve();
}
```

## Connection to VM service

`jaguar_hotreload` uses [hot reload feature](https://github.com/dart-lang/sdk/blob/master/runtime/vm/service/service.md#reloadsources) provided by [VM services](https://github.com/dart-lang/sdk/blob/master/runtime/vm/service/service.md) of Dart SDK.

To run your application with VM service enabled use `--observe` command line flag.

```bash
dart --observe bin/server.dart
```

This will start VM services on port 8181. 8181 is the VM service port `HotReloader` will listen to by default.

## Custom VM service port

Custom VM service port can be configured using `vmServiceUrl` parameter to `HotReload` constructor. An application can be configured to serve VM service on a custom port using `--enable-vm-service` command line argument:

```dart
dart --enable-vm-service:64159 bin/server.dart
```

## IDE

If you are using an IDE (like IntelliJ) to execute your application note down what port your IDE start VM service on and the `HotReload` instance accordingly.

# References

+ [Jaguar Hot reload basics](https://github.com/Jaguar-dart/jaguar_hotreload/blob/master/README.md)