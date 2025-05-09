The application consists of the following PHP files, each representing a RESTful endpoint:

`config.php`
* Connects to MongoDB using the Composer-installed library.

* Initializes the testdb database and selects the users collection.

`create.php`
* Accepts JSON-formatted POST data with name and email fields.

* Validates input and inserts a new user document.

* Returns a success message with the generated document ID.

`read.php`
* Retrieves all documents from the users collection.

* ObjectId and UTCDateTime values are converted to readable string formats.

* Returns a JSON array of all user documents.

`update.php`
* Accepts PUT request data in JSON format including id, name, and email.

* Updates the corresponding MongoDB document by ID.

* Returns a success message if the update is successful.

`delete.php`
* Accepts DELETE request data in JSON format with a valid id.

* Deletes the user document with the matching ObjectId.

* Returns a confirmation message.

