## Priorities
При инициализации библиотеки и создании нового подключения значения параметров, переданные разными способами, рекурсивно заменяются согласно предусмотренному приоритету.

Приоритетность значений параметров:
* **Low priority** — значения, установленные по-умолчанию непосредственно в классе.
* **Middle priority** — значения из файла конфигурации `/application/config/mongo_db.php`.
* **High priority** — значения, переданные при инициализации библиотеки и вызове методов `connect` и `reconnect`.

### Low priority
Список параметров, разрешённые типы данных, возможные значения и значения по-умолчанию указаны [ниже](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Config#parameters).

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
### Structure:
```php
[
    'settings'          => [...],
    'connection_string' => '',
    'connection'        => [...],
    'driver'            => [...]
]
```

### `settings`
```php
[
    // Will made the authorization?
    // 
    // Type: boolean
    // Default: TRUE
    'auth' => TRUE,

    // Show debug info when working with DB?
    // 
    // Type: boolean
    // Default: TRUE
    'debug' => TRUE,

    // Type of query result: array or object.
    // 
    // Type: string
    // Default: array
    'return_as' => 'array',

    // Automatic reset of constructed query after it's execution.
    // 
    // Type: boolean
    // Default: TRUE
    'auto_reset_query' => TRUE
]
```

### `connection_string`
Информацию об использовании connection string Вы можете найти в [официальной документации](https://docs.mongodb.com/manual/reference/connection-string/) MongoDB.
```php
'mongodb://db1.example.net,db2.example.net:2500/?replicaSet=test&connectTimeoutMS=300000'
```

### `connection`
```php
[
    // Connection address.
    // 
    // Type: string, array
    // Default: []
    // Example:
    //     a) 'db1.example.net'
    //     b) '/tmp/mongodb-27017.sock'
    //     c) ['db1.example.net', 'db2.example.net', '/tmp/mongodb-27017.sock']
    'host' => [],

    // Connection port.
    // 
    // Type: string, array
    // Default: []
    // Example:
    //     a) '2500'
    //     b) ['2500', '8000', '']
    'port' => [],

    // DB user name and password.
    // 
    // Type: string
    // Default: ''
    'user_name' => '',
    'user_password' => '',

    // DB name.
    // 
    // Type: string
    // Default: ''
    'db_name' => '',

    // Options to connect to the DB. Possible values are indicated in the NOTE #4.
    // 
    // Type: array
    // Default: []
    'db_options' => []
]
```

#### NOTE #1: `host` и `port` как массивы
Если `host` является массивом, то `port` тоже должен быть массивом. Для каждого значения в `host` должно быть указано значение в `port` (при этом оно может быть пустым). В случае с сокетами указывается пустой порт. Пример:
```php
[
    'host' => ['db1.example.net', 'db2.example.net', '/tmp/mongodb-27017.sock'],
    'port' => ['2500',            '8000',            '']
]
```

#### NOTE #2: использование `user_name` и `user_password`
Параметры `user_name` и `user_password` используются только в том случае, если включена авторизация (параметр `auth`).

#### NOTE #3: использование `db_name`
Параметр `db_name` является обязательным в случае, если включена авторизация (параметр `auth`).

#### NOTE #4: possible values of `db_options`
Список всех доступных параметров: `appname`, `authMechanism`, `authMechanismProperties`, `authSource`, `canonicalizeHostname`, `connectTimeoutMS`, `gssapiServiceName`, `heartbeatFrequencyMS`, `journal`, `localThresholdMS`, `maxStalenessSeconds`, `password`, `readConcernLevel`, `readPreference`, `readPreferenceTags`, `replicaSet`, `safe`, `serverSelectionTimeoutMS`, `serverSelectionTryOnce`, `slaveOk`, `socketCheckIntervalMS`, `socketTimeoutMS`, `ssl`, `username`, `w`, `wTimeoutMS`.

Более подробную информацию по параметрам `db_options` можно найти в официальной документации на **PHP.NET** ([#mongodb-driver-manager.construct-options](http://php.net/manual/en/mongodb-driver-manager.construct.php#mongodb-driver-manager.construct-options)).

### `driver`
Список всех доступных параметров: `allow_invalid_hostname`, `ca_dir`, `ca_file`, `crl_file`, `pem_file`, `pem_pwd`, `context`, `weak_cert_validation`.

Более подробную информацию по параметрам `driver` можно найти в официальной документации на **PHP.NET** ([#mongodb-driver-manager.construct-driveroptions](http://php.net/manual/en/mongodb-driver-manager.construct.php#mongodb-driver-manager.construct-driveroptions)).