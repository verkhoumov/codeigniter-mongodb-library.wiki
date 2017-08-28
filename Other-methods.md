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
// При смене базы данных будет создано новое соединение.
$this->mongo_db->switch_db('anotherDataBase');
```

### `reset_query()`
Resets last completed query. Данный метод выполняется автоматически после каждого запроса, если для параметра `auto_reset_query` указано значение `TRUE` в **файле конфигурации**. Отключите его, чтобы вручную регулировать очистку запросов.

**Syntax**:
```php
function reset_query(): self
```

**Example of use**:
```php
// Получаем список пользователей с заданными мужскими именами.
$this->mongo_db
    ->select(['firstName', 'secondName', 'city'])
    ->where_in('firstName', ['Alex', 'Peter', 'Garry', 'John']);

$manUsers = $this->mongo_db->get('users');

// Изменяем предыдущий запрос: выполняем поиск по заданным женским 
// именам, запрещаем добавлять город в результаты запроса.
$this->mongo_db
    ->select([], ['city'])
    ->where_in('firstName', ['Mary', 'Paris', 'Elena', 'Anna']);

$womanUsers = $this->mongo_db->get('users');

// Очищаем все условия запроса.
$this->mongo_db->reset_query();

// Формируем совершенно новый запрос на получение информации о моём автомобиле.
$this->mongo_db->where([
    'owner.firstName'  => 'Dmitriy', 
    'owner.secondName' => 'Verkhoumov'
]);

$result = $this->mongo_db->getOne('cars');
$myCar = $this->mongo_db->row_array($result);
```

### `row_array(array[, n])`
By default it pull the first element of the array. Вы можете изменить номер выводимого документа с помощью параметра `n`. Если переданный массив пуст или в нём отсутствует указанный индекс, будет возвращён пустой массив.

**Syntax**:
```php
function row_array(array $array = [], integer $n = 0): array
```

**Arguments**:
* `array` — результат запроса к базе данных, **required**.
* `n` — номер выводимого документа (начиная с 0). **Добавлен начиная с версии 1.0.3**.

**Return**: `document` array.

**Example of use**:
```php
// Запрос из предыдущего примера.
$this->mongo_db->where([
    'owner.firstName'  => 'Dmitriy', 
    'owner.secondName' => 'Verkhoumov'
]);

$result = $this->mongo_db->get('cars');

// Получаем информацию о первом автомобиле (index is 0).
$myCar = $this->mongo_db->row_array($result);

// Информация о третьем автомобиле (index is 2).
$myThirdCar = $this->mongo_db->row_array($result, 2);

// Можно обойтись без row_array()...
$mySecondCar = $result[1];

// ...но тогда необходимо самостоятельно делать проверки, 
// выполняемые методом row_array().
```