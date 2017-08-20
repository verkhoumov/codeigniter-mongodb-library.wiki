### Metohds: 
* select

### Where operators:
* where
* gt
* where_gt
* gte
* where_gte
* lt
* where_lt
* lte
* where_lte
* beth
* where_beth
* beth_equal
* where_beth_equal
* nbeth
* where_nbeth
* nbeth_equal
* where_nbeth_equal
* ne
* where_ne
* in
* where_in
* nin
* where_nin
* or
* or_where
* and
* and_where
* not
* not_where
* nor
* nor_where

### Element operators: 
* exists
* where_exists
* type
* where_type

### Evaluation operators:
* mod
* where_mod
* regex
* like
* where_text ($language, $caseSensitive, $diacriticSensitive)
* textScore
* textScore_sort
* js
* where_js

### Geospatial operators:
Not implemented. Sorry.

### Array operators:
* all
* where_all
* elemMatch
* where_elemMatch
* size
* where_size

### Bitwise operators:
* bitsAllSet
* where_bitsAllSet
* bitsAnySet
* where_bitsAnySet
* bitsAllClear
* where_bitsAllClear
* bitsAnyClear
* where_bitsAnyClear

### Projection operators: 
* findOne
* findOne_elemMatch
* slice

### Sort: 
* sort

### Limit & Offset: 
* limit
* offset

### Execute select queries: 
* get
* getWhere
* getOne
* getOneWhere
* count

### Document type converter: 
* document_to_array
* document_to_object

### Document ID: 
* create_document_id
* get_document_id