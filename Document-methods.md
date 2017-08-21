## Document type converter: 
### `document_to_array(document)`
Converts document from format gotten from database to classical array.

**Syntax**:
```php
function document_to_array(stdClass $document): array
```

**Arguments**:
* `document` — исходный документ, полученный из MongoDB, **required**.

### `document_to_object(document)`
Converts document from format gotten from database to classical object.

**Syntax**:
```php
function document_to_object(stdClass $document): stdClass
```

**Arguments**:
* `document` — исходный документ, полученный из MongoDB, **required**.

**NOTE**: Методы `document_to_array` и `document_to_object` используются только в тех случаях, когда Вы выполняете запросы к MongoDB без использования текущей библиотеки и хотите выполнить валидную конвертацию полученного документа в стандартный массив или объект.

## Document ID: 
### `create_document_id([id])`
Generates new ID for document in format `MongoDB\BSON\ObjectID`.

**Syntax**:
```php
function create_document_id(mixed $id): ObjectID
```

**Arguments**:
* `id` — если не указать данный параметр, ID документа будет сгенерирован автоматически.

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
* `document` — документ, полученный средствами библиотеки, **required**.

**Example of use**:
```php
// Загружаем данные.
$result = $this->mongo_db->where_gt('price', 100.00)->get('payments');

// Извлекаем первый документ.
$document = $this->mongo_db->row_array($result);

// Запрашиваем ID документа.
$documentId = $this->mongo_db->get_document_id($document);
```