## Basic methods
### `update(collection[, options])`
Updates existing document.

**Syntax**:
```php
function update(string $collection = '', array $options = []): bool
```

**Arguments**:
* `collection` — , **required**.
* `options` — .

**Return**: status of operation, `TRUE` or `FALSE`.

**Example of use**:
```php
$this->mongo_db->set('type', 'juice')->update('fruits', ['upsert' => TRUE]);
```

### `updateAll(collection[, options])`
Updates all found documents. Parameter 'multi' automatically applied for documents update.

**Syntax**:
```php
function updateAll(string $collection = '', array $options = []): bool
```

**Arguments**:
* `collection` — , **required**.
* `options` — .

**Return**: status of operation, `TRUE` or `FALSE`.

**Example of use**:
```php
$this->mongo_db->set('type', 'juice')->updateAll('fruits');
```

## Field operations:
### `inc(field[, number])`
Увеличивает значение поля (параметр `field`) на указанное число (параметр `number`).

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
$this->mongo_db->inc('phone.cost', -75.50)->where('phone-cost', 500)->update('cart');

$this->mongo_db->inc(['phone.cost' => 25, 'phone.priority' => -1])->update('cart');
```

### `mul(field[, number])`
Умножает значение поля (параметр `field`) на указанное число (параметр `number`).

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
$this->mongo_db->mul('money', 2)->update('course');

$this->mongo_db->mul(['money' => 2, 'rubbles' => 0.9])->update('course');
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
$this->mongo_db->rename('tags', 'tag_list')->update('news');

$this->mongo_db->rename(['tag_list' => 'tags', 'news.title' => 'news.head', 'popularity' => 'stars'])->update('news');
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
$this->mongo_db->setOnInsert('status.variants', ['stable', 'relase', 'alpha'])->update('statuses');

$this->mongo_db->setOnInsert(['status.code' => 'stable', 'status.priority' => 100])->update('statuses');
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
$this->mongo_db->set('title', 'Super news')->where('_id' => 999)->update('news');

$this->mongo_db->set(['tags' => ['tagA', 'tagB', 'tagC'], 'title' => 'Super news', 'rank' => 0])->updateAll('news');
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
$this->mongo_db->unset('phone.cost')->update('phones');

$this->mongo_db->unset(['city.code', 'city.attitude'])->update('cities');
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
$this->mongo_db->min('count', 10)->update('cart');

$this->mongo_db->min(['count' => 50, 'price' => 999])->update('cart');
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
$this->mongo_db->max('cost', 2000)->update('cart');

$this->mongo_db->max(['cost' => 2000, 'stars' => 15])->update('cart');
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
$this->mongo_db->setCurrentDate('article.date', 'date')->updateAll('news');

$this->mongo_db->setCurrentDate(['article.date' => 'date', 'last_change' => 'timestamp'])->where('_id', 19)->update('news');
```

## Array operations: 
* $ (see `set`)
* addToSetAll
* addToSet
* pop
* shift
* pullAll
* pull
* pushAll
* push
* $each (see `addToSetAll` & `pushAll`)
* $slice (see `pushAll`)
* $sort (see `pushAll`)
* $position (see `pushAll`)

## Bitwise operation:
* bit

## Isolation operation:
* isolated