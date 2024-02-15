A `Document` object is required to work with documents:

```dart
final chatDocument = Document(
  reference: FirebaseFirestore.instance.collection('chats').doc('chat_id'),
);
```

```dart
final chatDocument = FirebaseFirestore.instance.collection('chats').doc('chat_id').asDocument();
```

### Get

```dart
Chat chat = await chatDocument.get();
```

```dart
final chat = await chatDocument.get<Chat>();
```

### Listen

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

You can pause, resume, and cancel the listen action at any moment:

```dart
chatDocument.pause();

chatDocument.resume();

await chatDocument.cancel();
```