### `command(command)`
Execute command in MongoDB.

**Syntax**:
```php
function command(array $command = []): array
```

**Arguments**:
* `command` — , **required**.

**Return**: 

**Example of use**:
```php
$this->mongo_db->command(['serverStatus' => TRUE, 'rangeDeleter' => TRUE]);
```

### `aggregate(collection, pipeline[, options])`
Execute aggregation in MongoDB.

**Syntax**:
```php
function command(array $command = []): array
```

**Arguments**:
* `collection` — , **required**.
* `pipeline` — , **required**.
* `options` — .

**Return**: 

**Example of use**:
```php
$this->mongo_db->aggregate('orders', ['$project' => ['cusip' => 1, 'date' => 1, 'price' => 1, '_id' => 0 ]], ['allowDiskUse' => TRUE]);
```