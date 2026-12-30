# Chapter 001 - Build a Practical MongoDB Learning Path
## Build a practical learning path

MongoDB stores records as flexible documents. This course starts with the document model and basic shell use, then builds toward safe queries, aggregation, indexes, validation, and application access.

### A safe practice database

Use a disposable database while learning:

~~~javascript
use school
db.students.insertOne({ name: "Mira", age: 20, track: "data" })
db.students.find()
~~~

MongoDB may not create a database until its first write. Selecting a database name does not by itself store it; the insert creates data and makes the database visible.

### Study sequence

1. Learn the document model and connect with a shell.
2. Create a database and collections.
3. Insert, read, update, and delete documents.
4. Filter and modify data with operators.
5. Shape, group, join, and store aggregation results.
6. Add indexes and validation rules.
7. Connect applications through a driver and understand hosted visualization tools.
8. Review with exercises and a study plan.

### Example: keep a small data set

~~~javascript
db.students.insertMany([
  { name: "Mira", age: 20, track: "data", active: true },
  { name: "Dev", age: 18, track: "web", active: true },
  { name: "Noor", age: 22, track: "data", active: false }
])
~~~

Use the same sample data across lessons. This makes query results predictable and gives you a safe place to practice.

### Exercises - solved

1. **Where should a beginner run destructive experiments?**  
   **Solution:** In a disposable local database or dedicated test database, never in production.
2. **What is the main learning progression?**  
   **Solution:** Documents, CRUD, operators, aggregation, indexes, validation, then application integration.
3. **What should be checked before changing records?**  
   **Solution:** Run the filter as a read query and confirm exactly which documents match.

### Coding challenge - solved

**Challenge:** Create a school database and add two sample students.

**Solution:**

~~~javascript
use school
db.students.insertMany([
  { name: "Asha", age: 19, track: "web" },
  { name: "Kabir", age: 21, track: "data" }
])
db.students.find({}, { _id: 0, name: 1, age: 1, track: 1 })
~~~

The final query checks the inserted records while hiding generated identifiers from the display.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
