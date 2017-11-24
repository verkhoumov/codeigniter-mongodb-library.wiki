## Priorities
During initialisation of the library and establishing new connection, all parameters passed through different ways are recursively replaced according to known priorities.

Parameters priorities:
* **Low priority** — values set by default in class.
* **Middle priority** — values from configuration file `/application/config/mongo_db.php`.
* **High priority** — values, passed during library initialisation and `connect` and `reconnect` calls.

### Low priority
Parameters list, allowed data types, possible values and default values are listed [below]
(#parameters).

### Middle priority
Данный уровень приоритета подразумевает использование значений параметров из файла конфигурации. В файле конфигурации Вы можете создать несколько групп с разными значениями параметров под различные соединения, что позволяет сделать работу с базой данных более гибкой.

This priority level implies the use of parameter values from the configuration file. Inside configuration file you can create several groups with different parameter values for different connections, which makes work with database more flexible.

Если в Вашем проекте имя от файла конфигурации `mongo_db.php` уже занято, можно использовать любое другое. Это касается и имени элемента массива `$config['mongo_db']`. Для этого я предусмотрел следующие константы:
* `CONFIG_FILE_NAME` — имя файла конфигурации. По-умолчанию `mongo_db`.
* `CONFIG_ARRAY_NAME` — имя массива в файле конфигурации. По-умолчанию `mongo_db`.

If configuration filename in your project is `mongo_db.php` and already taken, you can use any other filename. This also applies for the array element name `$config['mongo_db']. For this you can use the following constants: 
* `CONFIG_FILE_NAME` — configuration filename. `mongo_db` is default.
* `CONFIG_ARRAY_NAME` — array name in configuration file. `mongo_db` is default.

Изменить эти параметры Вы можете непосредственно в самой библиотеке.

You can change this parameters inside the library itself

### High priority
Данный уровень приоритета подразумевает установку самых актуальных значений параметров, передаваемых непосредственно в методы (`connect`, `reconnect`) и при инициализации библиотеки. При пересоздании соединения Вы можете изменить значения любых параметров.

This priority level implies of the most relevant parameter values installation passed into methods (`connect`, `reconnect`) and during library initialization. When re-creating connection you can change any of this parameter values.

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

Array with parameter values should conform the following structure:
```php
[
    // Group name in configuration file, parameter values of which 
    // will be used  during creation of database  connection
    'config_group' => NULL,

    // Configuration parameters.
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

Example of changing connection settings when using `reconnect` methods:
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
Информацию об использовании connection string Вы можете найти в [официальной документации]
(https://docs.mongodb.com/manual/reference/connection-string/) MongoDB.

Information about using connection string you can find in [official documentation]((https://docs.mongodb.com/manual/reference/connection-string/) of MongoDB.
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

#### NOTE #1: `host` and `port` as arrays
If `host` is an array, then `port` should be array too. For every values in `host` there should be specified value inside `port` (though it could be empty). In case with sockets port should be empty. Example:
```php
[
    'host' => ['db1.example.net', 'db2.example.net', '/tmp/mongodb-27017.sock'],
    'port' => ['2500',            '8000',            '']
]
```

#### NOTE #2: использование `user_name` и `user_password`
Параметры `user_name` и `user_password` используются только в том случае, если включена авторизация (параметр `auth`).

#### NOTE #2: using `user_name` and `user_password`
Parameters `user_name` and `user_password` are used only if authorization is enabled (`auth` parameter).

#### NOTE #3: использование `db_name`
Параметр `db_name` является обязательным в случае, если включена авторизация (параметр `auth`).

#### NOTE #3: using `db_name`
Parameter `db_name` is mandatory if authorization is enabled (`auth` parameter).

#### NOTE #4: possible values of `db_options`
Список всех доступных параметров: `appname`, `authMechanism`, `authMechanismProperties`, `authSource`, `canonicalizeHostname`, `connectTimeoutMS`, `gssapiServiceName`, `heartbeatFrequencyMS`, `journal`, `localThresholdMS`, `maxStalenessSeconds`, `password`, `readConcernLevel`, `readPreference`, `readPreferenceTags`, `replicaSet`, `safe`, `serverSelectionTimeoutMS`, `serverSelectionTryOnce`, `slaveOk`, `socketCheckIntervalMS`, `socketTimeoutMS`, `ssl`, `username`, `w`, `wTimeoutMS`.

#### NOTE #4: possible values of `db_options`
List of all available parameters: `appname`, `authMechanism`, `authMechanismProperties`, `authSource`, `canonicalizeHostname`, `connectTimeoutMS`, `gssapiServiceName`, `heartbeatFrequencyMS`, `journal`, `localThresholdMS`, `maxStalenessSeconds`, `password`, `readConcernLevel`, `readPreference`, `readPreferenceTags`, `replicaSet`, `safe`, `serverSelectionTimeoutMS`, `serverSelectionTryOnce`, `slaveOk`, `socketCheckIntervalMS`, `socketTimeoutMS`, `ssl`, `username`, `w`, `wTimeoutMS`.

Более подробную информацию по параметрам `db_options` можно найти в [официальной документации](http://php.net/manual/en/mongodb-driver-manager.construct.php#mongodb-driver-manager.construct-options) на **PHP.NET**.

You can find more detailed information about `db_options` parameters in [official documentation](http://php.net/manual/en/mongodb-driver-manager.construct.php#mongodb-driver-manager.construct-options) at **PHP.NET**.

### `driver`
Список всех доступных параметров: `allow_invalid_hostname`, `ca_dir`, `ca_file`, `crl_file`, `pem_file`, `pem_pwd`, `context`, `weak_cert_validation`.

### `driver`
List of all available parameters: `allow_invalid_hostname`, `ca_dir`, `ca_file`, `crl_file`, `pem_file`, `pem_pwd`, `context`, `weak_cert_validation`.

Более подробную информацию по параметрам `driver` можно найти в [официальной документации](http://php.net/manual/en/mongodb-driver-manager.construct.php#mongodb-driver-manager.construct-driveroptions) на **PHP.NET**.

You can find more detailed information about `driver` parameters in [official documentation](http://php.net/manual/en/mongodb-driver-manager.construct.php#mongodb-driver-manager.construct-driveroptions) at **PHP.NET**.