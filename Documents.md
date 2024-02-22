When working with Firestore documents, you'll need a `Document` object:

```dart
final chatDocument = Document(
  reference: FirebaseFirestore.instance.collection('chats').doc('chat_id'),
);
```

Alternatively, you can directly obtain a `Document` object from a Firestore document reference:

```dart
final chatDocument = FirebaseFirestore.instance.collection('chats').doc('chat_id').asDocument();
```

### Get

To retrieve the typed instance of a document, you can use the `get` method. It fetches the document's data from Firestore with the desired class:

```dart
Chat chat = await chatDocument.get();
```

For improved type safety, you can specify the expected type of document using generics:

```dart
final chat = await chatDocument.get<Chat>();
```

### Listen

Listening to a document allows you to receive real-time updates whenever the document changes. You can use the listen method:

```dart
chatDocument?.listen<Chat>(
    callback: (chat) async {
        state.chat = chat;
        // any other stuff ..
    },
    notExistCallback: () async {
        state.chat = null;
        // any other stuff ..
    },
);
```

The `callback` parameter is invoked whenever the document data changes, providing you with the updated document. If the document does not exist, the `notExistCallback` is called.

You can control the listening behavior.

To temporarily pause listening for updates, you can call:

```dart
chatDocument.pause();
```

To resume listening after pausing, you can call:

```dart
chatDocument.resume();
```

To completely stop listening to updates, you can call:

```dart
await chatDocument.cancel();
```

These methods allow you to manage the listening state of the document according to your application's needs.
