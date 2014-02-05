### The Basics

Mongo Connector can replicate to the Solr search engine using the Solr DocManager. The most basic usage is the following:

    mongo-connector -m localhost:27017 -t http://localhost:8983/solr -d <your-doc-manager-folder>/solr_doc_manager.py

This assumes there is a MongoDB [replica set](http://docs.mongodb.org/manual/tutorial/deploy-replica-set/) running on port 27017 and that Solr is running on port 8983 both on the local machine.

### Mongo Connector and schema.xml

Additionally, Mongo Connector comes with [an example `schema.xml`](https://github.com/10gen-labs/mongo-connector/blob/master/mongo_connector/doc_managers/schema.xml) file that can help get you started integrating MongoDB with Solr search. [Solr reads schema.xml](http://wiki.apache.org/solr/SchemaXml) in order to find field types, fields that documents may have, the primary key, and more. Mongo Connector will try to obtain the schema for Solr using the [LukeRequestHandler](http://wiki.apache.org/solr/LukeRequestHandler) at a special URI [`admin/luke/?show=schema&wt=json`](http://localhost:8983/solr/admin/luke/?show=schema&wt=json) that is appended to the base Solr URL. So, in the example above, Mongo Connector will try to obtain the schema for Solr by sending a GET request to `http://localhost:8983/solr/admin/luke/?show=schema&wt=json`.

Mongo Connector will drop fields from MongoDB documents that aren't declared in your Solr core's schema in order to avoid Solr throwing exceptions and failing to insert those documents. If you don't define the fields you want in `schema.xml` and reload the Solr core, Mongo Connector will merrily continue stripping your MongoDB documents of the offending fields. You can check what Solr thinks the schema to your core is by visiting the aforementioned endpoint in your browser.