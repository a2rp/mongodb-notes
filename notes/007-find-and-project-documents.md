# Chapter 007 - Find Documents and Choose Returned Fields
## Find documents and choose returned fields

find selects documents with a filter. An empty filter matches every document. A projection controls which fields are returned.

### Basic reads

~~~javascript
db.students.find()
db.students.find({ track: "data" })
db.students.find({ age: { $gte: 18 } })
db.students.findOne({ name: "Mira" })
~~~

A cursor can be chained with methods such as sort, limit, and skip.

### Projection

~~~javascript
db.students.find(
  { active: true },
  { _id: 0, name: 1, age: 1 }
)
~~~

Here 1 includes a field and 0 excludes it. In most projections, do not mix inclusion and exclusion, except for _id.

Nested fields use dot notation:

~~~javascript
db.students.find(
  { "address.city": "Pune" },
  { _id: 0, name: 1, "address.city": 1 }
)
~~~

### Useful read methods

~~~javascript
db.students.countDocuments({ active: true })
db.students.distinct("track")
db.students.find({}).sort({ age: -1 }).limit(3)
~~~

-1 sorts descending and 1 sorts ascending.

### Exercises - solved

1. **How do you match every document?**  
   **Solution:** Use an empty filter: db.students.find({}).
2. **How do you return only name and age while hiding _id?**  
   **Solution:** Use { _id: 0, name: 1, age: 1 } as the projection.
3. **What does sort({ age: -1 }) mean?**  
   **Solution:** Sort by age from highest to lowest.

### Coding challenge - solved

**Challenge:** Return the three oldest active students with only name, age, and track.

**Solution:**

~~~javascript
db.students.find(
  { active: true },
  { _id: 0, name: 1, age: 1, track: 1 }
).sort({ age: -1 }).limit(3)
~~~

The filter, projection, sort, and limit each have one clear job.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
