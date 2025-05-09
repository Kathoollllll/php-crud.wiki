To test the API endpoints, Postman was used with the server running locally. 

**1. Test create.php**

* Method: POST

* URL: http://localhost/php-mongo-crud/create.php

* Body → raw → JSON:

json
Copy
Edit
{
  "name": "Kath",
  "age": 3,
  "species": "Cat",
  "breed": "Bombay",
  "sex": "Female",
  "color": "Black"
}
**2. Test read.php**

* Method: GET

* URL: http://localhost/php-mongo-crud/read.php

* No body needed.

* Returns all animal entries.

**3. Test update.php**

* Method: PUT

* URL: http://localhost/php-mongo-crud/update.php

* Body → raw → JSON:

json
Copy
Edit
{
  "id": "REPLACE_WITH_REAL_ID",
  "name": "Kath",
  "age": 4,
  "species": "Cat",
  "breed": "Bombay",
  "sex": "Female",
  "color": "Gray"
}

**4. Test delete.php**

* Method: DELETE

* URL: http://localhost/php-mongo-crud/delete.php

* Body → raw → JSON:

json
Copy
Edit
{
  "id": "REPLACE_WITH_REAL_ID"
}

The id used in update and delete operations must match the ObjectId returned during user creation.