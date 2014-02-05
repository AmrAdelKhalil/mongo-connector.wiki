This page explains how to get started replicating from MongoDB with Mongo Connector to a generic external database.

1. Install Mongo Connector. [This page](Installation) explains how.
2. Start up a MongoDB replica set. The [MongoDB Manual](http://docs.mongodb.org/manual/tutorial/deploy-replica-set/) has a thorough explanation of how to do this. For development purposes, it's probably sufficient to use a single mongod instance:

        $ mongod --replSet neverUseThisInProd
        $ mongo
        > rs.initiate()

3. Start up your other database. This example will use Solr.
4. Start up Mongo Connector:

        mongo-connector -m localhost:27017 -t 