### `command(command)`
Execute command in MongoDB. Полный [список команд](https://docs.mongodb.com/manual/reference/command/) можно найти в официальной документации MongoDB.

**Syntax**:
```php
function command(array $command = []): array
```

**Arguments**:
* `command` — массив со списком команд, **required**.

**Return**: массив с результатами выполнения команды.

**Example of use**:
```php
$this->mongo_db->command(['serverStatus' => TRUE, 'rangeDeleter' => TRUE]);
```

### `aggregate(collection, pipeline[, options])`
Execute aggregation in MongoDB. Полный [список операторов] агрегации (https://docs.mongodb.com/manual/reference/operator/aggregation/) можно найти в официальной документации MongoDB.

**Syntax**:
```php
function aggregate(string $collection = '', array $pipeline = [], array $options = []): array
```

**Arguments**:
* `collection` — название коллекции, **required**.
* `pipeline` — запрос агрегации, **required**.
* `options` — опции агрегации.

**Return**: массив с результатами выполнения агрегации.

**Example of use**:
```php
$this->mongo_db->aggregate('orders', ['$project' => ['cusip' => 1, 'date' => 1, 'price' => 1, '_id' => 0 ]], ['allowDiskUse' => TRUE]);
```