
To retrieve the typed instance of a document, you can use the `get` method. It fetches the document's data from Firestore with the desired class:

```dart
Chat chat = await chatDocument.get();
```

For improved type safety, you can specify the expected type of document using:

```dart
final chat = await chatDocument.get<Chat>();
```
