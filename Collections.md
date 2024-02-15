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
    .limit(10), // Necessary if you want to paginate the query
);
```

### Get

```dart
List<Chat> chats = await chatsCollection.get();
```

```dart
final chats = await chatsCollection.get<Chat>();
```

### Listen

```dart
chatsCollection.listen<Chat>(
  results: (Map<String, Chat> chats) async {
    state.chats = chats;
    refresh();
  },
);
```

You can pause, resume and cancel the listen action at any moment:

```dart
chatsCollection.pause();

chatsCollection.resume();

await chatsCollection.cancel();
```

### Pagination

To use the `next` method you must include a `limit` in your query, this will allow you to paginate documents from your collection.

```dart
chatsCollection?.next<Chat>(
  noMore: () {
    refresh();
  },
);
```

### Collection Group

You can also get/listen from collection groups.

```dart
final chatsCollection = CollectionGroup(
  reference: FirebaseFirestore.instance.collectionGroup('chats'),
  query: (query) => query
    .where(
      'member',
      arrayContains: 'your_logged_user_id',
    )
    .orderBy('lastChange', descending: true)
    .limit(10), // Necessary if you want to paginate the query
);
```
