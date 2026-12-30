# Chapter 003 - Use MongoDB Query and Command Patterns
## Use MongoDB query and command patterns

MongoDB applications and mongosh express filters and updates as BSON-shaped documents. The same query language supports finding records, updating records, deleting records, and running aggregation pipelines.

### A filter is a document

~~~javascript
{ track: "data" }
{ age: { $gte: 18 } }
{ active: true, track: "data" }
~~~

Different fields in one filter are combined with AND by default. Operators such as $or express alternatives.

### Common shell methods

~~~javascript
db.students.find({ active: true })
db.students.findOne({ name: "Mira" })
db.students.insertOne({ name: "Zoya", age: 19 })
db.students.updateOne({ name: "Zoya" }, { $set: { active: true } })
db.students.deleteOne({ name: "Zoya" })
~~~

find returns a cursor, so it can be sorted, limited, and iterated. findOne returns one matching document or null.

### Read before write

Before a broad update or delete, preview the filter:

~~~javascript
db.students.find({ track: "data" })
db.students.countDocuments({ track: "data" })
~~~

Then use a specific write method such as updateMany or deleteMany only when changing all matches is intentional.

### The HTTP Data API concept

A driver is the normal application interface: it connects using the MongoDB protocol and exposes typed database operations. A former hosted HTTP Data API offered JSON requests, but that service reached end of life in 2025 and is unavailable now. Do not design a new application around it. Use a server-side driver behind your own authenticated API when an HTTP interface is needed.

### Exercises - solved

1. **What does the filter { age: { $gte: 18 } } select?**  
   **Solution:** Documents whose age is at least 18.
2. **Should a browser application contain a database password?**  
   **Solution:** No. Keep database credentials on a trusted server and expose only authorized application routes.
3. **How can you preview a delete filter?**  
   **Solution:** Run find(filter) and optionally countDocuments(filter) first.

### Coding challenge - solved

**Challenge:** Find active learners in the web track who are adults, then count them.

**Solution:**

~~~javascript
const filter = { active: true, track: "web", age: { $gte: 18 } };
db.students.find(filter);
db.students.countDocuments(filter);
~~~

The same named filter can be reused for a read and a count.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
