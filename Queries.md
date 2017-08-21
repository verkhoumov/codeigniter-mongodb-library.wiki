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
    ->where_exists('user.city', TRUE)
    ->get('payments');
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
$this->mongo_db
    ->where('price', $valueGreaterThan)
    ->getOne('payments');
```
```php
// Example #2: поиск всех платежей, выполненных перечисленными методами.
$this->mongo_db
    ->where([
        'payment.method' => $this->mongo_db->in(['PayPal', 'WebMoney', 'VISA'])
    ])
    ->get('payments');
```

### DB field names by dot notation
Как Вы могли заметить из примеров выше, некоторые поля указаны с помощью dot notation. Эта возможность встроена непосредственно в MongoDB driver для PHP. Это работает точно так же, как и в MongoDB из коробки.
```php
// Будет получен список всех пользователей в возрасте 18 лет.
$this->mongo_db
    ->where('generalInfo.yearsOld', 18)
    ->get('users');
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
Ключевой метод: `select`.

Основные методы: 
* [Where operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#where-operators): `where`, `gt`, `where_gt`, `gte`, `where_gte`, etc.
* [Element operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#element-operators): `exists`, `where_exists`, `type`, `where_type`.
* [Evaluation operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#evaluation-operators): `mod`, `where_mod`, `regex`, etc.
* [Geospatial operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#geospatial-operators): _not implemented_.
* [Array operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#array-operators): `all`, `where_all`, `elemMatch`, etc.
* [Bitwise operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#bitwise-operators): `bitsAllSet`, `where_bitsAllSet`, `bitsAnySet`, etc.
* [Projection operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#projection-operators): `findOne`, `findOne_elemMatch`, `slice`.
* [Sort](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#sort): `sort`.
* [Limit & Offset](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#limit--offset): `limit`, `offset`.
* [Execute select queries](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#execute-select-queries): `get`, `getWhere`, `getOne`, etc.

Специальные методы:
* [Document type converter](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#document-type-converter): `document_to_array`, `document_to_object`.
* [Document ID](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#document-id): `create_document_id`, `get_document_id`.

Пример использования:
```php
// Будет получен список автомобилей (максимум 5) с датой выпуска 
// между 2011 и 2014 годом, отсортированных по дате выпуска. При 
// этом в информации об автомобиле будет только 4 поля: ID, название, 
// стоимость и модель.
$cars = $this->mongo_db
    ->select(['_id', 'name', 'price', 'model'])
    ->where_gt('since', 2011)
    ->where_lt('since', 2014)
    ->limit(5)
    ->sort('since', 'DESC')
    ->get('cars');
```
***

### [Insert](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Insert-queries)
Ключевые методы: `insert`, `insertAll`.

Пример использования:
```php

```

***

### [Update](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Update-queries)
Ключевые методы: `update`, `updateAll`.

Основные методы:
* [Field operations](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Update-queries#field-operations): `inc`, `mul`, `rename`, etc.
* [Array operations](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Update-queries#array-operations): `pop`, `shift`, `pull`, etc.
* [Bitwise operation](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Update-queries#bitwise-operation): `bit`.
* [Isolation operation](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Update-queries#isolation-operation): `isolated`.

Пример использования:
```php

```

***

### [Delete](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Delete-queries)
Ключевые методы: `delete`, `deleteAll`.

Пример использования:
```php

```

***

### [Commands & Aggregation](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Commands-and-Aggregation-queries)
Ключевые методы: `command`, `aggregate`.

Пример использования:
```php

```