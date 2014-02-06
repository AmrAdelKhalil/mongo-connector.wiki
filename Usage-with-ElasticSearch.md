### The Basics

Mongo Connector can replicate to ElasticSearch using the Elastic DocManager. The most basic usage is the following:

    mongo-connector -m localhost:27017 -t localhost:9200 -d <your-doc-manager-folder>/elastic_doc_manager.py

This assumes there is a MongoDB replica set running on port 27017 and that ElasticSearch is running on port 9200 both on the local machine.

