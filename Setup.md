To use the `object` library with `cloud_firestore` in your Flutter/Dart project, add it as a dependency in your `pubspec.yaml` file and configure it:

```yaml
dependencies:
  firebase_cloud_firestore: ^4.15.4
  object: ^1.0.0

object:
  baseProjectFolder: 'lib'
  outputFolder: 'model/generated'
  modelsFile: 'model.g.dart'
  generationClassSuffix: 'Gen'
```

Configure the classes you will get from Firestore with `object` before working with this library. This is an example:

```dart
import 'generated/model.g.dart';

class Chat extends ChatGen {
  @override
  @Field(
    name: 'id',
    primary: true,
  )
  String id = '';

  @override
  @Field(name: 'name')
  String name = '';

  @override
  @Field(name: 'multiple')
  bool multiple = false;

  @override
  @Field(name: 'members')
  List<String> members = [];

  @override
  @Field(name: 'creation')
  DateTime? creation = null;

  Chat();
}
```

Then run:

```dart
dart run object:build
```

And configure the classes:

```dart
import 'package:flutter/material.dart';
import 'package:object/object.dart';

import 'model/sample.dart';

void main() {
  /// From your pubspec.yaml configuration:
  /// 
  /// modelsFile: 'model.g.dart'
  /// 
  /// generates the [Model] class:
  Model().instancesForLoad();
  runApp(const MyApp());
}
```

Go to `object` [documentation](https://pub.dev/packages/object) for more information.