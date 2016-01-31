# What is it?
It's a plugin-specific object to access databases and data storage. Use it to avoid name conflicts when creating databases.

## getDatabase(name, [sid])
Returns a [neDB](https://github.com/louischatriot/nedb) object that you can use to store data. This is a persistent database.

If no `sid` is given, uses the global (`"_global"`) storage for your plugin. If you will use server-specific or global databases depends on your plugin.

The database file will be located at `db/(sid)/(pluginName)/(name).db`

## getStoragePath(name, [sid])
Returns a relative path where you can store anything. If no name is given, defaults to `"_global"`.

This path will be `db/_storage/(sid)/(pluginName)/(name)`. Note that there is no trailing /. The full path is created if it doesn't exist.