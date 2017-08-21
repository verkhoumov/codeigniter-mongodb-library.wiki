## Requirements
* PHP 7.1+
* CodeIgniter 3+
* MongoDB 3.2+

## Install
Для установки скачайте [актуальный релиз](https://github.com/verkhoumov/codeigniter-mongodb-library/releases/latest) и выполните слияние каталога `application` с таким же каталогом в Вашем проекте. Там расположено всего 2 файла:
```
application/
├── config/
│   └── mongo_db.php
└── libraries/
    └── Mongo_db.php
```

_Было решено разместить весь функционал в одном файле, чтобы не работать со множеством пространств имён._

## Use
```php
// Include library
$this->load->library('mongo_db');

// Create new connection
$this->mongo_db->connect();

// Execute select query
$result = $this->mongo_db
               ->select(['_id', 'title', 'cost'])
               ->where_gt('cost', 200.25)
               ->getOne('payment');

// First row
$payment = $this->mongo_db->row_array($result);
```

**NOTE**: Обратите внимание, несмотря на то, что используется метод `getOne` для ограничения результата одним документом, далее из полученного результата извлекается этот самый единственный (и при этом первый) документ методом `row_array`. Во-первых, это сохраняет логику приложения — при выполнении запроса Вы будете получать список документов. Во-вторых, метод `getOne` позволяет ограничить результат нативными средствами MongoDB.

## MongoDB driver configuration
При необходимости Вы можете изменить значения следующих параметров драйвера менеджера MongoDB:
* `WRITE_CONCERN_MODE` — с помощью пространства имён `WriteConcern`. По-умолчанию `WriteConcern::MAJORITY`.
* `WRITE_CONCERN_TIMEOUT` — по-умолчанию `1000`.
* `WRITE_CONCERN_JOURNAL` — по-умолчанию `FALSE`.
* `BULK_WRITE_OPTIONS` — по-умолчанию `['ordered' => TRUE]`.
* `READ_PREFERENCE_MODE` — с помощью пространства имён `ReadPreference`. По-умолчанию `ReadPreference::RP_PRIMARY`.
* `READ_CONCERN_LEVEL` — с помощью пространства имён `ReadConcern`. По-умолчанию `ReadConcern::LOCAL`.

Для изменения данных надстроек измените значение соответствующих констант в исходном коде файла `/application/libraries/Mongo_db.php`.

Остальные параметры драйвера (`allow_invalid_hostname`, `ca_dir`, `ca_file`, etc.) можно установить с помощью файла конфигурации (см. [настройки драйвера в файле конфигурации](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Config#driver)).