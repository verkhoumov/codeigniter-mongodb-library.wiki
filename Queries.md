## Features
### Queries by several conditions
You can use any number of conditions including duplicating methods
```php
$this->mongo_db
    ->where([
        'method' => 'PayPal',
        'status' => $this->mongo_db->in([1, 2, 3])
    ])
    ->where_gt('price', 100.00)
    ->where_exists('user.name', TRUE)
    ->where_exists('user.city', TRUE);

$result = $this->mongo_db->get('payments');
```


Many methods can be used for one, and for several similar conditions:
```php
// Once condition
$this->mongo_db->where_gt('price', 100.00);
```
```php
// Multiple condition
$this->mongo_db->where_gt([
    'price' => 100.00,
    'year'  => 2015
]);
```

### Condition constructor
Practically any where-method is using constructor method and you can use them too. This methods forms condition itself as of MongoDB syntax.

**Example #1**: search one payment where price greater than 125.75.
```php
$valueGreaterThan = $this->mongo_db->gt(125.75); // = ['$gt' => 125.75]

$this->mongo_db->where('price', $valueGreaterThan);

$result = $this->mongo_db->getOne('payments');
```

**Example #2**: Search for all payments done via listed methods
```php
$this->mongo_db->where([
    'payment.method' => $this->mongo_db->in(['PayPal', 'WebMoney', 'VISA'])
]);

$result = $this->mongo_db->get('payments');
```

### DB field names by dot notation
As you can see from above examples some fields are indicated using dot notation. It works just like in MongoDB out of the box.

```php
// Get list of all users with age equals 18.
$result = $this->mongo_db->getWhere('users', ['generalInfo.yearsOld' => 18]);
```

```js
// Original document should have the following structure:
[
    generalInfo: {
        yearsOld: 18,
        ...
    },
    ...
]
```

## Query groups
### [Select](../wiki/Select-queries)
Basic method: `select`.

Methods: 
* [Where operators](../wiki/Select-queries#where-operators): `where`, `gt`, `where_gt`, `gte`, `where_gte`, etc.
* [Logical operators](../wiki/Select-queries#logical-operators): `or`, `or_where`, `and`, `not`, etc.
* [Element operators](../wiki/Select-queries#element-operators): `exists`, `where_exists`, `type`, `where_type`.
* [Evaluation operators](../wiki/Select-queries#evaluation-operators): `mod`, `where_mod`, `regex`, etc.
* [Geospatial operators](../wiki/Select-queries#geospatial-operators): _not implemented_.
* [Array operators](../wiki/Select-queries#array-operators): `all`, `where_all`, `elemMatch`, etc.
* [Bitwise operators](../wiki/Select-queries#bitwise-operators): `bitsAllSet`, `where_bitsAllSet`, `bitsAnySet`, etc.
* [Projection operators](../wiki/Select-queries#projection-operators): `findOne`, `findOne_elemMatch`, `slice`.
* [Sort](../wiki/Select-queries#sort): `sort`.
* [Limit & Offset](../wiki/Select-queries#limit--offset): `limit`, `offset`.
* [Execute select queries](../wiki/Select-queries#execute-select-queries): `get`, `getWhere`, `getOne`, etc.

Example of use:
```php
$this->mongo_db
    // List of fields that we want to get.
    ->select(['_id', 'name', 'price', 'model'])
    // Cars older then 2011 ...
    ->where_gt('since', 2011)
    // ... and under 2014.
    ->where_lt('since', 2014);

$this->mongo_db
    // Limit the result to 5 records.
    ->limit(5)
    // Sort the list of cars in descending order..
    ->sort('since', 'DESC');

// Get final cars list.
$cars = $this->mongo_db->get('cars');
```

### [Insert](../wiki/Insert-queries)
Basic methods: `insert`, `insertAll`.

Example of use:
```php
$document = [
    'generalInfo' => [
        'nickname' => 'AlexZeus',
        'yearsOld' => 18,
        'city' => 'Moscow'
    ],
    'games' => [
        'installed': ['CS:GO', 'TF2', 'Dota2', 'Overwatch'],
        'mostPlayed': 'TF2'
    ]
];

$insertId = $this->mongo_db->insert('players', $document);
```

### [Update](../wiki/Update-queries)
Basic methods: `update`, `updateAll`.

Methods:
* [Field operations](../wiki/Update-queries#field-operations): `inc`, `mul`, `rename`, etc.
* [Array operations](../wiki/Update-queries#array-operations): `pop`, `shift`, `pull`, etc.
* [Bitwise operation](../wiki/Update-queries#bitwise-operation): `bit`.
* [Isolation operation](../wiki/Update-queries#isolation-operation): `isolated`.

Example of use:
```php
// Increase rating of all apple drinks to 9.42 if their rating is under 9.42.
$this->mongo_db
    ->max('rating', 9.42)
    ->where('fruit', 'apple');

$updateStatus = $this->mongo_db->updateAll('juices');
```

### [Delete](../wiki/Delete-queries)
Basic methods: `delete`, `deleteAll`.

Example of use:
```php
$deleteStatus = $this->mongo_db->where('_id', 2953)->delete('news');
```

### [Commands & Aggregation](../wiki/Commands-and-Aggregation-queries)
Basic methods: `command`, `aggregate`.

Example of use:
```php
// The following example renames a collection named `orders` in the 
// `payments` database to `orders2016` in the `payments` database.
$result = $this->mongo_db->command([
    'renameCollection' => 'payments.orders',
    'to' => 'payments.orders2016'
]);
```