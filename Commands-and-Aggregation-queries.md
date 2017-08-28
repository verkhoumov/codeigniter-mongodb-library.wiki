### `command(command)`
Execute command in MongoDB. Полный список команд можно найти в [официальной документации](https://docs.mongodb.com/manual/reference/command/) MongoDB.

**Syntax**:
```php
function command(array $command = []): array
```

**Arguments**:
* `command` — массив со списком команд, **required**.

**Return**: массив с результатами выполнения команды.

**Example of use**:
```php
$result = $this->mongo_db->command([
    'serverStatus' => TRUE, 
    'rangeDeleter' => TRUE
]);
```

### `aggregate(collection, pipeline[, options])`
Execute aggregation in MongoDB. Полный список операторов агрегации можно найти в [официальной документации](https://docs.mongodb.com/manual/reference/operator/aggregation/) MongoDB.

**Syntax**:
```php
function aggregate(string $collection = '', array $pipeline = [], array $options = []): array
```

**Arguments**:
* `collection` — название коллекции, **required**.
* `pipeline` — запрос агрегации, **required**.
* `options` — параметры агрегации. Полный список параметров можно найти в [официальной документации](https://docs.mongodb.com/manual/reference/method/db.collection.aggregate/#db.collection.aggregate) (`options`) MongoDB.

**Return**: массив с результатами выполнения агрегации.

**Example of use**:
```php
$result = $this->mongo_db->aggregate(
    'stocks',
    [
        '$project' => [
            'cusip' => 1, 
            'date'  => 1, 
            'price' => 1, 
            '_id'   => 0 
        ]
    ],
    [
        'allowDiskUse' => TRUE
    ]
);
```