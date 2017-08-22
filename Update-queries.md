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
### `inc(fields[, number])`
Увеличивает значение поля (параметр `fields`) на указанное число (параметр `number`).

**Syntax**:
```php
function inc($fields, float $number = 0): self
```

**Arguments**:
* `fields` — название поля или массив в формате `[<field1> => <number1>, <field2> => <number2>, ...]`, **required**.
* `number` — can be positive (for increment) or negative (for decrement). Если параметр `fields` не является массивом, то **required**.

**Return**: `self`.

**Example of use**:
```php
$this->mongo_db->inc('phone.cost', -75.50)->where('phone-cost', 500)->update('cart');

$this->mongo_db->inc(['phone.cost' => 25, 'phone.priority' => -1])->update('cart');
```

* mul
* rename
* setOnInsert
* set
* unset
* min
* max
* setCurrentDate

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