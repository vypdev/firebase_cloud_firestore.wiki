By default the scope of your queries and listens will be general which is not recommended if you pretend to use the same type of query in different points of the app in an efficient way.

Scopes offer different methods to change the status of your listeners:

```dart
chatsCollection.listen<Chat>(
  results: (Map<String, Chat> chats) async {
    state.chats = chats;
    refresh();
  },
);

/// actions over the reference

chatsCollection.pause();

chatsCollection.resume();

await chatsCollection.cancel();

/// general-scope actions

FirestoreManager().pauseAll();

FirestoreManager().resumeAll();

await FirestoreManager().cancelAll();
```

### FirestoreViewModel

The above example uses a general scope (a singleton) but we recommend using `FirestoreViewModel` scopes.

```dart
final viewModel = FirestoreViewModel();

chatsCollection.listen<Chat>(
  viewModel: viewModel,
  results: (Map<String, Chat> chats) async {
    state.chats = chats;
    refresh();
  },
);


/// actions over the reference

chatsCollection.pause();

chatsCollection.resume();

await chatsCollection.cancel();

/// specific-scope actions

viewModel.pauseAll();

viewModel.resumeAll();

viewModel.cancelAll();
```
