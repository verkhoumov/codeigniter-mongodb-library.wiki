### `insert(collection[, document])`
Adds new document into database.

**Syntax**:
```php
function insert(string $collection = '', array $document = []): string
```

**Arguments**:
* `collection` — название коллекции, в которую будет добавлен новый документ, **required**.
* `document` — добавляемые данные.

**Return**: в качестве результата будет возвращён ID добавленного документа.

**Example of use**:
```php
// Добавление пустого документа.
$insertId = $this->mongo_db->insert('users');

// Добавление документа с информацией о пользователе.
$anotherInsertId = $this->mongo_db->insert('users', [
    '_id' => $this->mongo_db->create_document_id(),
    'balance' => 1000.00,
    'generalInfo' => [
        'nickname' => 'Jarvis', 
        'yearsOld' => 31
    ]
]);
```

### `insertAll(collection, documents)`
Adds multiple documents into database.

**Syntax**:
```php
function insertAll(string $collection = '', array $documents = []): array
```

**Arguments**:
* `collection` — название коллекции, в которую будут добавлены новые документы, **required**.
* `documents` — список документов в формате `[[Document1], [Document2], ..., [DocumentN]]`, **required**.

**Return**: в качестве результата будет возвращён массив с ID в том же порядке, в котором были добавлены документы.

**Example of use**:
```php
// Добавление трёх документов с пользователями.
$insertIdsList = $this->mongo_db->insert('users', [
    [
        'firstName' => 'Alex',
        'yearsOld'  => 13
    ],
    [
        'firstName' => 'John'
    ],
    [
        'firstName'  => 'Peter',
        'secondName' => 'Jackson'
    ]
]);

// Result example: $insertIdsList === [155, 156, 157]
```