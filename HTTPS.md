Configuring HTTPS with Jaguar is very simple. 

Given certificate and private key in PEM format, a `SecurityContext` can be created as follows:

```dart
  // Create SecurityContext from certificate and private key
  final security = new SecurityContext()
    ..useCertificateChain("bin/ssl/certificate.pem")
    ..usePrivateKey("bin/ssl/keys.pem");
```

`useCertificateChain` and `usePrivateKey` methods load certificate and private key from the path provided.

**NOTE**: If you don't have a certificate already, learn how to [create a self signed certificate](https://github.com/Jaguar-dart/jaguar/wiki/Self-signed-SSL-certificate) or [acquire certificate from letsencrypt](https://github.com/Jaguar-dart/jaguar/wiki/Let's-encrypt).

`Jaguar` constructor accepts security configuration through parameter `securityContext`.

```dart
final server = new Jaguar(securityContext: security);
```

## Example

1. [Example showing how to configure HTTPS with Jaguar.](https://github.com/jaguar-examples/https)

## What's next?

In the next article, learn how to [configure CORS using Jaguar](https://github.com/Jaguar-dart/jaguar/wiki/CORS).