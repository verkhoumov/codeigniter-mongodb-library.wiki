## Priorities
При инициализации библиотеки и создании нового подключения значения параметров, переданные разными способами, рекурсивно заменяются согласно предусмотренному приоритету.

Приоритетность значений параметров:
* **Low priority** — значения, установленные по-умолчанию непосредственно в классе.
* **Middle priority** — значения из файла конфигурации `/application/config/mongo_db.php`.
* **High priority** — значения, переданные при инициализации библиотеки и вызове методов `connect` и `reconnect`.

### Low priority
Список параметров, разрешённые типы данных, возможные значения и значения по-умолчанию расположены [ниже](#Parameters).

### Middle priority
Данный уровень приоритета подразумевает использование значений параметров из файла конфигурации. В файле конфигурации Вы можете создать несколько групп с разными значениями параметров под различные соединения, что позволяет сделать работу с базой данных более гибкой.

Если в Вашем проекте имя от файла конфигурации `mongo_db.php` уже занято, можно использовать любое другое. Это касается и имени элемента массива `$config['mongo_db']`. Для этого я предусмотрел следующие константы:
* `CONFIG_FILE_NAME` — имя файла конфигурации. По-умолчанию `mongo_db`.
* `CONFIG_ARRAY_NAME` — имя массива в файле конфигурации. По-умолчанию `mongo_db`.

Изменить эти параметры Вы можете непосредственно в самой библиотеке.

### High priority
Данный уровень приоритета подразумевает установку самых актуальных значений параметров, передаваемых непосредственно в методы (`connect`, `reconnect`) и при инициализации библиотеки. При пересоздании соединения Вы можете изменить значения любых параметров.

Массив со значениями параметров должен соответствовать следующей структуре:
```php
[
    // Имя группы в файле конфигурации, значения параметров которой 
    // будут использованы при создании подключения к базе данных.
    'config_group' => NULL,

    // Параметры конфигурации.
    'config' => [
        'settings'          => [...],
        'connection_string' => '',
        'connection'        => [...],
        'driver'            => [...]
    ]
]
```

Пример изменения настроек соединения при использовании метода `reconnect`:
```php
$this->mongo_db->reconnect([
    'config' => [
        'connection' => [
            'port' => 27015
        ]
    ]
]);
```

## Parameters
### `settings`
```php
[
    'auth' => TRUE,
    'debug' => TRUE,
    'return_as' => 'array',
    'auto_reset_query' => TRUE
]
```

### `connection_string`
Информацию об использовании connection string Вы можете найти в [официальной документации](https://docs.mongodb.com/manual/reference/connection-string/) MongoDB.
```php
// Example
'mongodb://db1.example.net,db2.example.net:2500/?replicaSet=test&connectTimeoutMS=300000'
```

### `connection`
```php
[
    'host'          => [],
    'port'          => [],
    'user_name'     => '',
    'user_password' => '',
    'db_name'       => '',
    'db_options'    => []
]
```

### `driver`
<http://php.net/manual/en/mongodb-driver-manager.construct.php#mongodb-driver-manager.construct-driveroptions>
```php
[
    'allow_invalid_hostname' => '',
    'allow_invalid_hostname' => '',
    'allow_invalid_hostname' => '',
    'allow_invalid_hostname' => '',
    'allow_invalid_hostname' => '',
    'allow_invalid_hostname' => '',
    'allow_invalid_hostname' => '',
]
```