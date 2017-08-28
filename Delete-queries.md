### `delete(collection[, options])`
Deletes **first** found document from collection.

**Syntax**:
```php
function delete(string $collection = '', array $options = []): bool
```

**Arguments**:
* `collection` — название коллекции, из которой будет удалён документ, **required**.
* `options` — параметры выполнения запроса. Более подробную информацию по доступным параметрам можно найти в [официальной документации](http://php.net/manual/ru/mongodb-driver-bulkwrite.delete.php) (пункт `deleteOptions`) на **PHP.NET**.

**Return**: будет возвращён статус операции, `TRUE` or `FALSE`.

**Example of use**:
```php
// Удалить первую новость из коллекции.
$deleteStatusA = $this->mongo_db->delete('news');

// Удалить новость с ID = 2953.
$deleteStatusB = $this->mongo_db->where('_id', 2953)->delete('news');
```

### `deleteAll(collection[, options])`
Deletes **all** found documents from collection.

**Syntax**:
```php
function deleteAll(string $collection = '', array $options = []): bool
```

**Arguments**:
* `collection` — название коллекции, из которой будут удалены все удовлетворяющие условям поиска документы, **required**.
* `options` — параметры выполнения запроса. Более подробную информацию по доступным параметрам можно найти в [официальной документации](http://php.net/manual/ru/mongodb-driver-bulkwrite.delete.php) (`deleteOptions`) на **PHP.NET**.

**Return**: будет возвращён статус операции, `TRUE` or `FALSE`.

**Example of use**:
```php
// Удалить все новостные материалы.
$deleteStatusA = $this->mongo_db->deleteAll('news');

// Удалить все скрытые новостные материалы (status = 0).
$deleteStatusB = $this->mongo_db->where('status', 0)->deleteAll('news');
```