### `delete(collection[, options])`
Deletes **first** found document from collection.

**Syntax**:
```php
function delete(string $collection = '', array $options = []): bool
```

**Arguments**:
* `collection` — the name of the collection from which the document will be deleted, **required**.
* `options` — parameters of query execution. More detailed information on available parameters can be found in [official documentation](http://php.net/manual/ru/mongodb-driver-bulkwrite.delete.php) (`deleteOptions`) at **PHP.NET**.

**Return**: operation status, `TRUE` or `FALSE`.

**Example of use**:
```php
// Deletes first news from collection.
$deleteStatus = $this->mongo_db->delete('news');
```
```php
// Deletes news with ID = 2953.
$deleteStatus = $this->mongo_db->where('_id', 2953)->delete('news');
```

### `deleteAll(collection[, options])`
Deletes **all** found documents from collection. To implement the method in `options`, the parameter` limit` is automatically substituted in the value `FALSE`.

**Syntax**:
```php
function deleteAll(string $collection = '', array $options = []): bool
```

**Arguments**:
* `collection` — the name of the collection from which all documents satisfying the conditions of search will be deleted, **required**.
* `options` — parameters of query execution. More detailed information on available parameters can be found in [official documentation](http://php.net/manual/ru/mongodb-driver-bulkwrite.delete.php) (`deleteOptions`) at **PHP.NET**.

**Return**:operation status, `TRUE` or `FALSE`.

**Example of use**:
```php
// Deletes all news.
$deleteStatus = $this->mongo_db->deleteAll('news');
```
```php
// Deletes all hidden news (status = 0).
$deleteStatus = $this->mongo_db->where('status', 0)->deleteAll('news');
```