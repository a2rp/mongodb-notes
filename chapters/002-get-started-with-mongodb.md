# Chapter 002 - Understand MongoDB and Get Started
## Understand MongoDB and get started

MongoDB is a document database. A database contains collections, and a collection contains documents. Documents are BSON records, which support strings, numbers, dates, arrays, nested documents, booleans, and other typed values.

### Document model

~~~javascript
{
  _id: ObjectId("..."),
  name: "Mira",
  age: 20,
  active: true,
  address: { city: "Pune", postalCode: "411001" },
  skills: ["SQL", "JavaScript"]
}
~~~

Documents in one collection can have different fields, but an application should still choose a consistent shape for related records.

### Connect and inspect

After installing a compatible server or provisioning a hosted cluster, connect with mongosh using that deployment's connection details. Keep passwords private.

~~~javascript
db
show dbs
show collections
db.serverStatus().version
~~~

The db helper displays the selected database. A newly selected database may not appear in the database list until it contains data.

### Document terms

| Document database | Rough relational counterpart |
| --- | --- |
| Database | Database |
| Collection | Table |
| Document | Row |
| Field | Column |

This is a mental mapping, not an exact equivalence. MongoDB can embed a related object or array inside one document, while relational designs often spread the data across tables.

### Exercises - solved

1. **Where would an array of a student's skills live?**  
   **Solution:** It can be an array field inside the student's document when the list belongs naturally to that student.
2. **Does selecting a database always create it immediately?**  
   **Solution:** No. It becomes persistent after data or a collection is written.
3. **What does _id do?**  
   **Solution:** It uniquely identifies a document in its collection. MongoDB creates one when an insert does not provide it.

### Coding challenge - solved

**Challenge:** Insert one nested document and read the city field.

**Solution:**

~~~javascript
use school
db.students.insertOne({
  name: "Ravi",
  address: { city: "Jaipur", postalCode: "302001" }
})
db.students.find(
  { name: "Ravi" },
  { _id: 0, name: 1, "address.city": 1 }
)
~~~

The dot path addresses a nested field, and the projection limits the returned fields.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
