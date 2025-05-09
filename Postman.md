To test the API endpoints, Postman was used with the server running locally. If requests failed to send, the Postman Desktop Agent was installed.

### **Creating a User**
* Endpoint: POST http://localhost/php-mongo-crud/create.php

* Body (JSON):

`{
  "name": "Alice",
  "email": "alice@example.com"
}`


### **Reading Users**
* Endpoint: GET http://localhost/php-mongo-crud/read.php

* Returns a list of users with stringified _id and formatted created_at fields.

### **Updating a User**
* Endpoint: PUT http://localhost/php-mongo-crud/update.php

* Body (JSON):

`{
  "id": "replace_with_valid_id",
  "name": "Alice Updated",
  "email": "alice.updated@example.com"
}`

### **Deleting a User**
* Endpoint: DELETE http://localhost/php-mongo-crud/delete.php

* Body (JSON):
`{
  "id": "replace_with_valid_id"
}`

The id used in update and delete operations must match the ObjectId returned during user creation.