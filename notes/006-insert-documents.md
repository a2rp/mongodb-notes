# Chapter 006 - Insert One or Many Documents
## Insert one or many documents

An insert adds a document to a collection. If the document does not include _id, MongoDB generates a unique ObjectId for it.

### Insert one document

~~~javascript
db.students.insertOne({
  name: "Mira",
  age: 20,
  track: "data",
  skills: ["SQL", "Python"],
  address: { city: "Pune" }
})
~~~

Objects use braces, arrays use brackets, strings use quotes, and values have types. A nested object is useful for small information that belongs to one student.

### Insert a batch

~~~javascript
db.students.insertMany([
  { name: "Dev", age: 18, track: "web" },
  { name: "Noor", age: 22, track: "data" }
])
~~~

By default, an ordered batch stops at the first write error. insertMany(docs, { ordered: false }) attempts later documents too, but you should inspect the returned result and errors.

### Stable identifiers

You can provide your own _id when you need a stable application identifier:

~~~javascript
db.courses.insertOne({ _id: "DB101", title: "Document Data" })
~~~

The _id value must be unique within that collection. Do not reuse another document's ID.

### Exercises - solved

1. **What happens if an inserted document has no _id?**  
   **Solution:** The server generates an ObjectId.
2. **When is insertMany useful?**  
   **Solution:** When several related starter records should be inserted in one operation.
3. **Can two documents in one collection share the same _id?**  
   **Solution:** No. _id is unique within the collection.

### Coding challenge - solved

**Challenge:** Insert two courses, each with an array of prerequisite codes, and show the inserted records.

**Solution:**

~~~javascript
db.courses.insertMany([
  { code: "DB101", title: "Mongo Basics", prerequisites: [] },
  { code: "DB201", title: "Aggregation", prerequisites: ["DB101"] }
])
db.courses.find({ code: { $in: ["DB101", "DB201"] } })
~~~

The final query confirms the batch and demonstrates membership filtering.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
