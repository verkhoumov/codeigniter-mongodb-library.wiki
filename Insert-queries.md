### `insert(collection[, document])`
Adds new document into database.

**Syntax**:
```php
function insert(string $collection = '', array $document = []): string
```

**Arguments**:
* `collection` — the name of the collection to which the new document will be added, **required**.
* `document` — added data.

**Return**: as the result, the ID of the added document will be returned.

**Example of use**:
```php
// Adds empty document.
$insertId = $this->mongo_db->insert('users');
```
```php
// Adds document with user information.
$insertId = $this->mongo_db->insert('users', [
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
* `collection` — the name of the collection to which new documents will be added, **required**.
* `documents` — documents list in format `[[Document1], [Document2], ..., [DocumentN]]`, **required**.

**Return**: array with an ID will be returned in the same order in which documents have been added.

**Example of use**:
```php
// Adds three documents with users.
$insertIds = $this->mongo_db->insertAll('users', [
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

// For example, result: $insertIds === [155, 156, 157]
```