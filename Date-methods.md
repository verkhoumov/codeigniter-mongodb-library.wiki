### `date([time])`
Create date by `MongoDB\BSON\UTCDatetime`.

**Syntax**:
```php
function date(int $time = 0): UTCDatetime
```

**Arguments**:
* `time` — timestamp in milliseconds.

**Example of use**:
```php
// Будет сформирована текущая дата.
$now = $this->mongo_db->date();

// Будет сформирована дата согласно переданному значению.
$byDate = $this->mongo_db->date(strtotime('2017-08-21 18:40:21') * 1000);
```

### `timestamp([time][, inc])`
Create date by `MongoDB\BSON\Timestamp`.

**Syntax**:
```php
function timestamp(int $time = 0, int $inc = 0): Timestamp
```

**Arguments**:
* `time` — timestamp in seconds.
* `inc` — integer denoting the incrementing ordinal for operations within a given second.

**Example of use**:
```php
// Текущая временная метка.
$time = $this->mongo_db->timestamp();

// Временная метка согласно переданной дате.
$timeByDate = $this->mongo_db->timestamp(strtotime('2017-08-21 18:40:21'));

// Временная метка согласно переданной дате с приращением ординала.
$timeByDateWithInc = $this->mongo_db->timestamp(time(), 500);
```