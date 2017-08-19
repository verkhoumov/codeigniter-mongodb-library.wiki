## Конфигурирование
### Приоритеты
При инициализации библиотеки и создании нового подключения все параметры рекурсивно заменяются согласно приоритету.

Приоритеты:
* Low priority — значения, установленные по-умолчанию для параметров класса.
* Middle priority — параметры из файла конфигурации `/application/config/mongo_db.php`.
* High priority — параметры, переданные при инициализации библиотеки `$this->load->library('mongo_db', [THERE]);`, и в методы  `connect` и `reconnect` следующим образом `$this->mongo_db->connect([THERE]);`.

### Low priority
Параметры соединения имеют следующую структуру и значения по-умолчанию:
```php
[
    // Настройки работы с базой данных.
    'settings' => [
        // @var  boolean  Will made the authorization?
        // Default: TRUE
        // Values: TRUE, FALSE
        'auth' => TRUE,

        // Режим отладки. Ведение логов на уровне CodeIgniter.
        'debug' => TRUE,

        // В каком формате возвращать запрашиваемые данные?
        // Значения: object, array
        'return_as' => 'array',

        // Автоматический сброс запроса после выполнения. Используется, чтобы параметры
        // старого запроса не были использованы в новом.
        'auto_reset_query' => TRUE
    ],

    // Строка соединения, используется вместо перечисления параметров.
    'connection_string' => '',

    // Параметры соединения.
    'connection' => [
        'host'          => [],
        'port'          => [],
        'user_name'     => '',
        'user_password' => '',
        'db_name'       => '',

        // Options to connect to the database.
        'db_options' => []
    ],

    // MongoDB driver options.
    'driver' => []
]
```
#### Параметр `auth` (_boolean_): `TRUE`
Указывает, надо ли выполнять авторизацию с помощью `user_name` и `user_password` или нет.

#### Параметр `debug` (_boolean_): `TRUE`

#### Параметр `return_as` (_string_): `array`
* `array`
* `object`

#### Параметр `auto_reset_query` (_boolean_): `TRUE`

#### Параметр `connection_string` (_string_): `''`
* `mongodb://db1.example.net,db2.example.net:2500/?replicaSet=test&connectTimeoutMS=300000` — **[FAQ](https://docs.mongodb.com/manual/reference/connection-string/)**

#### Параметр `host` (_string_, _array_): `[]`
* `db1.example.net`
* `/tmp/mongodb-27017.sock`
* `['db1.example.net', 'db2.example.net', '/tmp/mongodb-27017.sock']`

#### Параметр `port` (_string_, _array_): `[]`
* `2500`
* `['2500', '8000', '']`

**NOTE**: _При использовании массива, значения портов должны соответствовать значениям хостов._

#### Параметры `user_name`, `user_password` (_string_): `''`
Используются, когда значение параметра `auth` is `TRUE`.

#### Параметр `db_name` (_string_): `''`
Является обязательным, если значение параметра `auth` is `TRUE`.

***

### Middle priority
Данный уровень приоритета подразумевает использование параметров файла конфигурации. Здесь Вы можете создать разные группы параметров под разные соединения. 

Если в Вашем проекте имя файла конфигурации `mongo_db.php` уже занято, можно использовать любое другое. Это касается и имени самого массива `$config['mongo_db']`. Для этого я предусмотрел следующие константы:
* `CONFIG_FILE_NAME` — имя файла конфигурации. По-умолчанию `mongo_db`.
* `CONFIG_ARRAY_NAME` — имя массива в файле конфигурации. По-умолчанию `mongo_db`.

Изменить эти параметры Вы можете непосредственно в самой библиотеке.

### High priority
Массив передаваемых параметров `[THERE]` должен иметь следующую структуру:
```php
[
    // Имя группы файла конфигурации, параметры которой 
    // будут использованы при создании подключения к базе данных.
    'config_group' => NULL,

    // Основные параметры конфигурации.
    'config' => [
        'settings'          => [...],
        'connection_string' => '',
        'connection'        => [...],
        'driver'            => [...]
    ]
]
```

Пример изменения параметров подключения при пересоздании соединения:
```php
$this->mongo_db->reconnect([
    'config' => [
        'connection' => [
            'port' => 27015
        ]
    ]
]);
```

## Особенности использования файла конфигурации
### Создание различных наборов настроек
### Возможность переименовать файл и массив

## Параметры
### settings
### connection
### driver