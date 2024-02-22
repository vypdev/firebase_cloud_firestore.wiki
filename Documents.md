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

### [- Get Document](https://github.com/landamessenger/firebase_cloud_firestore/wiki/Get-Document)

### [- Listen Document](https://github.com/landamessenger/firebase_cloud_firestore/wiki/Listen-Document)