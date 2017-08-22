## Basic methods: 
### `select([includes][, excludes])`
Creates list of fields during retrieving query result.

**Syntax**:
```php
function select(array $includes = [], array $excludes = []): self
```

**Arguments**:
* `includes` — contains list of fields, which needs to be included in query results.
* `excludes` — contains list of fields, which needs to be excluded from query results.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->select(['_id', 'title', 'cost'])->get('payment');

$this->mongo_db->select([], ['description'])->get('payment');

$this->mongo_db->select(['_id', 'title', 'cost'], ['description'])->get('payment');
```

## Where operators:
### `where(field[, value])`
Analogous of `$eq` in MongoDB. For construction of complex multidimensional queries use this method as a base in cooperation with other operators.

**Syntax**:
```php
function where($fields, $value = ''): self
```

**Arguments**:
* `field` — название поля или массив в формате `[<field1> => <value|condition>, <field2> => <value|condition>, ...]`, **required**.
* `value` — значение искомого поля или условие, построенное с помощью таких методов как `gt`, `lt`, `beth_equal`, `in`, `and`, `or` etc. Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where('cost', 4.50)->get('payment');

$this->mongo_db->where(['cost' => 4.50, 'user.firstname' => 'Alex'])->get('payment');

$this->mongo_db->where('status', ['http' => $this->mongo_db->in([200, 201, 404, 500, 503])])->get('payment');
```

### `gt(number)`
Returns construction for MongoDB operator `$gt`.

**Syntax**:
```php
function gt(float $number): array
```

**Arguments**:
* `number` — число для сравнения, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['cost' => $this->mongo_db->gt(4.50)]);
```

### `where_gt(field[, number])`
`field` value greater than `number` (`field` > `number`).

**Syntax**:
```php
function where_gt($fields, float $number = 0): self
```

**Arguments**:
* `field` — название поля или массив в формате `[<field1> => <number>, <field2> => <number>, ...]`, **required**.
* `number` — число, с которым будет произведено сравнение значения поля. Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_gt('year', 2014)->get('purchase_history');

$this->mongo_db->where_gt(['year' => 2010, 'cost' => 4.99])->get('purchase_history');
```

### `gte(number)`
Returns construction for MongoDB operator `$gte`.

**Syntax**:
```php
function gte(float $number): array
```

**Arguments**:
* `number` — число для сравнения, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['cost' => $this->mongo_db->gte(4.50)]);
```

### `where_gte(field[, number])`
`field` value greater than or equal `number` (`field` >= `number`).

**Syntax**:
```php
function where_gte($fields, float $number = 0): self
```

**Arguments**:
* `field` — название поля или массив в формате `[<field1> => <number>, <field2> => <number>, ...]`, **required**.
* `number` — число, с которым будет произведено сравнение значения поля. Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_gte('cost', 99.9)->get('purchase_history');

$this->mongo_db->where_gte(['cost' => 99.9, 'time' => 147282174234])->get('purchase_history');
```

### `lt(number)`
Returns construction for MongoDB operator `$lt`.

**Syntax**:
```php
function lt(float $number): array
```

**Arguments**:
* `number` — число для сравнения, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['k' => $this->mongo_db->lt(0.567)]);
```

### `where_lt(field[, number])`
`field` value lower than `number` (`field` < `number`).

**Syntax**:
```php
function where_lt($fields, float $number = 0): self
```

**Arguments**:
* `field` — название поля или массив в формате `[<field1> => <number>, <field2> => <number>, ...]`, **required**.
* `number` — число, с которым будет произведено сравнение значения поля. Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_lt('day', 20)->updateAll('datepicker');

$this->mongo_db->where_lt(['day' => 20, 'minute' => 51])->get('datepicker');
```

### `lt(number)`
Returns construction for MongoDB operator `$lte`.

**Syntax**:
```php
function lte(float $number): array
```

**Arguments**:
* `number` — число для сравнения, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['yearsOld' => $this->mongo_db->lte(35)]);
```

### `where_lte(field[, number])`
`field` value lower than or equal `number` (`field` <= `number`).

**Syntax**:
```php
function where_lte($fields, float $number = 0): self
```

**Arguments**:
* `field` — название поля или массив в формате `[<field1> => <number>, <field2> => <number>, ...]`, **required**.
* `number` — число, с которым будет произведено сравнение значения поля. Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_lte('version', 3)->get('phones');

$this->mongo_db->where_lte(['version' => 3, 'count' => 50])->get('phones');
```

### `beth(numberStart, numberEnd)`
Returns construction based on usage of two MongoDB operators: `$gt` and `$lt`.

**Syntax**:
```php
function beth(float $number_start, float $number_end): array
```

**Arguments**:
* `numberStart` — начальное число для сравнения, **required**.
* `numberEnd` — конечное число для сравнения, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['yearsOld' => $this->mongo_db->beth(0, 11)]);
```

### `where_beth(field, numberStart, numberEnd)`
`field` value between `numberStart` and `numberEnd` (`numberStart` < `field` < `numberEnd`).

**Syntax**:
```php
function where_beth(string $field = '', float $number_start, float $number_end): self
```

**Arguments**:
* `field` — название поля, **required**.
* `numberStart` — начальное число для сравнения, **required**.
* `numberEnd` — конечное число для сравнения, **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_beth('phone.version', 0, 11)->get('phones');
```

### `beth_equal(numberStart, numberEnd)`
Returns construction based on usage of two MongoDB operators: `$gte` and `$lte`.

**Syntax**:
```php
function beth_equal(float $number_start, float $number_end): array
```

**Arguments**:
* `numberStart` — начальное число для сравнения, **required**.
* `numberEnd` — конечное число для сравнения, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['yearsOld' => $this->mongo_db->beth_equal(1, 10)]);
```

### `where_beth_equal(field, numberStart, numberEnd)`
`field` value between or equal `numberStart` and/or `numberEnd` (`numberStart` <= `field` <= `numberEnd`).

**Syntax**:
```php
function where_beth_equal(string $field = '', float $number_start, float $number_end): self
```

**Arguments**:
* `field` — название поля, **required**.
* `numberStart` — начальное число для сравнения, **required**.
* `numberEnd` — конечное число для сравнения, **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_beth_equal('phone.version', 1, 10)->get('phones');
```

### `nbeth(numberStart, numberEnd)`
Returns construction based on usage of two MongoDB operators: `$lt` and `$gt`.

**Syntax**:
```php
function nbeth(float $number_start, float $number_end): array
```

**Arguments**:
* `numberStart` — начальное число для сравнения, **required**.
* `numberEnd` — конечное число для сравнения, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['yearsOld' => $this->mongo_db->nbeth(19, 34)]);
```

### `where_nbeth(field, numberStart, numberEnd)`
`field` value NO between `numberStart` and `numberEnd` (`numberStart` > `field` > `numberEnd`).

**Syntax**:
```php
function where_nbeth(string $field = '', float $number_start, float $number_end): self
```

**Arguments**:
* `field` — название поля, **required**.
* `numberStart` — начальное число для сравнения, **required**.
* `numberEnd` — конечное число для сравнения, **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_nbeth('years', 19, 34)->get('users');
```

### `nbeth_equal(numberStart, numberEnd)`
Returns construction based on usage of two MongoDB operators: `$lte` and `$gte`.

**Syntax**:
```php
function nbeth_equal(float $number_start, float $number_end): array
```

**Arguments**:
* `numberStart` — начальное число для сравнения, **required**.
* `numberEnd` — конечное число для сравнения, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['yearsOld' => $this->mongo_db->nbeth_equal(18, 35)]);
```

### `where_nbeth_equal(field, numberStart, numberEnd)`
`field` value NO between or equal `numberStart` and/or `numberEnd` (`numberStart` >= `field` >= `numberEnd`).

**Syntax**:
```php
function where_nbeth_equal(string $field = '', float $number_start, float $number_end): self
```

**Arguments**:
* `field` — название поля, **required**.
* `numberStart` — начальное число для сравнения, **required**.
* `numberEnd` — конечное число для сравнения, **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_nbeth_equal('years', 18, 35)->get('users');
```

### `ne(value)`
Returns construction based on usage MongoDB `$ne` operators (not equal).

**Syntax**:
```php
function ne($value): array
```

**Arguments**:
* `value` — значение для сравнения, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['phone.OS' => $this->mongo_db->ne('ios')]);
```

### `where_ne(field[, value])`
`field` value NOT equal `value` (`field` != `value`).

**Syntax**:
```php
function where_ne($fields, mixed $value = ''): self
```

**Arguments**:
* `field` — название поля или массив в формате `[<field1> => <value>, <field2> => <value>, ...]`, **required**.
* `value` — значение, с которым будет произведено сравнение. Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_ne('phone.os', 'ios')->get('phones');

$this->mongo_db->where_ne(['phone.os' => 'ios', 'phone.type' => 'touch'])->get('phones');
```

### `in(list)`
Returns construction based on usage MongoDB `$in` operators (exists in array).

**Syntax**:
```php
function in(array $list): array
```

**Arguments**:
* `list` — массив с возможными значениями поля, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['number' => $this->mongo_db->in(['one', 'two', 'three', 'four'])]);
```

### `where_in(field[, list])`
`field` value exists in `list` (as PHP function `in_array()`).

**Syntax**:
```php
function where_in($fields, array $list = []): self
```

**Arguments**:
* `field` — название поля или массив в формате `[<field1> => [<value1>, ..., <valueN>], <field2> => [<value1>, ..., <valueN>]]`, **required**.
* `list` — список возможных значений заданного поля. Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_in('number', ['one', 'two', 'three', 'four'])->get('numbers');

$this->mongo_db->where_in(['number' => ['one', 'two', 'four'], 'type' => ['error', 'warning']])->get('numbers');
```

### `nin(list)`
Returns construction based on usage MongoDB `$nin` operators (not exists in array).

**Syntax**:
```php
function nin(array $list): array
```

**Arguments**:
* `list` — список значений, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['version' => $this->mongo_db->nin(['iOS', 'Android'])]);
```

### `where_nin(field[, list])`
`field` value not exists in `list` (as PHP function `in_array()` === `FALSE`).

**Syntax**:
```php
function where_nin($fields, array $list = []): self
```

**Arguments**:
* `field` — название поля или массив в формате `[<field1> => [<value1>, ..., <valueN>], <field2> => [<value1>, ..., <valueN>]]`, **required**.
* `list` — список значений, ни одному из которых не должно соответствовать значение заданного поля. Если параметр `field` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_nin('version', ['ios', 'android'])->get('phones');

$this->mongo_db->where_nin(['version' => ['ios', 'android'], 'type' => ['touch']])->get('phones');
```
## Logical operators:
* or
* or_where
* and
* and_where
* not
* not_where
* nor
* nor_where

## Element operators: 
* exists
* where_exists
* type
* where_type

## Evaluation operators:
* mod
* where_mod
* regex
* like
* where_text ($language, $caseSensitive, $diacriticSensitive)
* textScore
* textScore_sort
* js
* where_js

## Geospatial operators:
Not implemented. Sorry.

## Array operators:
* all
* where_all
* elemMatch
* where_elemMatch
* size
* where_size

## Bitwise operators:
* bitsAllSet
* where_bitsAllSet
* bitsAnySet
* where_bitsAnySet
* bitsAllClear
* where_bitsAllClear
* bitsAnyClear
* where_bitsAnyClear

## Projection operators: 
* findOne
* findOne_elemMatch
* slice

## Sort: 
### `sort(field[, sort])`
Sorts list of documents by field.

**Syntax**:
```php
function sort($fields, mixed $sort = 1): self
```

**Arguments**:
* `field` — название поля или массив в формате `[<field1> => <sort>, <field2> => <sort>, ...]`, **required**.
* `sort` — тип сортировки. Если параметр `field` не является массивом, то **required**.
  * `'DESC'`, `-1` or `FALSE` — for descending sorting.
  * `'ASC'`, `1` or `TRUE` — for ascending sort.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->sort('_id', 'desc')->get('users');

$this->mongo_db->sort(['likes' => 'desc', '_id' => FALSE])->get('users');
```

## Limit & Offset: 
* limit
* offset

## Execute select queries: 
* get
* getWhere
* getOne
* getOneWhere
* count