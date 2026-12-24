# ht

[![CI](https://github.com/medz/ht/actions/workflows/ci.yml/badge.svg)](https://github.com/medz/ht/actions/workflows/ci.yml)
[![pub package](https://img.shields.io/pub/v/ht?label=pub.dev)](https://pub.dev/packages/ht)
[![Dart SDK](https://img.shields.io/badge/Dart_SDK-%5E3.10.0-0175C2?logo=dart)](https://dart.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

`ht` stands for **HTTP Types**. It provides a fetch-first set of Dart HTTP abstractions.

This package focuses on the **type and semantics layer** only. It does not implement an HTTP client or server runtime.

## Installation

```bash
dart pub add ht
```

Or add it manually to `pubspec.yaml`:

```yaml
dependencies:
  ht: ^0.6.0
```

## APIs

| Category | Types |
| --- | --- |
| Protocol | `HttpMethod`, `HttpStatus`, `HttpVersion`, `MimeType` |
| Message | `Request`, `RequestInit`, `Response`, `ResponseInit`, `Body`, `BodyInit` |
| Header/URL | `Headers`, `URLSearchParams` |
| Binary/Form | `Blob`, `File`, `FormData` |

## Quick Example

```dart
import 'package:ht/ht.dart';

Future<void> main() async {
  final request = Request(
    Uri.parse('https://api.example.com/tasks'),
    RequestInit(
      method: 'POST',
      headers: Headers({'content-type': 'application/json; charset=utf-8'}),
      body: '{"title":"rewrite ht"}',
    ),
  );

  final response = Response.json(
    {'ok': true},
    ResponseInit(status: HttpStatus.created),
  );

  print(request.method); // POST
  print(request.headers.get('content-type')); // application/json; charset=utf-8
  print(await response.text());
}
```

## Server upgrades

Use `Response.switchingProtocols(headers: {'upgrade': 'websocket'})` to
represent a bodyless HTTP 101 response in a server adapter. The adapter must
perform the handshake and take ownership of the connection. The regular
`Response` constructor continues to accept only status codes from 200 to 599.

## Body Semantics

`Request` and `Response` use a single-consume body model:

- After the first `text()` / `bytes()` / `json()` / `blob()` call (or stream read), `bodyUsed == true`
- Reading the same instance again throws `StateError`
- Use `clone()` when multiple reads are required

On IO, `dart:io` files are supported through `Blob` parts before becoming a
body:

```dart
import 'dart:io' as io;

import 'package:ht/ht.dart';

Future<void> main() async {
  final file = io.File('payload.txt');
  final body = Body(Blob(<Object>[file], 'text/plain'));

  print(await body.text());
}
```

## FormData Example

```dart
import 'package:ht/ht.dart';

Future<void> main() async {
  final form = FormData()
    ..append('name', Multipart.text('alice'))
    ..append(
      'avatar',
      Multipart.blob(
        Blob(<Object>['binary'], 'text/plain;charset=utf-8'),
        'avatar.txt',
      ),
    );

  final multipart = form.encodeMultipart();
  final bytes = await multipart.bytes();

  print(multipart.contentType);   // multipart/form-data; boundary=...
  print(multipart.contentLength); // body bytes length
  print(bytes.length);            // same as contentLength
}
```

## Block Interop

`Blob` implements `package:block` `Block`, and `BodyInit` accepts `Block`
values directly:

```dart
import 'package:block/block.dart' as block;
import 'package:ht/ht.dart';

Future<void> main() async {
  final body = block.Block(<Object>['hello'], type: 'text/plain');
  final request = Request(
    Uri.parse('https://example.com'),
    RequestInit(method: 'POST', body: body),
  );

  print(await request.text());                  // hello
}
```

## Blob Slice Semantics

`Blob.slice(start, end)` now follows Web Blob semantics. Negative indexes are
interpreted from the end of the blob:

```dart
final blob = Blob(<Object>['hello world'], 'text/plain;charset=utf-8');
final tail = blob.slice(-5);
print(await tail.text()); // world
```

## Development

```bash
dart pub get
dart format --output=none --set-exit-if-changed .
dart analyze
dart test
dart run example/main.dart
```

## License

[MIT](./LICENSE)
