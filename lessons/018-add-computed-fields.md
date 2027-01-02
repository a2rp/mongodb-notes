# Chapter 018 - Add Computed Fields with Add Fields
## Add computed fields with $addFields

$addFields preserves existing fields and adds or replaces fields with calculated values. $set is an alias with the same aggregation-stage behavior.

### Add a calculation

~~~javascript
db.orders.aggregate([
  {
    $addFields: {
      tax: { $multiply: ["$amount", 0.08] },
      totalWithTax: { $add: ["$amount", { $multiply: ["$amount", 0.08] }] }
    }
  },
  { $project: { _id: 0, amount: 1, tax: 1, totalWithTax: 1 } }
])
~~~

The new field expressions are computed from each input document.

### Add a label from existing fields

~~~javascript
db.students.aggregate([
  {
    $addFields: {
      displayName: { $concat: ["$name", " - ", "$track"] },
      adult: { $gte: ["$age", 18] }
    }
  }
])
~~~

If a field already exists, $addFields replaces its value in the pipeline output. It does not change the stored collection by itself.

### Exercises - solved

1. **Does $addFields modify stored documents?**  
   **Solution:** No. It adds fields to pipeline results unless a write stage is used.
2. **How can you add tax equal to eight percent of amount?**  
   **Solution:** Use { tax: { $multiply: ["$amount", 0.08] } }.
3. **What is $set in an aggregation pipeline?**  
   **Solution:** An alias for the $addFields stage.

### Coding challenge - solved

**Challenge:** Add a boolean field called passing for students with score at least 50.

**Solution:**

~~~javascript
db.students.aggregate([
  { $addFields: { passing: { $gte: ["$score", 50] } } },
  { $project: { _id: 0, name: 1, score: 1, passing: 1 } }
])
~~~

The comparison expression produces true or false for each result document.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
