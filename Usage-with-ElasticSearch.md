### The Basics

Mongo Connector can replicate to ElasticSearch using the Elastic DocManager. The most basic usage is the following:

    mongo-connector -m localhost:27017 -t localhost:9200 -d elastic_doc_manager

old usage (before 2.0 release):

    mongo-connector -m localhost:27017 -t localhost:9200 -d <your-doc-manager-folder>/elastic_doc_manager.py

This assumes there is a MongoDB replica set running on port 27017 and that ElasticSearch is running on port 9200 both on the local machine.

### Elasticsearch Indexes, Mappings, and Types

Mongo-connector gives each MongoDB collection its own index in Elasticsearch. For example, documents from the collection `kittens` in the database `animals` will put into the `animals.kittens` index in Elasticsearch.

The `type` for every document is `string`. Thus, you can create [mappings](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/mapping.html) for the `string` type for each index, named after the MongoDB database and collection names as described above. There may be an effort soon to determine or generate a `type` for each collection dynamically and to have collections within the same database share the same Elasticsearch index.

### Support for GridFS

_New in Mongo Connector 2.0_

Starting in version 2.0, Mongo Connector can replicate files stored in GridFS to Elasticsearch using the [`attachment` mapping type](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/mapping-attachment-type.html). In order for this to work, you need to do the following:

1. Install the [attachment plugin](https://github.com/elasticsearch/elasticsearch-mapper-attachments).
2. Create the index where you will store your GridFS documents:

        curl -XPUT http://localhost:9200/myindex

3. Create a mapping corresponding to the MongoDB collection where your GridFS files are stored, and add a field called `content` with a type of `attachment`. For example, if your GridFS files are in the `fs` collection in MongoDB, you will want to create a `fs` mapping in Elasticsearch:

        curl -XPUT http://localhost:9200/myindex/fs/_mapping -d'{
            "fs": {
                "properties": {
                    "content": {"type": "attachment"}
        }}}'

### Managing Refresh Behavior

A recent change to Mongo Connector disables the tool from automatically forcing a refresh on every write operation. This change was made to enable the Elasticsearch administrator to configure refresh behavior as increase overall performance. You can configure how often Elasticsearch indexes are refreshed either by changing the `refresh_interval` in the [index module settings](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index-modules.html) or [index settings](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/indices-update-settings.html).

Mongo Connector also provides the `--auto-commit-interval` option to override any configuration in Elasticsearch, though configuring refresh behavior in Elasticsearch should be preferred to this option. This option takes as an argument a number which is to be the maximum number of seconds allowed before a write must be committed. An argument of `0` means that every write operation is committed immediately:

    # commit every write immediately (this was the old behavior)
    mongo-connector --auto-commit-interval=0 -d elastic_doc_manager -t localhost:9200