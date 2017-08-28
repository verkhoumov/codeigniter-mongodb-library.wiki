## Basic methods
### `update(collection[, options])`
Обновить первый найденный документ.

**Syntax**:
```php
function update(string $collection = '', array $options = []): bool
```

**Arguments**:
* `collection` — название коллекции, **required**.
* `options` — параметры выполнения запроса. Более подробную информацию по доступным параметрам можно найти в [официальной документации](http://php.net/manual/ru/mongodb-driver-bulkwrite.update.php) (`updateOptions`) на **PHP.NET**.

**Return**: status of operation, `TRUE` or `FALSE`.

**Example of use**:
```php
// Меняем тип фрукта на "Яблоко".
$this->mongo_db->set('type', 'apple');

// Обновляем первый в списке фрукт. Если в базе нет ни одного фрукта, создаём новый.
$updateStatus = $this->mongo_db->update('fruits', [
    'upsert' => TRUE
]);
```

### `updateAll(collection[, options])`
Updates all found documents. Для реализации метода в `options` автоматически подставляется параметр `multi` в значении `TRUE`.

**Syntax**:
```php
function updateAll(string $collection = '', array $options = []): bool
```

**Arguments**:
* `collection` — название коллекции, **required**.
* `options` — параметры выполнения запроса. Более подробную информацию по доступным параметрам можно найти в [официальной документации](http://php.net/manual/ru/mongodb-driver-bulkwrite.update.php) (`updateOptions`) на **PHP.NET**.

**Return**: status of operation, `TRUE` or `FALSE`.

**Example of use**:
```php
// Меняем цвет кузова и статус наличия.
$this->mongo_db
    ->set([
        'colors.exterior' => 'Alpine White',
        'status'          => 0
    ])
    ->where('make', 'BMW')
    ->where('model', 'M760');

// Обновляем все автомобили марки BMW модели M760.
$updateStatus = $this->mongo_db->updateAll('cars');
```

## Field operations:
### `inc(field[, number])`
Увеличивает значение поля на указанное число.

**Syntax**:
```php
function inc($fields, float $number = 0): self
```

**Arguments**:
* `field` — название поля или массив в формате `[<field1> => <number1>, <field2> => <number2>, ...]`, **required**.
* `number` — can be positive (for increment) or negative (for decrement). Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
// Снизить стоимость первого найденного в корзине телефона 
// на 75.50 рублей, если его стоимость равна 500 рублям.
$updateStatus = $this->mongo_db
    ->inc('phone.cost', -75.50)
    ->where('phone.cost', 500)
    ->update('cart');
```
```php
// Увеличить стоимость всех телефонов в корзине на 25 рублей 
// и понизить приоритет на 1.
$this->mongo_db->inc([
    'phone.cost'     => 25,
    'phone.priority' => -1
]);

$updateStatus = $this->mongo_db->updateAll('cart');
```

### `mul(field[, number])`
Умножает значение поля на указанное число.

**Syntax**:
```php
function mul($fields, float $number = 0): self
```

**Arguments**:
* `field` — название поля или массив в формате `[<field1> => <number1>, <field2> => <number2>, ...]`, **required**.
* `number` — число (положительное или отрицательное), на которое надо умножить значение поля. Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
// Увеличить баланс всех пользователей в 1.5 раза.
$updateStatus = $this->mongo_db->mul('balance', 1.5)->updateAll('users');
```
```php
// Уменьшить баланс на 5% и ежедневный бонус на 25% ...
$this->mongo_db
    ->mul([
        'balance'    => 0.95, 
        'dailyBonus' => 0.75
    ])
    ->where_gte('dailyBonus', 400);

// ... для всех пользователей с ежедневным бонусом >= 400 рублей.
$updateStatus = $this->mongo_db->updateAll('users');
```

### `rename(old[, new])`
Changes initial field name to new.

**Syntax**:
```php
function rename($olds, string $new = ''): self
```

**Arguments**:
* `old` — название поля или массив в формате `[<field1> => <newName1>, <field2> => <newName2>, ...]`, **required**.
* `new` — новое название заданного поля. Если параметр `old` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
// Изменение название поля `tags` в `tagsList`.
$updateStatus = $this->mongo_db->rename('tags', 'tagsList')->updateAll('news');
```
```php
// Изменение названия для нескольких полей.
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
* `field` — название поля или массив в формате `[<field1> => <value1>, <field2> => <value2>, ...]`, **required**.
* `value` — значение поля. Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
// Параметр `levels` будет установлен в значение `3` в любом случае.
// Параметр `types` конструкции `setOnInsert()` будет установлен 
// только в том случае, если не будет найдено ни одного документа 
// с параметром `levels` = 2.
$this->mongo_db
    ->set('levels', 3)
    ->setOnInsert('types', ['stable', 'relase', 'alpha'])
    ->where('levels', 2);

$updateStatus = $this->mongo_db->update('versions');
```
```php
// Устанавливаем текущую даты проверки платежа.
$this->mongo_db->set('checked', $this->mongo_db->date());

// Параметры, устанавливаемые при Insert.
$this->mongo_db->setOnInsert([
    'method.name' => 'G2A', 
    'method.type' => 'VISA'
]);

// Обновляем документы с суммой платежа <= 1000 рублей.
$this->mongo_db->where_lte('summary', 1000.00);

$updateStatus = $this->mongo_db->updateAll('payments');

// Если документов с суммой платежа <= 1000 рублей нету,
// будет выполнена вставка следующего документа:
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
* `field` — название поля или массив в формате `[<field1> => <value1>, <field2> => <value2>, ...]`, **required**.
* `value` — значение поля. Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
// Устанавливаем новый заголовок для новости.
$updateStatus = $this->mongo_db
    ->set('title', 'Best of the title in the world!')
    ->where('_id' => 17)
    ->update('news');
```
```php
// Установка нескольких параметров для документов, найденных по регулярному выражению.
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
* `field` — название поля или массив в формате `[<field1>, <field2>, ..., <fieldN>]`, **required**.

**Return**: `self`.

**Example of use**:
```php
// Удаляем поле с информацией о версии операционной системы.
$updateStatus = $this->mongo_db->unset('sysinfo.OS.version')->updateAll('phones');
```
```php
// Удаляем широту и долготу для всех городов.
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
* `field` — название поля или массив в формате `[<field1> => <value1>, <field2> => <value2>, ...]`, **required**.
* `number` — новое значение поля, если оно меньше изначального. Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
// Уменьшаем цену до 450 рублей для всех услуг, стоимость которых <= 500 рублей.
$this->mongo_db->min('price', 450)->where_lte('price', 500);

$updateStatus = $this->mongo_db->updateAll('services');
```
```php
// Уменьшаем минимальную и максимальную стоимость услуги 
// до 450 и 650 рублей, если их изначальные значения не 
// превышают 500 и 700 рублей соответственно.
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
* `field` — название поля или массив в формате `[<field1> => <value1>, <field2> => <value2>, ...]`, **required**.
* `number` — новое значение поля, если оно больше изначального. Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
// Увеличиваем баланс пользователя с ID = 362 до 2000 рублей, если он меньше.
$updateStatus = $this->mongo_db
    ->max('balance', 2000)
    ->where('_id', 362)
    ->update('users');
```
```php
// Уменьшаем скидку до 5% и увеличиваем общую стоимость товара 
// до 975.25 рублей для корзины с ID = 932 и одним товаром для заказа.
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
* `field` — название поля или массив в формате `[<field1> => <type1>, <field2> => <type2>, ...]`, **required**.
* `type` — формат устанавливаемой даты (`timestamp` for _Timestamp(1410996356, 1)_, `date` for _ISODate('2013-10-02T01:11:18.965Z')_). Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
// Обновляем дату изменения новостного материала с ID = 633.
$updateStatus = $this->mongo_db
    ->setCurrentDate('updated', 'date')
    ->where('_id', 633)
    ->update('news');
```
```php
// Обновляем дату создания и время изменения всех новостных материалов.
$updateStatus = $this->mongo_db->setCurrentDate([
    'created' => 'date', 
    'changed' => 'timestamp'
])->updateAll('news');
```

## Array operations: 
### `$` 
See [**set**](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Update-queries#setfield-value) method.

### `addToSetAll(field[, data])`
Adds all elements of array `data` to the end of source array.

**Syntax**:
```php
function addToSetAll($fields, array $data = []): self
```

**Arguments**:
* `field` — название поля или массив в формате `[<field1> => [<value1>, ... , <valueN>], <field2> => [<value1>, ... , <valueN>], ...]`, **required**.
* `data` — список элементов в формате `[<value1>, <value2>, ... , <valueN>]`, добавляемых в конец указанного массива. Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
// Добавляем новые метки к новостному материалу с ID = 8923.
$updateStatus = $this->mongo_db
    ->addToSetAll('tags', ['2017', 'Android One', 'Leaks'])
    ->where('_id', 8923)
    ->update('news');
```
```php
// Добавляем список версий и авторов для проектов, 
// у которых присутствует все заданные метки.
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
* `field` — название поля или массив в формате `[<field1> => <value1>, <field2> => <value2>, ...]`, **required**.
* `data` — элемент, который будет добавлен в конец указанного массив. Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
// Добавляем в список дней пятницу для всех календарей.
$updateStatus = $this->mongo_db->addToSet('days', 'friday')->updateAll('calendars');
```
```php
// Добавляем в список дней пятницу, а в список месяцев декабрь и ноябрь.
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
* `field` — название поля или список полей в формате `[<field1>, <field2>, ...]`, **required**.

**Return**: `self`.

**Example of use**:
```php
// Удаляем последнюю метку из всех новостей.
$updateStatus = $this->mongo_db->pop('tags')->updateAll('news');
```
```php
// Удаляем последнюю метку и комментарий из всех новостей.
$updateStatus = $this->mongo_db->pop(['tags', 'comments'])->updateAll('news');
```

### `shift(field)`
Deletes first element from array.

**Syntax**:
```php
function shift($fields = ''): self
```

**Arguments**:
* `field` — название поля или список полей в формате `[<field1>, <field2>, ...]`, **required**.

**Return**: `self`.

**Example of use**:
```php
// Удаляем первую метку из всех новостей.
$updateStatus = $this->mongo_db->shift('tags')->updateAll('news');
```
```php
// Удаляем первую метку и комментарий из всех новостей.
$updateStatus = $this->mongo_db->shift(['tags', 'comments'])->updateAll('news');
```

### `pullAll(field[, data])`
Deletes all listed elements from array.

**Syntax**:
```php
function pullAll($fields, array $data = []): self
```

**Arguments**:
* `field` — название поля или массив в формате `[<field1> => [<value1>, ... , <valueN>], <field2> => [<value1>, ... , <valueN>], ...]`, **required**.
* `data` — список элементов в формате `[<value1>, <value2>, ... , <valueN>]`, которые надо удалить из указанного массива. Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
// Удаляем перечисленные факты о Джеке Ма.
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
// Удаляем перечисленные элементы из массивов у пользователя с ID = 1.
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
* `field` — название поля или массив в формате `[<field1> => <value1|condition1>, <field2> => <value2|condition2>, ...]`, **required**.
* `value` — имя удаляемого элемента или условие (все удовлетворяющие условию элементы будут удалены). Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
// Удаляем витамин C из списка витаминов у каждого фрукта.
$updateStatus = $this->mongo_db->pull('vitamins', 'C')->updateAll('fruits');
```
```php
// Удаляем все перечисленные витамины из списка витаминов у первого найденного фрукта.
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
* `field` — название поля, в массив которого будут добавлены новые элементы, **required**.
* `data` — список элементов, которые следует добавить в указанный массив, **required**.
* `options` — параметры добавления элементов в массив.
  * `slice` — limits array with given values, positive (from start), negative (from end).
  * `sort` — sorts array by chosen field. Look [available values](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#sort) in `sort` method description.
  * `position` — specifies place for data insertion in source array.

**Return**: `self`.

**Example of use**:
```php
// Добавить игроков в игру с ID = 100 и отсортировать их по убыванию.
$updateStatus = $this->mongo_db
    ->pushAll(
	'players', 
	['Dmitriy', 'Alexander', 'Git'], 
	['sort' => 'DESC']
    )
    ->where('_id', 100)
    ->update('games');

// То же самое, только список игроков имеет более сложную структуру.
// Обратите внимание на то, как теперь организована сортировка.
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
* `field` — название поля или массив в формате `[<field1> => <value1>, <field2> => <value2>, ...]`, **required**.
* `value` — добавляемое в массив значение. Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
// Добавляем в первую найденную игру нового игрока.
$updateStatus = $this->mongo_db->push('players', 'Jack Ma')->update('games');
```
```php
// Добавляем нового игрока и сводную информацию в статистику 
// относительно текущей временной метки.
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
See [addToSetAll](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Update-queries#addtosetallfield-data) and [pushAll](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Update-queries#pushallfield-data-options) methods.

### `$slice`
See [pushAll](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Update-queries#pushallfield-data-options) method.

### `$sort`
See [pushAll](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Update-queries#pushallfield-data-options) method.

### `$position`
See [pushAll](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Update-queries#pushallfield-data-options) method.

## Bitwise operation:
### `bit(field, type, number)`
Bitwise operation `$bit`.

**Syntax**:
```php
function bit(string $field = '', string $type = '', int $number): self
```

**Arguments**:
* `field` — название поля, **required**.
* `type` — тип операции (`and`, `or`, `xor`), **required**.
* `number` — число для выполнения операции над исходным числом, **required**.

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