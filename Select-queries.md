## Basic methods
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

## Where operators
### `where(field[, value])`
Analogous of `$eq` in MongoDB. For construction of complex multidimensional queries use this method as a base in cooperation with other operators.

**Syntax**:
```php
function where($fields, $value = ''): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => <value|condition>, <field2> => <value|condition>, ...]`, **required**.
* `value` — value of original field or condition created with such methods as `gt`, `lt`, `beth_equal`, `in`, `and`, `or` etc. If `field` parameter is not an array, then **required**.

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
* `number` — number for comparison, **required**.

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
* `field` — field name or array in format `[<field1> => <number>, <field2> => <number>, ...]`, **required**.
* `number` — the number with which the field value will be compared. If `field`parameter is not an array, then **required**.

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
* `number` — the number for comparison, **required**.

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
* `field` — field name or array in format `[<field1> => <number>, <field2> => <number>, ...]`, **required**.
* `number` — the number with which the field value will be compared. If `field`parameter is not an array, then **required**.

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
* `number` — the number for comparison, **required**.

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
* `field` — field name or array in format `[<field1> => <number>, <field2> => <number>, ...]`, **required**.
* `number` — the number with which the field value will be compared. If `field`parameter is not an array, then **required**.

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
* `number` — the number for comparison, **required**.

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
* `field` — field name or array in format `[<field1> => <number>, <field2> => <number>, ...]`, **required**.
* `number` — the number with which the field value will be compared. If `field`parameter is not an array, then **required**.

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
* `numberStart` — first number for comparison, **required**.
* `numberEnd` — last number for comparison, **required**.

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
* `field` — field name, **required**.
* `numberStart` — first number for comparison, **required**.
* `numberEnd` — last number for comparison, **required**.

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
* `numberStart` — first number for comparison, **required**.
* `numberEnd` — last number for comparison, **required**.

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
* `field` — field name, **required**.
* `numberStart` — first number for comparison, **required**.
* `numberEnd` — last number for comparison, **required**.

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
* `numberStart` — first number for comparison, **required**.
* `numberEnd` — last number for comparison, **required**.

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
* `field` — field name, **required**.
* `numberStart` — first number for comparison, **required**.
* `numberEnd` — last number for comparison, **required**.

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
* `numberStart` — first number for comparison, **required**.
* `numberEnd` — last number for comparison, **required**.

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
* `field` — field name, **required**.
* `numberStart` — first number for comparison, **required**.
* `numberEnd` — last number for comparison, **required**.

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
* `value` — value for comparison, **required**.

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
* `field` — field name or array in format `[<field1> => <value>, <field2> => <value>, ...]`, **required**.
* `value` — the number with which the field value will be compared. If `field`parameter is not an array, then **required**.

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
* `list` — array with possible field values, **required**.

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
* `field` — field name or array in format `[<field1> => [<value1>, ..., <valueN>], <field2> => [<value1>, ..., <valueN>]]`, **required**.
* `list` — list of all possible values of specified field. If `field` parameter is not an array, then **required**.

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
* `list` — list of values, **required**.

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
* `field` — field name or array in format `[<field1> => [<value1>, ..., <valueN>], <field2> => [<value1>, ..., <valueN>]]`, **required**.
* `list` — list of values, none of which must match the value of the specified field. If `field` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_nin('version', ['ios', 'android'])->get('phones');

$this->mongo_db->where_nin(['version' => ['ios', 'android'], 'type' => ['touch']])->get('phones');
```

## Logical operators
### `or(conditions)`
Returns construction based on usage MongoDB `$or` operators.

**Syntax**:
```php
function or(array $conditions): array
```

**Arguments**:
* `conditions` — list of conditions, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->or(['user.name' => 'Alex', 'city' => 'Moscow', 'years' => $this->mongo_db->gte(18)]);
```

### `or_where(conditions)`
List of conditions, where at least one of listed should be fulfilled (`fieldA` = `valueA` OR `fieldB` = `valueB` OR ...).

**Syntax**:
```php
function or_where(array $conditions): self
```

**Arguments**:
* `conditions` — list of conditions, **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->or_where(['years' => $this->mongo_db->gte(18), 'name' => 'Dima'])->get('users');
```

### `and(conditions)`
Returns construction based on usage MongoDB `$and` operators.

**Syntax**:
```php
function and(array $conditions): array
```

**Arguments**:
* `conditions` — список условий, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->and(['price' => 100, 'type' => 'keyboard']);
```

### `and_where(conditions)`
List of all conditions, which should be fulfilled. (`fieldA` = `valueA` AND `fieldB` = `valueB` AND ...).

**Syntax**:
```php
function and_where(array $conditions): self
```

**Arguments**:
* `conditions` — list of conditions, **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->and_where(['type' => 'keyboard', 'cost' => $this->mongo_db->gt(1980.50)])->get('purchase');
```

### `not(condition)`
Returns construction based on usage MongoDB `$not` operators.

**Syntax**:
```php
function not($condition): array
```

**Arguments**:
* `condition` — condition that the field must not match, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['price' => $this->mongo_db->not($this->mongo_db->lte(600))]);
```

### `not_where(field[, condition])`
Field or list of fields which does not satisfy specified conditions.

**Syntax**:
```php
function not_where($fields, mixed $condition = ''): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => <condition>, <field2> => <condition>, ...]`, **required**.
* `condition` — condition that the field must not match. If `field` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->not_where('price', $this->mongo_db->lte(600))->get('collection');

$this->mongo_db->not_where(['item.type' => $this->mongo_db->nin(['phone', 'keyboard']), 'cost' => $this->mongo_db->lt(99.90)])->get('collection');
```

### `nor(conditions)`
Returns construction based on usage MongoDB `$nor` operators.

**Syntax**:
```php
function nor(array $conditions): array
```

**Arguments**:
* `condition` — list of conditions, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->nor(['price' => 1.99, 'sale' => TRUE]);
```

### `nor_where(conditions)`
Detailed information presented in MongoDB [documentation](https://docs.mongodb.com/manual/reference/operator/query/nor/).

**Syntax**:
```php
function nor_where(array $conditions): self
```

**Arguments**:
* `conditions` — список условий, **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->nor_where(['price' => 1.99, 'sale' => TRUE])->get('cart');
```

## Element operators
### `exists(isExists)`
Returns construction based on usage MongoDB `$exists` operators.

**Syntax**:
```php
function exists(bool $exists): array
```

**Arguments**:
* `isExists` — Is the presence of a parameter in the document structure necessary, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['user.country' => $this->mongo_db->exists(TRUE)]);
```

### `where_exists(field[, isExists])`
Field or list of fields which must be presented (or not presented) in document.

**Syntax**:
```php
function where_exists($fields, bool $exists = FALSE): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => <boolean>, <field2> => <boolean>, ...]`, **required**.
* `isExists` — Is the presence of a parameter in the document structure necessary. If `field` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_exists('user.country', TRUE)->get('users');

$this->mongo_db->where_exists(['user.city' => TRUE, 'user.banned_reason' => FALSE])->get('users');
```

### `type(type)`
Returns construction based on usage MongoDB `$type` operators. List of available data types presented in MongoDB [documentation](https://docs.mongodb.com/manual/reference/operator/query/type/).

**Syntax**:
```php
function type($type): array
```

**Arguments**:
* `type` — the format of the data stored in the data field specified in MongoDB format
 `BSON type number` or`String alias`, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['js_code' => $this->mongo_db->type('javascript')]);
```

### `where_type(field[, type])`
Field or list of fields and data type of values of all fields Double, String, ObjectID, etc). List of available data types presented in MongoDB [documentation](https://docs.mongodb.com/manual/reference/operator/query/type/).

**Syntax**:
```php
function where_type($fields, $type = ''): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => <BSON type number|String alias>, <field2> => <BSON type number|String alias>, ...]`, **required**.
* `type` — the format of the data stored in the data field specified in MongoDB format `BSON type number` или `String alias`. If `field` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_type('js_code', 'javascript')->get('collection');

$this->mongo_db->where_type(['js_code' => 'javascript', 'create_at' => 'date'])->get('collection');
```

## Evaluation operators
### `mod(divisor, remainder)`
Returns construction based on usage MongoDB `$mod` operators.

**Syntax**:
```php
function mod(float $divisor, float $remainder): array
```

**Arguments**:
* `divisor` is **required**.
* `remainder` is **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['cost' => $this->mongo_db->mod(4, 2)]);
```

### `where_mod(field, divisor, remainder)`
Division of `field` on `divisor` as such that modulo `remainder`. Note that with irrational division problems with result occurs (problem occurs on MongoDB level).

**Syntax**:
```php
function where_mod(string $field = '', float $divisor, float $remainder): self
```

**Arguments**:
* `field` — field name, the modulo result of which should be checked, **required**.
* `divisor` is **required**.
* `remainder` is **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_mod('cost', 4, 2)->get('collection');
```

### `regex(regex[, flags][, enableStartWildcard][, enableEndWildcard])`
Returns regular expression constructed with help of MongoDB\BSON\Regex.

**Syntax**:
```php
function regex(string $regex = '', string $flags = 'i', bool $enable_start_wildcard = TRUE, bool $enable_end_wildcard = TRUE): Regex
```

**Arguments**:
* `regex` — A regular expression that must match the field value, **required**.
* `flags` — regex flags (`i`, `U`, `g`, etc).
* `enableStartWildcard` — should the carriage of the beginning of the line be used.
* `enableEndWildcard` — should the carriage of the end of the line be used.

**Return**: `Regex`.

**Example of use**:
```php
$this->mongo_db->where(['user.name' => $this->mongo_db->regex('Dmitr(i|y)i', iU, FALSE)])->get('users');
```

### `like(field, regex[, flags][, enableStartWildcard][, enableEndWildcard])`
Search by `field`, that satisfies specified regular expression.

**Syntax**:
```php
function like(string $field = '', string $regex = '', string $flags = 'i', bool $enable_start_wildcard = TRUE, bool $enable_end_wildcard = TRUE): self
```

**Arguments**:
* `field` — The name of the field whose value will be checked against the regular expression, **required**.
* `regex` — A regular expression that must match the field value, **required**.
* `flags` — regex flags (`i`, `U`, `g`, etc).
* `enableStartWildcard` — should the carriage of the beginning of the line be used.
* `enableEndWildcard` — should the carriage of the end of the line be used.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->like('user.name', 'alex')->get('users');
```

### `where_text(text[, options])`
Full text search.

**Syntax**:
```php
function where_text(string $text, array $options = []): self
```

**Arguments**:
* `text` — search term, **required**.
* `options` — full text search options.
  * `language` (`$language`) — search language [MongoDB docs](https://docs.mongodb.com/manual/reference/text-search-languages/#text-search-languages).
  * `case` (`$caseSensitive`) — case sensitive, by default is `FALSE`.
  * `diacritic` (`$diacriticSensitive`) — diacritic symbols sensitive, by default is `FALSE`.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_text('cake', ['caseSensitive' => TRUE])->get('collection');
```

### `textScore_sort(resultField)`
Used when full text search for sorting results.

**Syntax**:
```php
function textScore_sort(string $result_field = ''): self
```

**Arguments**:
* `resultField` — field name with relevant value of search result, **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_text('tea cup')->textScore('score')->textScore_sort('score')->get('book');
```

### `textScore(resultField[, sort])`
Used when full text search for recording text relevant value of each found document to specified field.

**Syntax**:
```php
function textScore(string $result_field = '', bool $sort = FALSE): self
```

**Arguments**:
* `resultField` — field name, place where text relevant value will be recorded, **required**.
* `sort` — should sort search results by relevant value?

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_text('tea cup')->textScore('score', TRUE)->get('book');
```

### `js(JavaScript)`
Returns construction based on usage MongoDB `$where` operators.

**Syntax**:
```php
function js(string $js = ''): array
```

**Arguments**:
* `JavaScript` — JavaScript function as string, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->js('function() { return (this.credits == this.debits) }');
```

### `where_js(JavaScript)`
Use JavaScript to search documents.

**Syntax**:
```php
function where_js(string $js = ''): self
```

**Arguments**:
* `JavaScript` — JavaScript function as string, **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_js('function() { return (this.credits == this.debits) }')->get('economics');
```

## Geospatial operators
Not implemented. Sorry.

## Array operators
### `all(list)`
Returns construction based on usage of MongoDB `$all` operator.

**Syntax**:
```php
function all(array $list): array
```

**Arguments**:
* `list` — list of elements that should contain an array, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['article.tags' => $this->mongo_db->all(['news', 'yellow', 'trades'])])->get('news');
```

### `where_all(field[, list])`
Field contains each value.

**Syntax**:
```php
function where_all($fields, array $list = []): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => [<value1>, ... , <valueN>], <field2> => [<value1>, ... , <valueN>], ...]`, **required**.
* `list` — list of elements that should contain an array. If `field` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_all('tags', ['news', 'war', 'people'])->get('articles');

$this->mongo_db->where_all(['tags' => ['news', 'war', 'people'], 'authors' => ['Dima', 'Alex']])->get('articles');
```

### `elemMatch(list)`
Returns construction based on usage of MongoDB `$elemMatch` operator.

**Syntax**:
```php
function elemMatch(array $list): array
```

**Arguments**:
* `list` — list of conditions that each element of the array must match, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['stats.usersOfDay' => $this->mongo_db->elemMatch([$this->mongo_db->gt(10), $this->mongo_db->lt(50)])])->get('conversion');
```

### `where_elemMatch(field[, list])`
Checks each array element with given condition.

**Syntax**:
```php
function where_elemMatch($fields, array $list = []): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => [<query1>, ... , <queryN>], <field2> => [<query1>, ... , <queryN>], ...]`, **required**.
* `list` — list of conditions that each element of the array must match. If `field` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_elemMatch('results', [$this->mongo_db->gt(10), $this->mongo_db->lt(50)])->get('news');

$this->mongo_db->where_elemMatch(['res' => [$this->mongo_db->gt(10), $this->mongo_db->lt(50)], 'tags' => ['$in' => ['tag1', 'tag2']]])->get('news');
```

### `size(size)`
Returns construction based on usage of MongoDB `$size` operator.

**Syntax**:
```php
function size(int $size): array
```

**Arguments**:
* `size` — the number of elements that the array must match, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['some.array' => $this->mongo_db->size(5)])->get('collection');
```

### `where_size(field[, size])`
Finds arrays with specified size.

**Syntax**:
```php
function where_size($fields, int $size = 0): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => <number>, <field2> => <number>, ...]`, **required**.
* `size` — the number of elements that the array must match. If `field` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_size('some.array', 5)->get('users');

$this->mongo_db->where_size(['user.news' => 10, 'user.tags' => 8])->get('users');
```

## Bitwise operators
### `bitsAllSet(data)`
Returns construction based on usage of MongoDB `$bitsAllSet` operator.

**Syntax**:
```php
function bitsAllSet($data = ''): array
```

**Arguments**:
* `data` — data in format `numeric bitmask`, `BinData bitmask` или `[<position1>, <position2>, ... ]`, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['bit' => $this->mongo_db->bitsAllSet(35)])->get('collection');

$this->mongo_db->where(['bit' => $this->mongo_db->bitsAllSet([1, 5])])->get('collection');
```

### `where_bitsAllSet(field[, data])`
Bitwise operation `$bitsAllSet`.

**Syntax**:
```php
function where_bitsAllSet(string $field = '', $data = ''): self
```

**Arguments**:
* `field` — field name, **required**.
* `data` — data in format `numeric bitmask`, `BinData bitmask` или `[<position1>, <position2>, ... ]`, **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_bitsAllSet('bit', 35)->get('collection');

$this->mongo_db->where_bitsAllSet('bit', [1, 5])->get('collection');
```

### `bitsAnySet(data)`
Returns construction based on usage of MongoDB `$bitsAnySet` operator.

**Syntax**:
```php
function bitsAnySet($data = ''): array
```

**Arguments**:
* `data` — data in format `numeric bitmask`, `BinData bitmask` или `[<position1>, <position2>, ... ]`, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['bit' => $this->mongo_db->bitsAnySet(22)])->get('collection');

$this->mongo_db->where(['bit' => $this->mongo_db->bitsAnySet([3, 8])])->get('collection');
```

### `where_bitsAnySet(field[, data])`
Bitwise operation `$bitsAnySet`.

**Syntax**:
```php
function where_bitsAnySet(string $field = '', $data = ''): self
```

**Arguments**:
* `field` — field name, **required**.
* `data` — data in format `numeric bitmask`, `BinData bitmask` или `[<position1>, <position2>, ... ]`, **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_bitsAnySet('bit', 35)->get('collection');

$this->mongo_db->where_bitsAnySet('bit', [1, 5])->get('collection');
```

### `bitsAllClear(data)`
Returns construction based on usage of MongoDB `$bitsAllClear` operator.

**Syntax**:
```php
function bitsAllClear($data = ''): array
```

**Arguments**:
* `data` — data in format `numeric bitmask`, `BinData bitmask` или `[<position1>, <position2>, ... ]`, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['bit' => $this->mongo_db->bitsAllClear(47)])->get('collection');

$this->mongo_db->where(['bit' => $this->mongo_db->bitsAllClear([2, 7])])->get('collection');
```

### `where_bitsAllClear(field[, data])`
Bitwise operation `$bitsAllClear`.

**Syntax**:
```php
function where_bitsAllClear(string $field = '', $data = ''): self
```

**Arguments**:
* `field` — field name, **required**.
* `data` — data in format `numeric bitmask`, `BinData bitmask` или `[<position1>, <position2>, ... ]`, **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_bitsAllClear('bit', 35)->get('collection');

$this->mongo_db->where_bitsAllClear('bit', [1, 5])->get('collection');
```

### `bitsAnyClear(data)`
Returns construction based on usage of MongoDB `$bitsAnyClear` operator.

**Syntax**:
```php
function bitsAnyClear($data = ''): array
```

**Arguments**:
* `data` — data in format `numeric bitmask`, `BinData bitmask` или `[<position1>, <position2>, ... ]`, **required**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where(['bit' => $this->mongo_db->bitsAnyClear(47)])->get('collection');

$this->mongo_db->where(['bit' => $this->mongo_db->bitsAnyClear([2, 7])])->get('collection');
```

### `where_bitsAnyClear(field[, data])`
Bitwise operation `$bitsAnyClear`.

**Syntax**:
```php
function where_bitsAnyClear(string $field = '', $data = ''): self
```

**Arguments**:
* `field` — field name, **required**.
* `data` — data in format `numeric bitmask`, `BinData bitmask` или `[<position1>, <position2>, ... ]`, **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->where_bitsAnyClear('bit', 35)->get('collection');

$this->mongo_db->where_bitsAnyClear('bit', [1, 5])->get('collection');
```

## Projection operators
### `findOne(field)`
Returns only first element of array satisfying given conditions.

**Syntax**:
```php
function findOne($fields): self
```

**Arguments**:
* `field` — field name or array in format `[<field1>, <field2>, ..., <fieldN>]`, **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->findOne('prices')->get('cart');

$this->mongo_db->findOne(['prices', 'tags'])->get('cart');
```

### `findOne_elemMatch(field[, conditions])`
Returns only first element of array satisfying given conditions. For better understanding see MongoDB [documentation](https://docs.mongodb.com/manual/reference/operator/projection/elemMatch/).

**Syntax**:
```php
function findOne_elemMatch($fields, array $conditions = []): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => <conditions>, <field2> => <conditions>, ...]`, **required**.
* `conditions` — the conditions that the elements of the array must match. If `field` parameter is not an array, then **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->findOne_elemMatch('students', ['school' => 102])->get('school');

$this->mongo_db->findOne_elemMatch(['students' => ['school' => 102, 'age' => $this->mongo_db->gte(18)], 'teachers' => ['age' => $this->mongo_db->gte(30)]])->get('school');
```

### `$meta`
See **[textScore](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#textscoreresultfield-sort)** and **[textScore_sort](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#textscore_sortresultfield)** methods.

### `slice(field[, slice])`
Slice array.

**Syntax**:
```php
function slice($fields, $slice = 0): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => <slice>, <field2> => <slice>, ...]`, **required**.
* `slice` — array slice parameters. If `field` parameter is not an array, then **required**.
  * `10` (positive number) — returns first 10 elements of array.
  * `-10` (negative number) — returns last 10 elements of array.
  * `[3, 10]` — skips first 3 elements and returns after next 10.
  * `[-23, -10]` — skips last 23 elements and returns previous 10.
  * Same with `[-x, y]`, `[x, -y]`.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->slice('comments', -5)->get('news');

$this->mongo_db->slice('comments', [20, 10])->get('news');

$this->mongo_db->slice(['comments' => 3, likes => [-15, 10]])->get('news');
```

## Sort
### `sort(field[, sort])`
Sorts list of documents by field.

**Syntax**:
```php
function sort($fields, mixed $sort = 1): self
```

**Arguments**:
* `field` — field name or array in format `[<field1> => <sort>, <field2> => <sort>, ...]`, **required**.
* `sort` — sorting type. If `field` parameter is not an array, then **required**.
  * `'DESC'`, `-1` or `FALSE` — for descending sorting.
  * `'ASC'`, `1` or `TRUE` — for ascending sort.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->sort('_id', 'desc')->get('users');

$this->mongo_db->sort(['likes' => 'desc', '_id' => FALSE])->get('users');
```

## Limit & Offset
### `limit(value)`
Limits query results.

**Syntax**:
```php
function limit(int $limit): self
```

**Arguments**:
* `value` — the number of documents that must be left in the query results, by default `999999`, **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->limit(15)->get('gamers');
```

### `offset(value)`
Skips specified amount of query results.

**Syntax**:
```php
function offset(int $offset): self
```

**Arguments**:
* `value` — the number of documents to be skipped in the query results can not be less than 0, **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->offset(5)->get('collection');
```

## Execute select queries
### `get(collection[, options])`
Initializes query to get one or more documents.

**Syntax**:
```php
function get(string $collection = '', array $options = []): array
```

**Arguments**:
* `collection` — collection name, **required**.
* `options` — parameters of query execution. More detailed information on available parameters can be found in [official documentation](http://php.net/manual/ru/mongodb-driver-query.construct.php) (`queryOptions`) at **PHP.NET**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where('user.name', 'Dmitriy')->get('users');

$this->mongo_db->where('user.name', 'Dmitriy')->where_beth('user.years', 18, 35)->get('users', ['awaitData' => TRUE]);

$this->mongo_db->where(['user.name' => 'Dmitriy', 'user.years' => $this->mongo_db->beth(18, 35)])->sort('_id', 'desc')->limit(10)->get('users', ['awaitData' => TRUE]);
```

### `getWhere(collection, where[, options])`
Initializes query to get one or more documents.

**Syntax**:
```php
function getWhere(string $collection = '', array $where = [], array $options = []): array
```

**Arguments**:
* `collection` — collection name, **required**.
* `where` — search options (method **[where](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#wherefield-value)**), **required**.
* `options` — parameters of query execution. More detailed information on available parameters can be found in [official documentation](http://php.net/manual/ru/mongodb-driver-query.construct.php) (`queryOptions`) at **PHP.NET**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->getWhere('users', ['user.name' => 'Alexter']);
```

### `getOne(collection[, options])`
Initializes query to get first document.

**Syntax**:
```php
function getOne(string $collection = '', array $options = []): array
```

**Arguments**:
* `collection` — collection name, **required**.
* `options` — parameters of query execution. More detailed information on available parameters can be found in [official documentation](http://php.net/manual/ru/mongodb-driver-query.construct.php) (`queryOptions`) at **PHP.NET**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->where('phone.os', 'iOS')->sort('likes', -1)->getOne('phones');
```

### `getOneWhere(collection, where[, options])`
Initializes query with search condition to get first document.

**Syntax**:
```php
function getOneWhere(string $collection = '', array $where = [], array $options = []): array
```

**Arguments**:
* `collection` — collection name, **required**.
* `where` — search options (method **[where](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#wherefield-value)**), **required**.
* `options` — parameters of query execution. More detailed information on available parameters can be found in [official documentation](http://php.net/manual/ru/mongodb-driver-query.construct.php) (`queryOptions`) at **PHP.NET**.

**Return**: `array`.

**Example of use**:
```php
$this->mongo_db->getOneWhere('news', ['stars' => ['$gt' => 10]]);
```

### `count(collection[, options])`
Initializes query to get number of found documents.

**Syntax**:
```php
function count(string $collection = '', array $options = []): int
```

**Arguments**:
* `collection` — collection name, **required**.
* `options` — parameters of query execution. More detailed information on available parameters can be found in [official documentation](http://php.net/manual/ru/mongodb-driver-query.construct.php) (`queryOptions`) на **PHP.NET**.

**Return**: `integer`.

**Example of use**:
```php
$this->mongo_db->count('news');

$this->mongo_db->count('news', ['noCursorTimeout' => TRUE, 'offset' => 50]);
```