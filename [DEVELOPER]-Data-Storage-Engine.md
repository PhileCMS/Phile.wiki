Phile has a simple file based data storage engine.

Use it to persist some data, without a database.

Here are some short examples how to use it:

```
$storage = \Phile\ServiceLocator::getService('Phile_Data_Persistence');

// check first if a key exist before you call `delete` or `get`, else an exception can be thrown.
$storage->has('MyDataRow_123');

// set data to the storage
$storage->set('MyDataRow_123', $data);

// get data from the storage
$storage->get('MyDataRow_123');

// and delete data from the storage
$storage->delete('MyDataRow_123');
```