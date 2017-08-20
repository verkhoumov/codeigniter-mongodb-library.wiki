* возможность построения запросов со множеством условий
* 2 варианта использования where условий: lt и where_lt
* использование dot notation в нейминге полей таблицы

## Select
`select`

Основные методы: 
* [Where operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#where-operators): `where`, `gt`, `where_gt`, `gte`, `where_gte`, etc.
* [Element operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#element-operators): `exists`, `where_exists`, `type`, `where_type`.
* [Evaluation operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#evaluation-operators): `mod`, `where_mod`, `regex`, etc.
* [Geospatial operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#geospatial-operators): **not implemented**.
* [Array operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#array-operators): `all`, `where_all`, `elemMatch`, etc.
* [Bitwise operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#bitwise-operators): `bitsAllSet`, `where_bitsAllSet`, `bitsAnySet`, etc.
* [Projection operators](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#projection-operators): `findOne`, `findOne_elemMatch`, `slice`.
* [Sort](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#sort): `sort`.
* [Limit & Offset](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#limit--offset): `limit`, `offset`.
* [Execute select queries](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#execute-select-queries): `get`, `getWhere`, `getOne`, etc.

Специальные методы:
* [Document type converter](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#document-type-converter): `document_to_array`, `document_to_object`.
* [Document ID](https://github.com/verkhoumov/codeigniter-mongodb-library/wiki/Select-queries#document-id): `create_document_id`, `get_document_id`.

## Insert
## Update
## Delete
## Commands & Aggregation