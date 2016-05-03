# Records

As a user I should be able to add records to the system.

A record is a `price` and `description`. Initially we will assume that all records for a user are made from the same account allowing us to simply have positive and negative price values in order to represent earnings and expenses respectively.

The following properties are available for a record:

* `price`: positive is income, negative is expense
* `description`: optional description for the record
* `datetime`: the date and time of the record
* `attachment`: optional file uploaded with the record (most likely image)
* `category`: optional category (e.g.: rent, advertising, hosting service, etc) for organisational purposes
