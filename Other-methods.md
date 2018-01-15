### `switch_db(database)`
Changes database. Works if parameter `connection_string` in **config file** is not presented.

**Syntax**:
```php
function switch_db(string $database = ''): Manager
```

**Arguments**:
* `database` — name of DB for new connection, **required**.

**Example of use**:
```php
// Creates new DB connection when DB is switched.
$this->mongo_db->switch_db('anotherDataBase');
```

### `reset_query()`
Resets last completed query. This method is executed automatically after each request, if `auto_reset_query` is set to` TRUE` in ** the configuration file **. Turn it off to manually adjust the cleaning of requests.

**Syntax**:
```php
function reset_query(): self
```

**Example of use**:
```php
// Gets list of users with specified names.
$this->mongo_db
    ->select(['firstName', 'secondName', 'city'])
    ->where_in('firstName', ['Alex', 'Peter', 'Garry', 'John']);

$manUsers = $this->mongo_db->get('users');

// Same as above but restrict addition of cities to the result
$this->mongo_db
    ->select([], ['city'])
    ->where_in('firstName', ['Mary', 'Paris', 'Elena', 'Anna']);

$womanUsers = $this->mongo_db->get('users');

// Clears query.
$this->mongo_db->reset_query();

// Creates new query for retrievinginfo about my car.
$this->mongo_db->where([
    'owner.firstName'  => 'Dmitriy', 
    'owner.secondName' => 'Verkhoumov'
]);

$result = $this->mongo_db->getOne('cars');
$myCar = $this->mongo_db->row_array($result);
```

### `row_array(array[, n])`
By default it pull the first element of the array. You can change the number of the output document using the `n` option. If the passed array is empty or there is no specified index in it, an empty array will be returned.

**Syntax**:
```php
function row_array(array $array = [], integer $n = 0): array
```

**Arguments**:
* `array` — result of DB query, **required**.
* `n` — number of the output document (starts from 0). **added since 1.0.3**.

**Return**: `document` array.

**Example of use**:
```php
// Query from previous example.
$this->mongo_db->where([
    'owner.firstName'  => 'Dmitriy', 
    'owner.secondName' => 'Verkhoumov'
]);

$result = $this->mongo_db->get('cars');

// Get info about first car (index is 0).
$myCar = $this->mongo_db->row_array($result);

// Get info about third car (index is 2).
$myThirdCar = $this->mongo_db->row_array($result, 2);

// Usage without row_array()...
$mySecondCar = $result[1];

// ...but then you have to apply checks done by row_array() yourself.
```