## Features
### Queries by several conditions
При реализации запроса Вы можете использовать любое количество условий, в том числе дублируя методы.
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

Многие методы можно использовать как для одного, так и для нескольких однотипных условий:
```php
// Once condition:
$this->mongo_db->where_gt('price', 100.00);
```
```php
// Multiple condition:
$this->mongo_db->where_gt([
    'price' => 100.00,
    'year'  => 2015
]);
```

### Condition constructor
Практически каждый where-метод использует метод-конструктор и Вы тоже можете их использовать. Это такие методы, которые формируют непосредственно само условие согласно орфографии MongoDB.
```php
// Example #1: search one payment where price greater than 125.75.
$valueGreaterThan = $this->mongo_db->gt(125.75); // = ['$gt' => 125.75]
$this->mongo_db->where('price', $valueGreaterThan);
$result = $this->mongo_db->getOne('payments');
```
```php
// Example #2: поиск всех платежей, выполненных перечисленными методами.
$this->mongo_db->where([
    'payment.method' => $this->mongo_db->in(['PayPal', 'WebMoney', 'VISA'])
]);

$result = $this->mongo_db->get('payments');
```

### DB field names by dot notation
Как Вы могли заметить из примеров выше, некоторые поля указаны с помощью dot notation. Эта возможность встроена непосредственно в MongoDB driver для PHP. Это работает точно так же, как и в MongoDB из коробки.
```php
// Будет получен список всех пользователей в возрасте 18 лет.
$result = $this->mongo_db->getWhere('users', ['generalInfo.yearsOld' => 18]);
```

```js
// Искомый документ должен иметь следующую структуру:
[
    generalInfo: {
        yearsOld: 18,
        ...
    },
    ...
]
```

## Query groups
### [Select](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries)
Basic method: `select`.

Methods: 
* [Where operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#where-operators): `where`, `gt`, `where_gt`, `gte`, `where_gte`, etc.
* [Logical operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#logical-operators): `or`, `or_where`, `and`, `not`, etc.
* [Element operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#element-operators): `exists`, `where_exists`, `type`, `where_type`.
* [Evaluation operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#evaluation-operators): `mod`, `where_mod`, `regex`, etc.
* [Geospatial operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#geospatial-operators): _not implemented_.
* [Array operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#array-operators): `all`, `where_all`, `elemMatch`, etc.
* [Bitwise operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#bitwise-operators): `bitsAllSet`, `where_bitsAllSet`, `bitsAnySet`, etc.
* [Projection operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#projection-operators): `findOne`, `findOne_elemMatch`, `slice`.
* [Sort](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#sort): `sort`.
* [Limit & Offset](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#limit--offset): `limit`, `offset`.
* [Execute select queries](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#execute-select-queries): `get`, `getWhere`, `getOne`, etc.

Example of use:
```php
$this->mongo_db
    // Список полей, которые мы хотим получить.
    ->select(['_id', 'name', 'price', 'model'])
    // Автомобили старше 2011 года ...
    ->where_gt('since', 2011)
    // ... и младше 2014 года.
    ->where_lt('since', 2014);

$this->mongo_db
    // Ограничиваем результат 5 записями.
    ->limit(5)
    // Сортируем список автомобилей по убыванию даты выпуска.
    ->sort('since', 'DESC');

// Получаем итоговый список автомобилей.
$cars = $this->mongo_db->get('cars');
```

### [Insert](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Insert-queries)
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

### [Update](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Update-queries)
Basic methods: `update`, `updateAll`.

Methods:
* [Field operations](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Update-queries#field-operations): `inc`, `mul`, `rename`, etc.
* [Array operations](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Update-queries#array-operations): `pop`, `shift`, `pull`, etc.
* [Bitwise operation](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Update-queries#bitwise-operation): `bit`.
* [Isolation operation](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Update-queries#isolation-operation): `isolated`.

Example of use:
```php
// Увеличение рейтинга всех яблочных напитков до 9.42, если их рейтинг ниже.
$this->mongo_db
    ->max('rating', 9.42)
    ->where('fruit', 'apple');

$updateStatus = $this->mongo_db->updateAll('juices');
```

### [Delete](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Delete-queries)
Basic methods: `delete`, `deleteAll`.

Example of use:
```php
$deleteStatus = $this->mongo_db->where('_id', 2953)->delete('news');
```

### [Commands & Aggregation](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Commands-and-Aggregation-queries)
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