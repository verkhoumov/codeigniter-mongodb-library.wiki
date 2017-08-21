### switch_db(database)
Changes database. Works if parameter `connection_string` in **config file** is not presented.

Syntax:
```php
function switch_db(string $database = ''): Manager
```

Arguments:
* `database` — name of DB for new connection, **required**.

Example of use:
```php

```

### reset_query()
Resets last completed query.

Syntax:
```php
function reset_query(): self
```

Example of use:
```php

```

### row_array(array[, n])
By default it pull the first element of the array. Вы можете изменить номер выводимого документа с помощью параметра `n`.

Syntax:
```php
function row_array(array $array = [], integer $n = 0): array
```

Arguments:
* `array` — результат запроса к базе данных.
* `n` — номер выводимого документа (начиная с 0).

Example of use:
```php

```