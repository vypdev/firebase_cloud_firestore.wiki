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
