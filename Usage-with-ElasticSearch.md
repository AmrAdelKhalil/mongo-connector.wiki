### The Basics

Mongo Connector can replicate to ElasticSearch using the Elastic DocManager. The most basic usage is the following:

    mongo-connector -m localhost:27017 -t localhost:9200 -d <your-doc-manager-folder>/elastic_doc_manager.py

This assumes there is a MongoDB replica set running on port 27017 and that ElasticSearch is running on port 9200 both on the local machine.

### Managing Refresh Behavior

A recent change to Mongo Connector disables the tool from automatically forcing a refresh on every write operation. This change was made to enable the Elasticsearch administrator to configure refresh behavior as increase overall performance. You can configure how often Elasticsearch indexes are refreshed either by changing the `refresh_interval` in the [index module settings](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index-modules.html) or [index settings](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/indices-update-settings.html).

Mongo Connector also provides the `--auto-commit-interval` option to override any configuration in Elasticsearch, though configuring refresh behavior in Elasticsearch should be preferred to this option. This option takes as an argument a number which is to be the maximum number of seconds allowed before a write must be committed. An argument of `0` means that every write operation is committed immediately:

    # commit every write immediately (this was the old behavior)
    mongo-connector --auto-commit-interval=0 -d elastic_doc_manager.py -t localhost:9200