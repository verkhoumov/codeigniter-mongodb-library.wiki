## Requirements
* PHP 7.1+
* CodeIgniter 3+
* MongoDB 3.2+

## Install
In order to install library download [latest release](https://github.com/verkhoumov/codeigniter-mongodb-library/releases/latest) and merge folder `application` with the same folder in your project. There is only 2 files:
```
application/
├── config/
│   └── mongo_db.php
└── libraries/
    └── Mongo_db.php
```

_Everything is in one file, so there's not need to work with multiple namespaces._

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

**NOTE**: **NOTE**: Note, although the `getOne` method is used to limit the result to one document, then the most single (and thus the first) document is extracted from the result obtained by the` row_array` method. First, it preserves the logic of the application - when you execute the query, you will receive a list of documents. Secondly, the `getOne` method allows you to restrict the result to native MongoDB.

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