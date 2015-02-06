This page details all the options that can be specified in Mongo Connector's configuration file.

Mongo Connector uses JSON as the format for it's configuration file. We'll use MongoDB "dot-notation" for the configuration option names themselves. For example, we'll use the name `authentication.password` to mean:

    {"authentication": {"password": XXX}}

### Configuration Options

#### `mainAddress`

_Command-line equivalent: `-m`, `--main`_
_Default: localhost:27017_

The address of the replica set or sharded cluster from which to replicate. This may be any [MongoDB connection string](http://docs.mongodb.org/manual/reference/connection-string/).

#### `oplogFile`

_Command-line equivalent: `-o`, `--oplog-ts`_
_Default: oplog.timestamp_

The path to the oplog progress file. 

#### `noDump`

_Command-line equivalent: `--no-dump`_
_Default: `false`_

Do not dump collections prior to tailing the oplog.

#### `batchSize`

_Command-line equivalent: `--batch-size`_
_Default: -1_

Number of records processed from the oplog before updating the timestamp file.

#### `verbosity`

_Command-line equivalent: `-v`, `--verbose`_
_Default: 0_

The verbosity of Mongo Connector. Note that the command-line option only turns on/off debug-level logging. Currently, this option may be set to 0 or 1, indicating whether to log debug-level output or not. In the future, more fine-grained logging may be implemented.

#### `continueOnError`

_Command-line equivalent: `--continue-on-error`_
_Default: false_

Whether to continue tailing the oplog after an error occurred _while dumping a collection_. This doesn't effect the connector's behavior while already tailing the oplog.

#### `logging.type`

_Command-line equivalents: `--logfile`, `-s`, `--enable-syslog`_
_Default: file_

Where to direct Mongo Connector logs. This may be one of "file", "syslog", or "stream".

#### `logging.filename`

_Command-line equivalent: `--logfile`_
_Default: mongo-connector.log_

The path to Mongo Connector's log file. This option only applies if `logging.type` is "file".

#### `logging.rotationWhen`

_Command-line equivalent: `--logfile-when`_
_Default: midnight_

The type of period defining when Mongo Connector should rotate its log file. This must be one of:
- S (second)
- M (minute)
- H (hour)
- D (day)
- W0 - W6 (days of the week, numbered 0 - 6)
- midnight

This option only applies if `logging.type` is "file".

TODO: link to documentation

#### `logging.rotationInterval`

_Command-line equivalent: `--logfile-interval`_
_Default: 1_

How frequently the log file should be rotated. Specifically, how many units of `logging.rotationWhen` should occur before rotation.

This option only applies if `logging.type` is "file".