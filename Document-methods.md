## Document type converter: 
### document_to_array(document)
Converts document from format gotten from database to classical array.

Syntax:
```php
function document_to_array(stdClass $document): array
```

Arguments:
* `document` — исходный документ, полученный из MongoDB.

***

### document_to_object(document)
Converts document from format gotten from database to classical object.

Syntax:
```php
function document_to_object(stdClass $document): stdClass
```

Arguments:
* `document` — исходный документ, полученный из MongoDB.

***

**NOTE**: Методы `document_to_array` и `document_to_object` используются только в тех случаях, когда Вы выполняете запросы к MongoDB без использования текущей библиотеки и хотите выполнить валидную конвертацию полученного документа в стандартный массив или объект.

## Document ID: 
### create_document_id(id)
Generates new ID for document in format MongoDB\BSON\ObjectID.

Syntax:
```php
function document_to_object(stdClass $document): stdClass
```

### get_document_id(document)
Returns document ID of $document.
Syntax:
```php
function document_to_object(stdClass $document): stdClass
```