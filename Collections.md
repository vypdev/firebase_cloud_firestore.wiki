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

> `itemsPerPage` acts as `limit`, but if you pretend to paginate the query results, it is the best option to simplify the management and retrieval of results.

### Get

The `get` method is used to retrieve data from a collection. In this example, it's being used to fetch data from a collection named `chatsCollection`.

In the first option:

```dart
List<Chat> chats = await chatsCollection.get();
```

The `get` method is called directly on chatsCollection to retrieve documents from the collection. The variable chats will contain a list of chats.

In the second option:

```dart
final chats = await chatsCollection.get<Chat>();
```

Type inference is used to explicitly specify that the retrieved data should be of type Chat. This enhances code clarity and type safety. The variable chats will also contain a list of chats.

Both options achieve the same goal of fetching data from the chatsCollection, but the second option is more explicit in specifying the expected data type, which improves code readability and type safety.

### Listen

```dart
chatsCollection.listen<Chat>(
  results: (Map<String, Chat> chats) async {
    state.chats = chats;
    refresh();
  },
);
```

This code sets up a listener on the `chatsCollection` collection. Whenever there are changes to the documents in the collection, the provided callback function `results` will be invoked with a map containing the updated documents.

You can control the listening behavior:

To temporarily pause listening for updates, you can call:

```dart
chatsCollection.pause();
```

To resume listening after pausing, you can call:

```dart
chatsCollection.resume();
```

To completely stop listening to updates, you can call:

```dart
await chatsCollection.cancel();
```

These methods allow you to manage the listening state of the collection according to your application's needs.

### Pagination

The `next` method allows you to fetch the results of the next page from your Firestore query. Additionally, it includes a callback parameter noMore which is invoked when there are no more results available.

To use the `next` method you must include `itemsPerPage` in your query, this will allow you to paginate documents from your collection.

```dart
chatsCollection?.next<Chat>(
  noMore: () {
    refresh();
  },
);
```

Moreover, the `previous` method facilitates the retrieval of results from the previous page of results:

```dart
chatsCollection?.previous<Chat>();
```

> Ensure that your query includes the `itemsPerPage` parameter to utilize the `previous` method effectively.

To enhance query performance, consider including the maxActivePages parameter. This limits the number of active pages in memory, which can help manage resources efficiently.

```dart
final chatsCollection = Collection(
  reference: FirebaseFirestore.instance.collection('chats'),
  query: (query) => query
    .orderBy(
      'date',
      descending: true,
    )
    .itemsPerPage(30)
    .maxActivePages(3),
);
```

Including `maxActivePages` allows you to control the number of pages kept in memory, optimizing resource usage while still maintaining efficient pagination. This ensures a smoother user experience and better performance for your Firestore queries.

### Collection Group

You can also fetch data from collection groups.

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
