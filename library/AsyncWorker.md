# Asynchronous Worker

The cache server has a thread for each slave server connection. There are times when some work needs to be done that would take enough time to slow down the slave server thread. For this purpose the cache server has a separate thread that is called asynchronous worker. The core uses it for user registration, for example.

The asynchronous worker is in the `AsyncWorker` class and can be called with the `AsyncWorker.call()` method. Let's take a look at the example (taken from the core and modified):
```
server.asyncWorker.call('user.register', c.id,
  { id: 10, name: 'Test', password: '123' }, registerWorker, registerResponse);
```

The first argument is the call name. It should be unique in your project and will be used in log. The second one is the slave server ID. The third one is an anonymous object with request parameters. The fourth and fifth arguments are methods to call. The worker method is called in the asynchronous worker thread, the response method in the main cache server worker thread.

Note that since the worker method runs in the asynchronous worker thread, it is better to use the `AsyncWorker.query()` method to make requests to the database instead of the usual `CacheServer.query()`.

Also, note that the thread response method runs in is the main cache server worker thread. This is not one of slave server clients worker threads. It is mostly used for cache server low-level internals. You can call `SlaveClient.notify()` in it if you want to, this method is thread-safe.

Let's see the contents of worker and response methods:
```
  function registerWorker(serverID: Int, params: { id: Int, name: String, password: String })
    {
      server.asyncWorker.query(
        "INSERT INTO Users (ID, Name, Password) " +
        "VALUES (" + params.id + "," + server.quote(params.name) + "," +
        server.quote(params.password) + ")");
    }

  function registerResponse(serverID: Int, params: Dynamic)
    {}
```

### `snipe.slave.CacheConnection.asyncQuery()`

This method deserves a special mention. It sends a SQL query to the cache server for asynchronous execution and immediately returns. After the query was completed its results are returned to this slave server into the callback given as an argument.

This method is intended to be used as a shortcut for potentially slow SQL queries that might take a lot of time to process and therefore need to be offloaded from the main slave server thread.

For example:
```
  server.cacheConnection.asyncQuery(c.connectionID,
    "SELECT ID, NetworkType, NetworkID FROM Users WHERE ID IN (" +
      array.join(",") + ")", { test: 1 },
    function (client, res: List<Dynamic>, params: Dynamic)
      {
        if (client == null)
          return;

        if (res == null)
          res = new List();

        client.response('user.getFriends',
          { errorCode: 'ok', list: res, test: params.test });
      }
    );
```

In this example we pass the list of user IDs into the query that is ran in the asynchronous worker on the cache server. The results of the query will be passed back to the slave server into the given callback as an argument. We also supply the client connection ID to the API. That will allow the callback to use the client instance. We can also pass additional parameters object to the callback.

Note the check for client variable to be null. During the time that passes from the initial call to the response the client might have been disconnected.

