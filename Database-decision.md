We are storing patient records that conform to the SHR standard. Currently SHR can be represented in the following forms: Cameo, JSON, FHIR, and ES6 classes.

This is a database on the backend of Flux Notes, which uses the ES6 classes as its representation within the application, and JSON for communication with the backend.

A database that can store in a supported SHR format natively has the potential to avoid a layer of translation between database format and an SHR format.

A database that supports pure SQL tables could currently only directly store a supported SHR format in manners that are less than ideal and not normalized, 
 for example storing an entire JSON document in one row. More flexible means of storing SHR in a SQL-only database would require some sort of object-relational mapping if
 starting from the ES6 classes, or XML/JSON to relational table mapping if starting from JSON or FHIR.
 
 
Since we are starting with a patient record in document form (JSON, but also FHIR and even Cameo), a document-oriented database is closer to what we need.
It is important that the license terms of the chosen database allow for redistribution, as Flux Notes is openly available and it should be possible 
 to install it on-premises at a hospital if necessary. 
 
The Apache license, GNU Affero GPL, and the BSD license meet this criteria, and are permissive free software licenses in general. 
The license for Microsoft SQL Server 2016 and Oracle Database, which allow for some limited JSON storage, do not meet this criteria.

MySQL has recently introduced a JSON data type, and has a Javascript API. However, it is licensed under both the GPL and a commercial paid license.
 It appears that as Flux Notes is an open source application, we would be covered under the GPL license.
 It is unclear if the licensing terms of MySQL would allow it to be used at a for-profit hospital.

The Flux Notes code is is written in Javascript, and the chosen database must be accessible either by a Javascript client or HTTP.

Searching the list at https://en.wikipedia.org/wiki/Document-oriented_database we find several that meet these criteria:

* Couchbase Server - started as a key-value store that added persistence. Distributed. N1QL query language. Aimed at realtime performance. 
* CouchDB - Stores data in JSON, query language is Javascript, HTTP API, Apache project. No database locking. 
* HyperDex - project inactive as of 2016.
* RethinkDB - creating company shut down, no longer offering support, open-sourced their code
* MongoDB - Interact with data in JSON (Stored in BSON), widely used, server-side Javascript execution possible
* TokuMX - fork of MongoDB for write-intensive workloads, otherwise very similar to MongoDB.


Of these, the most viable options are CouchDB and MongoDB.
MongoDB has the larger set of third-party tools and will likely be more familiar to developers and installers of Flux Notes.
For these reasons, Flux Notes should use MongoDB as its database.

Searching in MongoDB is straightforward. For our most common use case, we will be querying for all Entries associated with a given patient, identified by shrId. To search the entire document collection for all documents with that shrId, the query is: `db.entries.find( { shrId : "the ID value in GUID form" } )`
