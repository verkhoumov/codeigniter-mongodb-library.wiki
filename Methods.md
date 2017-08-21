## Methods groups
### [Document](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Document-methods)
* [Document type converter](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Document-methods#document-type-converter): `document_to_array`, `document_to_object`.
* [Document ID](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Document-methods#document-id): `create_document_id`, `get_document_id`.

Пример использования:
```php
// Generate new ID for document in format MongoDB\BSON\ObjectID.
$documentId = $this->mongo_db->create_document_id();

// Add document with generated ID.
$insertId = $this->mongo_db->insert('news', [
    '_id' => $documentId,
    'title' => 'Just smile, this little Easter egg special for you, bro! :)'
]);
```
Now `$insertId` corresponds to `$documentId`, but only in different formats.

### [Date](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Date-methods)
Ключевые методы: `date`, `timestamp`.

Пример использования:
```php
```

### [Other](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Other-methods)
Ключевые методы: `switch_db`, `reset_query`, `row_array`.

Пример использования:
```php
```