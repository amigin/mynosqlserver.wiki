NoSql database with local cache feature.

* All the records in the database has the double primary key (PartitionKey and RowKey);
* If we want to identify the row we specify PartitionKey and RowKey;
* If we specify PartitionKey only - we get all the records of partition;
* If we specify no PartitionKey and no RowKey - we get all the records of the table;

The usual case scenario - we have all the record with the context of the client - so we save them with PartitionKey = Client ID and RowKey = Operation ID;



