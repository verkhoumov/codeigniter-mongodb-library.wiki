## Priorities
При инициализации библиотеки и создании нового подключения значения параметров, переданные разными способами, рекурсивно заменяются согласно предусмотренному приоритету.

Приоритетность значений параметров:
* **Low priority** — значения, установленные по-умолчанию непосредственно в классе.
* **Middle priority** — значения из файла конфигурации `/application/config/mongo_db.php`.
* **High priority** — значения, переданные при инициализации библиотеки и вызове методов `connect` и `reconnect`.

### Low priority
Список параметров, разрешённые типы данных, возможные значения и значения по-умолчанию расположены [ниже](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Config#parameters).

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
[
    // Example
    'connection_string' => 'mongodb://db1.example.net,db2.example.net:2500/?replicaSet=test&connectTimeoutMS=300000'
]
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

### `driver`
Список возможных параметров:
* `allow_invalid_hostname` — allowing invalid hostnames may expose the driver to a man-in-the-middle attack.
* `ca_dir` — Path to a correctly hashed certificate directory. The system certificate store will be used by default.
* `ca_file` — Path to a certificate authority file. The system certificate store will be used by default.
* `crl_file` — Path to a certificate revocation list file.
* `pem_file` — Path to a PEM encoded certificate to use for client authentication.
* `pem_pwd` — Passphrase for the PEM encoded certificate (if applicable).
* `context` — SSL context options to be used as fallbacks for other driver options (as specified). Note that the driver does not consult the default stream context.
* `weak_cert_validation` — Falls back to the deprecated "allow_self_signed" SSL context option if not specified.

Более подробную информацию по этим параметрам можно найти в [официальной документации](http://php.net/manual/en/mongodb-driver-manager.construct.php#mongodb-driver-manager.construct-driveroptions) на **PHP.NET**.