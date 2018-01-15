## Document type converter: 
### `document_to_array(document)`
Converts document from format gotten from database to classical array.

**Syntax**:
```php
function document_to_array(stdClass $document): array
```

**Arguments**:
* `document` — source document received from MongoDB, **required**.

### `document_to_object(document)`
Converts document from format gotten from database to classical object.

**Syntax**:
```php
function document_to_object(stdClass $document): stdClass
```

**Arguments**:
* `document` — source document received from MongoDB, **required**.

**NOTE**: Methods`document_to_array` and `document_to_object` are used only when you make reqeust to MongoDB without using current library and want to make valid convertation of document into standard array or object.

## Document ID: 
### `create_document_id([id])`
Generates new ID for document in format `MongoDB\BSON\ObjectID`.

**Syntax**:
```php
function create_document_id(mixed $id): ObjectID
```

**Arguments**:
* `id` — automatically generated ID if no value is provided.

**Example of use**:
```php
// Without $id parameter.
$documentId = $this->mongo_db->create_document_id();

// With $id parameter.
$anotherDocumentId = $this->mongo_db->create_document_id(12345);
```

### `get_document_id(document)`
Returns document ID of `$document`.

**Syntax**:
```php
function get_document_id(array $document): string
```

**Arguments**:
* `document` — document received by the library, **required**.

**Example of use**:
```php
// Load data.
$result = $this->mongo_db->where_gt('price', 100.00)->get('payments');

// Extract first document.
$document = $this->mongo_db->row_array($result);

// Request document ID.
$documentId = $this->mongo_db->get_document_id($document);
```