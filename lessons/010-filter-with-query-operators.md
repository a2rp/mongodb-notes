# Chapter 010 - Filter Data with Query Operators
## Filter data with query operators

Query operators express comparisons, set membership, existence checks, and logical combinations.

### Comparison and membership

~~~javascript
db.students.find({ age: { $gt: 18 } })
db.students.find({ age: { $gte: 18, $lte: 22 } })
db.students.find({ track: { $in: ["data", "web"] } })
db.students.find({ score: { $ne: 0 } })
~~~

Common comparisons include $eq, $ne, $gt, $gte, $lt, and $lte. $in matches any listed value; $nin excludes listed values.

### Logical operators and field checks

~~~javascript
db.students.find({
  $or: [{ track: "data" }, { age: { $lt: 18 } }]
})
db.students.find({ active: { $exists: true } })
db.students.find({ name: { $regex: "^Mi", $options: "i" } })
~~~

$and, $or, $nor, and $not combine conditions. Separate fields in the same filter already imply AND.

### Arrays and nested fields

~~~javascript
db.students.find({ skills: "MongoDB" })
db.students.find({ skills: { $all: ["MongoDB", "JavaScript"] } })
db.students.find({ "address.city": "Pune" })
~~~

A direct array value query can match an element. $all requires every listed element.

### Exercises - solved

1. **Find ages from 18 through 22 inclusive.**  
   **Solution:** { age: { $gte: 18, $lte: 22 } }.
2. **Find either data-track students or active students.**  
   **Solution:** { $or: [{ track: "data" }, { active: true }] }.
3. **Find documents whose email field is missing.**  
   **Solution:** { email: { $exists: false } }.

### Coding challenge - solved

**Challenge:** Find active data-track students aged at least 18 who know both MongoDB and JavaScript.

**Solution:**

~~~javascript
db.students.find({
  active: true,
  track: "data",
  age: { $gte: 18 },
  skills: { $all: ["MongoDB", "JavaScript"] }
})
~~~

Separate fields combine as AND, while $all checks all required array values.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
