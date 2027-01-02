# Chapter 005 - Create and Configure Collections
## Create and configure collections

Collections hold related documents. MongoDB can create a collection explicitly or create it automatically when the first document is inserted.

### Explicit creation

~~~javascript
use school
db.createCollection("students")
show collections
~~~

Explicit creation is useful when you need options, such as a capped collection or a validator. For ordinary collections, an insert is often enough.

~~~javascript
db.courses.insertOne({ code: "DB101", title: "Document Data" })
~~~

### Add validation when creating a collection

~~~javascript
db.createCollection("members", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "email"],
      properties: {
        name: { bsonType: "string" },
        email: { bsonType: "string" }
      }
    }
  }
})
~~~

The validator checks documents written to the collection. Validation details belong in the schema validation chapter.

### Naming and design

Choose a clear collection name and use it consistently. Embedding small, bounded data that is read together can simplify a document. Large or frequently changing relationships may be better in a separate collection.

### Exercises - solved

1. **When does MongoDB create a collection automatically?**  
   **Solution:** On the first insert into a collection name that does not yet exist.
2. **Why create a collection explicitly?**  
   **Solution:** To set options such as validation before data arrives.
3. **Is a collection schema always identical for every document?**  
   **Solution:** Not by default, but a consistent application design and optional validator help maintain quality.

### Coding challenge - solved

**Challenge:** Create a courses collection with a required string code, then insert one valid document.

**Solution:**

~~~javascript
db.createCollection("courses", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["code"],
      properties: { code: { bsonType: "string" } }
    }
  }
})
db.courses.insertOne({ code: "JS201", title: "JavaScript Basics" })
~~~

The insert supplies the required field with the expected BSON type.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
