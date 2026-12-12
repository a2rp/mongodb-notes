# Chapter 008 - Update Documents Safely
## Update documents safely

Update methods use a filter to find documents and update operators to change fields. A document update should specify the smallest intended change.

### Update one document

~~~javascript
db.students.updateOne(
  { name: "Mira" },
  { $set: { active: true, track: "web" } }
)
~~~

$set changes named fields and leaves other fields alone. Check matchedCount and modifiedCount in the result.

### Update several documents

~~~javascript
db.students.updateMany(
  { active: false },
  { $set: { status: "paused" } }
)
~~~

updateMany changes every matching document. Preview the filter first:

~~~javascript
db.students.find({ active: false })
db.students.countDocuments({ active: false })
~~~

### Replacement and upsert

replaceOne replaces the document body apart from _id; fields not included are removed. Use it carefully. An upsert creates a document if none matches:

~~~javascript
db.courses.updateOne(
  { code: "DB101" },
  { $set: { title: "Mongo Basics" } },
  { upsert: true }
)
~~~

### Exercises - solved

1. **How can one field be changed without replacing the rest of a document?**  
   **Solution:** Use an update operator such as $set.
2. **What does updateMany do?**  
   **Solution:** It applies the update to every document matching the filter.
3. **When can an upsert insert a new document?**  
   **Solution:** When its filter matches nothing and { upsert: true } is supplied.

### Coding challenge - solved

**Challenge:** Add a beginner level to every course that does not already have it.

**Solution:**

~~~javascript
db.courses.updateMany(
  { level: { $exists: false } },
  { $set: { level: "beginner" } }
)
~~~

The $exists filter avoids overwriting levels already set.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
