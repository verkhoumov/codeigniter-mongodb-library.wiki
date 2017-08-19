## Requirements:
* PHP 7.1+
* CodeIgniter 3+
* MongoDB 3.2+

## Install
Для установки скачайте [актуальный релиз](https://github.com/verkhoumov/codeigniter-mongodb-library/releases/latest) библиотеки и выполните слияние каталога `application` с таким же каталогом в Вашем проекте. Там расположено всего 2 файла:
```
application/
├── config/
│   └── mongo_db.php
└── libraries/
    └── Mongo_db.php
```

_Было решено разместить весь функционал в одном файле, чтобы не работать со множеством пространств имён._

## Use
```
// Include library
$this->load->library('mongo_db');

// Create new connection
$this->mongo_db->connect();

// Execute select query
$result = $this->mongo_db
               ->select(['_id', 'title', 'cost'])
               ->where_gt('cost', 200.25)
               ->get('payment');

// First row
$payment = $this->mongo_db->row_array($result);
```