## Basic methods
### `update(collection[, options])`
Updates first found document.

**Syntax**:
```php
function update(string $collection = '', array $options = []): bool
```

**Arguments**:
* `collection` — collection name, **required**.
* `options` — parameters of query execution. More detailed information on available parameters can be found in [official documentation](http://php.net/manual/ru/mongodb-driver-bulkwrite.update.php) (`updateOptions`) at **PHP.NET**.

**Return**: status of operation, `TRUE` or `FALSE`.

**Example of use**:
```php
// Changes fruit type to apple.
$this->mongo_db->set('type', 'apple');

// Updates first fruit in list. If there is no fruit create one.
$updateStatus = $this->mongo_db->update('fruits', [
    'upsert' => TRUE
]);
```

### `updateAll(collection[, options])`
Updates all found documents. To implement the method in `options`, the parameter` multi` is automatically substituted in the value `TRUE`.

**Syntax**:
```php
function updateAll(string $collection = '', array $options = []): bool
```

**Arguments**:
* `collection` — collection name, **required**.
* `options` — parameters of query execution. More detailed information on available parameters can be found in [official documentation](http://php.net/manual/ru/mongodb-driver-bulkwrite.update.php) (`updateOptions`) at **PHP.NET**.

**Return**: status of operation, `TRUE` or `FALSE`.

**Example of use**:
```php
// Changes body color and availability status.
$this->mongo_db
    ->set([
        'colors.exterior' => 'Alpine White',
        'status'          => 0
    ])
    ->where('make', 'BMW')
    ->where('model', 'M760');

// Updates all BMW cars with M760 model.
$updateStatus = $this->mongo_db->updateAll('cars');
```

## Field operations:
### `inc(field[, number])`
Increases field value by specified number.

**Syntax**:
```php
function inc($fields, float $number = 0): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => <number1>, <field2> => <number2>, ...]`, **required**.
* `number` — can be positive (for increment) or negative (for decrement). If `field` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
// Decreases cost of first found phone in cart by 75.50 if it's cost is equal to 500
$updateStatus = $this->mongo_db
    ->inc('phone.cost', -75.50)
    ->where('phone.cost', 500)
    ->update('cart');
```
```php
// Increases cost of all phone in cart by 25 and decreases priority by 1.
$this->mongo_db->inc([
    'phone.cost'     => 25,
    'phone.priority' => -1
]);

$updateStatus = $this->mongo_db->updateAll('cart');
```

### `mul(field[, number])`
Multiplies field value by specified number.

**Syntax**:
```php
function mul($fields, float $number = 0): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => <number1>, <field2> => <number2>, ...]`, **required**.
* `number` — number (positive or negative), by which field value should be multiplied. If `field` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
// Increases balance of all users 1.5 times.
$updateStatus = $this->mongo_db->mul('balance', 1.5)->updateAll('users');
```
```php
// Decreases balance by 5% and daily bonus by 25% ...
$this->mongo_db
    ->mul([
        'balance'    => 0.95, 
        'dailyBonus' => 0.75
    ])
    ->where_gte('dailyBonus', 400);

// ... for all users with daily bonus >= 400.
$updateStatus = $this->mongo_db->updateAll('users');
```

### `rename(old[, new])`
Changes initial field name to new.

**Syntax**:
```php
function rename($olds, string $new = ''): self
```

**Arguments**:
* `old` — field name or array in format `[<field1> => <newName1>, <field2> => <newName2>, ...]`, **required**.
* `new` — new name of specified field. If `old` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
// Changes field name from `tags` to `tagsList`.
$updateStatus = $this->mongo_db->rename('tags', 'tagsList')->updateAll('news');
```
```php
// Changes name for multiple fields.
$updateStatus = $this->mongo_db->rename([
    'tagsList'   => 'tags',
    'pageTitle'  => 'header',
    'popularity' => 'stars'
])->updateAll('news');
```

### `setOnInsert(field[, value])`
Inserts data only while insert operation. Method works only when option `upsert` is `TRUE`, this option applied automatically.

**Syntax**:
```php
function setOnInsert($fields, mixed $value = ''): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => <value1>, <field2> => <value2>, ...]`, **required**.
* `value` — field value. If `field` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
// Sets `levels` parameter to `3` in any case.
// `types` parameter of `setOnInsert()` construction will be set only if no document would be found
// with parameter `levels` = 2.
$this->mongo_db
    ->set('levels', 3)
    ->setOnInsert('types', ['stable', 'relase', 'alpha'])
    ->where('levels', 2);

$updateStatus = $this->mongo_db->update('versions');
```
```php
// Sets current payment date check.
$this->mongo_db->set('checked', $this->mongo_db->date());

// Parameters to be set on Insert.
$this->mongo_db->setOnInsert([
    'method.name' => 'G2A', 
    'method.type' => 'VISA'
]);

// Updates documents with payment amount <= 1000.
$this->mongo_db->where_lte('summary', 1000.00);

$updateStatus = $this->mongo_db->updateAll('payments');

// Inserts listed document if there are no documents with payment amount <= 1000:
// [
//     'checked' => [
//         'milliseconds': 1484852905000
//     ],
//     'method': [
//         'name': 'G2A',
//         'type': 'VISA'
//     ]
// ]
```

### `set(field[, value])`
Adds data in document. Use this method to implement query through positional `$` update operator ([MongoDB manual](https://docs.mongodb.com/manual/reference/operator/update/positional/)).

**Syntax**:
```php
function set($fields, mixed $value = ''): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => <value1>, <field2> => <value2>, ...]`, **required**.
* `value` — fieldvalue. If `field` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
// Sets new title for news.
$updateStatus = $this->mongo_db
    ->set('title', 'Best of the title in the world!')
    ->where('_id' => 17)
    ->update('news');
```
```php
// Sets multiple parameters for documents found with regular expression.
$updateStatus = $this->mongo_db->set([
    'tags'  => ['CodeIgniter', 'PHP', 'MongoDB', '2017'],
    'title' => 'CodeIgniter MongoDB Library',
    'rank'  => 7.43
])->like('title', '.*CodeIgniter.*')->updateAll('news');
```

### `unset(field)`
Deletes one or more fields from document.

**Syntax**:
```php
function unset($fields): self
```

**Arguments**:
* `field` — field name or array in format `[<field1>, <field2>, ..., <fieldN>]`, **required**.

**Return**: `self`.

**Example of use**:
```php
// Deletes field with information about OS version.
$updateStatus = $this->mongo_db->unset('sysinfo.OS.version')->updateAll('phones');
```
```php
// Deletes longitude and latitude for all cities.
$updateStatus = $this->mongo_db->unset([
    'longitude',
    'latitude'
])->updateAll('cities');
```

### `min(field[, number])`
Decreases value to specified if initial is higher.

**Syntax**:
```php
function min($fields, float $number = 0): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => <value1>, <field2> => <value2>, ...]`, **required**.
* `number` — new field value if it's less then original. If `field` is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
// Decreases cost for all services that are <= 500 to 450.
$this->mongo_db->min('price', 450)->where_lte('price', 500);

$updateStatus = $this->mongo_db->updateAll('services');
```
```php
// Decreases minimal and maximal cost of services to 450 and 650 respectively if their original values exceeds 500 and 700 respectively.
$this->mongo_db
    ->min([
        'price.min' => 450,
        'price.max' => 650
    ])
    ->and_where([
        'price.min' => $this->mongo_db->lte(500),
        'price.max' => $this->mongo_db->lte(700)
    ]);

$updateStatus = $this->mongo_db->updateAll('services');
```

### `max(field[, number])`
Increases value to specified if initial value is less.

**Syntax**:
```php
function max($fields, float $number = 0): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => <value1>, <field2> => <value2>, ...]`, **required**.
* `number` — new field value if it's more then original. If `field` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
// Increases balance of a user with  ID = 362 to 2000 if it's less then 2000.
$updateStatus = $this->mongo_db
    ->max('balance', 2000)
    ->where('_id', 362)
    ->update('users');
```
```php
// Decreases discount to 5% and increases total cost of a product to 975.25 for cart with ID = 932 
// and one product for order
$updateStatus = $this->mongo_db
    ->min('discount', 0.05)
    ->max(['summary' => 975.25])
    ->where('_id', 932)
    ->where_size('goods', 1)
    ->update('cart');
```

### `setCurrentDate(field[, type])`
Specify current date in given format.

**Syntax**:
```php
function setCurrentDate($fields, string $type = ''): self
```

**Arguments**:
* `field` — field name or arry in format `[<field1> => <type1>, <field2> => <type2>, ...]`, **required**.
* `type` — date format (`timestamp` for _Timestamp(1410996356, 1)_, `date` for _ISODate('2013-10-02T01:11:18.965Z')_). If `field` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
// Updates change date of news with ID = 633.
$updateStatus = $this->mongo_db
    ->setCurrentDate('updated', 'date')
    ->where('_id', 633)
    ->update('news');
```
```php
// Updates creation date and edit time of all news.
$updateStatus = $this->mongo_db->setCurrentDate([
    'created' => 'date', 
    'changed' => 'timestamp'
])->updateAll('news');
```

## Array operations: 
### `$` 
See [**set**](#setfield-value) method.

### `addToSetAll(field[, data])`
Adds all elements of array `data` to the end of source array.

**Syntax**:
```php
function addToSetAll($fields, array $data = []): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => [<value1>, ... , <valueN>], <field2> => [<value1>, ... , <valueN>], ...]`, **required**.
* `data` — list of elements in format `[<value1>, <value2>, ... , <valueN>]`, added to the end of specified array. If `field` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
// Adds new tags to news with ID = 8923.
$updateStatus = $this->mongo_db
    ->addToSetAll('tags', ['2017', 'Android One', 'Leaks'])
    ->where('_id', 8923)
    ->update('news');
```
```php
// Adds list of versions and authors for projects that have all specified tags.
$updateStatus = $this->mongo_db
    ->addToSetAll([
        'versions'     => ['1.0.0', '1.0.1', '1.0.2', '1.0.3'], 
        'contributors' => ['Dmitriy', 'Alexander']
    ])
    ->where_all('tags', ['CodeIgniter', 'MongoDB', 'PHP'])
    ->updateAll('projects');
```

### `addToSet(field[, data])`
Adds `data` to the end of source array.

**Syntax**:
```php
function addToSet($fields, mixed $data = ''): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => <value1>, <field2> => <value2>, ...]`, **required**.
* `data` — elements that would be added to the end of specified arrat. If `field` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
// Adds friday to days list for all calendars.
$updateStatus = $this->mongo_db->addToSet('days', 'friday')->updateAll('calendars');
```
```php
// Adds friday to the days list, and december and november to the months list.
$this->mongo_db
    ->addToSet([
        'days'   => 'friday',
        'months' => ['december', 'november']
    ])
    ->where_nin([
        'days'   => ['friday'],
        'months' => ['december', 'november']
    ]);

$updateStatus = $this->mongo_db->updateAll('calendars');
```

### `pop(field)`
Deletes last element from array.

**Syntax**:
```php
function pop($fields = ''): self
```

**Arguments**:
* `field` — field name or array in format `[<field1>, <field2>, ...]`, **required**.

**Return**: `self`.

**Example of use**:
```php
// Delets last tag from all news.
$updateStatus = $this->mongo_db->pop('tags')->updateAll('news');
```
```php
// Deletes last tag and comment from all news.
$updateStatus = $this->mongo_db->pop(['tags', 'comments'])->updateAll('news');
```

### `shift(field)`
Deletes first element from array.

**Syntax**:
```php
function shift($fields = ''): self
```

**Arguments**:
* `field` — field name or list of fields in format `[<field1>, <field2>, ...]`, **required**.

**Return**: `self`.

**Example of use**:
```php
// Deletes first tag from all news.
$updateStatus = $this->mongo_db->shift('tags')->updateAll('news');
```
```php
// Deletes first tag and comment from all news.
$updateStatus = $this->mongo_db->shift(['tags', 'comments'])->updateAll('news');
```

### `pullAll(field[, data])`
Deletes all listed elements from array.

**Syntax**:
```php
function pullAll($fields, array $data = []): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => [<value1>, ... , <valueN>], <field2> => [<value1>, ... , <valueN>], ...]`, **required**.
* `data` — elements list in format `[<value1>, <value2>, ... , <valueN>]`, that should be deleted from specified array. If `field` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
// Deletes listed facts about Jack Ma.
$updateStatus = $this->mongo_db
    ->pullAll('facts', [
        'Jack', 'Ma', 'loves', 'the', 'girls', ':)'
    ])
    ->where([
        'firstName'  => 'Jack',
        'secondName' => 'Ma'
    ])
    ->update('users');
```
```php
// delete the listed elements from arrays for the user with ID = 1.
$this->mongo_db->pullAll([
    'facts' => ['I', 'love', 'my', 'mom'], 
    'list' => ['One', 'Two', 3, 4, 'Five']
])->where('_id', 1);

$updateStatus = $this->mongo_db->update('users');
```

### `pull(field[, value])`
Deletes all listed elements satisfying given conditions from array.

**Syntax**:
```php
function pull($fields, mixed $value = ''): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => <value1|condition1>, <field2> => <value2|condition2>, ...]`, **required**.
* `value` — the name of the element to be deleted, or the condition (all elements that satisfy the condition will be deleted). If the `field` parameter is not an array, then ** required **.

**Return**: `self`.

**Example of use**:
```php
// Deletes vitamin C from list of vitamins of all fruits.
$updateStatus = $this->mongo_db->pull('vitamins', 'C')->updateAll('fruits');
```
```php
// Deletes all listed vitamins from list of vitamins of first found fruit.
$updateStatus = $this->mongo_db
    ->pull([
        'vitamins' => $this->mongo_db->in(['C', 'D', 'B'])
    ])
    ->update('fruits');
```

### `pushAll(field, data[, options])`
Adds all listed data into document.

**Syntax**:
```php
function pushAll(string $field = '', array $data = [], array $options = []): self
```

**Arguments**:
* `field` — the name of the field to which new elements will be added, **required**.
* `data` — list of items to add to the specified array, **required**.
* `options` — options for adding elements to array.
  * `slice` — limits array with given values, positive (from start), negative (from end).
  * `sort` — sorts array by chosen field. Look [available values](../wiki/Select-queries#sort) in `sort` method description.
  * `position` — specifies place for data insertion in source array.

**Return**: `self`.

**Example of use**:
```php
// Adds players to the game with ID = 100 and sort them by descending.
$updateStatus = $this->mongo_db
    ->pushAll(
	'players', 
	['Dmitriy', 'Alexander', 'Git'], 
	['sort' => 'DESC']
    )
    ->where('_id', 100)
    ->update('games');

// Same as above but list of players has more complex structure.
// Note how sorting organized now.
$updateStatus = $this->mongo_db
    ->pushAll(
        'players', 
        [
            ['nickname' => 'Dmitriy',   'score' => 33],
            ['nickname' => 'Alexander', 'score' => 37],
            ['nickname' => 'Git',       'score' => 26]
        ], 
        [
            'sort'  => ['score' => -1],
            'slice' => 3
        ]
    )
    ->where('_id', 100)
    ->update('games');
```

### `push(field[, value])`
Adds new values to source array.

**Syntax**:
```php
function push($fields, $value = ''): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => <value1>, <field2> => <value2>, ...]`, **required**.
* `value` — value added to the array. If `field` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
// Adds new player to first found game.
$updateStatus = $this->mongo_db->push('players', 'Jack Ma')->update('games');
```
```php

Add a new player and aggregate information to the statistics relative to the current timestamp.
$updateStatus = $this->mongo_db
    ->push([
        'players'       => 'Jack Ma',
        'stats.time'    => $this->mongo_db->time(),
        'stats.players' => 89, 
        'stats.score'   => 1937
    ])
    ->where('_id', 5)
    ->update('games');
```

### `$each`
See [addToSetAll](#addtosetallfield-data) and [pushAll](#pushallfield-data-options) methods.

### `$slice`
See [pushAll](#pushallfield-data-options) method.

### `$sort`
See [pushAll](#pushallfield-data-options) method.

### `$position`
See [pushAll](#pushallfield-data-options) method.

## Bitwise operation:
### `bit(field, type, number)`
Bitwise operation `$bit`.

**Syntax**:
```php
function bit(string $field = '', string $type = '', int $number): self
```

**Arguments**:
* `field` — field name, **required**.
* `type` — operation type (`and`, `or`, `xor`), **required**.
* `number` — number to perform an operation on the original number, **required**.

**Return**: `self`.

**Example of use**:
```php
$updateStatus = $this->mongo_db->bit('score', 'and', 50)->updateAll('games');
```

## Isolation operation:
### `isolated()`
Prevents a write operation that affects multiple documents from yielding to other reads or writes once the first document is written. By using the `$isolated` option, you can ensure that no client sees the changes until the operation completes or errors out.

**Syntax**:
```php
function isolated(): self
```

**Return**: `self`.

**Example of use**:
```php
$updateStatus = $this->mongo_db->isolated()->max('score', 2000)->updateAll('games');
```