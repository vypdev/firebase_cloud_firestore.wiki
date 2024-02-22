A `Collection` object is required to work with collections:

```dart
final chatsCollection = Collection(
  reference: FirebaseFirestore.instance.collection('chats'),
  query: (query) => query
    .where(
      'member',
      arrayContains: 'your_logged_user_id',
    )
    .orderBy('lastChange', descending: true)
    .itemsPerPage(10), // Required for pagination
);
```

You can also fetch data from `CollectionGroup`.

```dart
final chatsCollection = CollectionGroup(
  reference: FirebaseFirestore.instance.collectionGroup('chats'),
  query: (query) => query
    .where(
      'member',
      arrayContains: 'your_logged_user_id',
    )
    .orderBy('lastChange', descending: true)
    .itemsPerPage(10), // Required for pagination
);
```

### [- Get Collections](https://github.com/landamessenger/firebase_cloud_firestore/wiki/Get-Collections)

### [- Listen Collections](https://github.com/landamessenger/firebase_cloud_firestore/wiki/Listen-Collections)

### [- Paginate Collections](https://github.com/landamessenger/firebase_cloud_firestore/wiki/Paginate-Collections)

