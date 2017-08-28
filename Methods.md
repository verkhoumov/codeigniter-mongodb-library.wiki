## Methods groups
### [Document](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Document-methods)
* [Document type converter](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Document-methods#document-type-converter): `document_to_array`, `document_to_object`.
* [Document ID](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Document-methods#document-id): `create_document_id`, `get_document_id`.

Example of use:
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
Basic methods: `date`, `timestamp`.

Example of use:
```php
$this->mongo_db
    ->where('_id', 777)
    ->set('date', $this->mongo_db->date());

$updateStatus = $this->mongo_db->update('news');
```

### [Other](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Other-methods)
Basic methods: `switch_db`, `reset_query`, `row_array`.

Example of use:
```php
// При смене базы данных будет создано новое соединение.
$this->mongo_db->switch_db('anotherDataBase');
```