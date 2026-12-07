# Databases, SQL, and NoSQL

A database is an organized store of data. A database management system is the software that stores it and answers queries from people and from applications.

## Two models

| | Relational (SQL) | Document (MongoDB) |
| :-- | :-- | :-- |
| Shape | Tables, rows, and columns | Collections, documents, and fields |
| Schema | Declared up front. Rows in a table share columns | Flexible. Documents in one collection can differ |
| Links | Joins are a basic tool | Embedding is the usual tool. `$lookup` can join when you need it |
| Transactions | A core feature | Supported, especially on a replica set |
| Scaling | Vertical scaling is common. Horizontal scaling is possible and costs more design | Sharding is a first-class horizontal option. Vertical scaling works too |
| This course | Useful when relations and constraints lead | Used by the DevTinder API |

"No joins" and "no need to design the data" are both overstatements. MongoDB can join. You still decide what is embedded and what is referenced, and you live with duplication when you embed. The gain is flexibility and fewer joins on the hot path, not freedom from modeling.

MongoDB documents are **BSON**, a binary format that maps closely to JSON and adds types JSON does not have, such as `Date`, `ObjectId`, and 64-bit integers. They are not JSON files on disk.

## The Node driver and Mongoose

`js/mongodb-client/crud.js` uses the official driver, `MongoClient`, to create, read, update, and delete documents. That driver is production software. Plenty of services run it directly.

Mongoose sits on top of the driver and adds schemas, casts, validation, and model helpers. DevTinder uses Mongoose. That is a project choice for structure, not a rule that the driver is only for experiments.

Pick the driver when you want queries with no schema layer. Pick Mongoose when the schema, the validators, and the model API are earning their keep.
