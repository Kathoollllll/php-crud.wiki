The following PHP files implement the core CRUD functionality for the MongoDB-based API handling animal data like cats.

### **create.php**

* Accepts a POST request with JSON body.

* Required fields: name, age, species, breed, sex, color.

* Returns a success message and inserted ID.

Example request body:

    {
       "name": "Myko",
       "age": 2,
       "species": "Cat",
       "breed": "Bombay",
       "sex": "Female",
       "color": "Black"
    }

### **read.php**

* Accepts a GET request.

* Fetches all documents from the collection.

* Returns an array of objects.

Sample output:

    [
      {
         "_id": "665a2c2e9b62b3531765fd11",
         "name": "Myko",
         "age": 2,
         "species": "Cat",
         "breed": "Bombay",
         "sex": "Female",
         "color": "Black",
      }
    ]

### **update.php**

* Accepts a PUT request with JSON body.

* Updates an existing document by _id.

* All fields must be provided (including id).

Example request body:

    {
       "id": "665a2c2e9b62b3531765fd11",
       "name": "Kath",
       "age": 3,
       "species": "Cat",
       "breed": "Bombay",
       "sex": "Female",
       "color": "Gray"
    }

### **delete.php**

* Accepts a DELETE request with JSON body.

* Deletes a document by _id.

* Requires id field in the body.

Example request body:

    {
       "id": "665a2c2e9b62b3531765fd11"
    }

