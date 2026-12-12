# Chapter 019 - Count Documents and Group Results
## Count documents and groups

MongoDB offers a countDocuments method for filtered collection counts and a $count aggregation stage for counting documents at a point in a pipeline.

### Count a filtered collection

~~~javascript
db.students.countDocuments({ active: true })
db.students.countDocuments({ track: "data", age: { $gte: 18 } })
~~~

countDocuments returns a numeric count. It is preferred when you need an accurate count for a filter.

### Count after a pipeline

~~~javascript
db.orders.aggregate([
  { $match: { status: "paid" } },
  { $count: "paidOrderCount" }
])
~~~

The $count stage names the field in the output document. If no documents reach it, the pipeline returns no count document. You can use $group with _id: null and $sum: 1 for a combined count and other totals.

### Count per category

~~~javascript
db.students.aggregate([
  { $group: { _id: "$track", students: { $sum: 1 } } },
  { $sort: { students: -1 } }
])
~~~

### Exercises - solved

1. **Count active students with a filtered collection query.**  
   **Solution:** db.students.countDocuments({ active: true }).
2. **What does $count return for an empty pipeline input?**  
   **Solution:** It emits no document, so the aggregation result is empty.
3. **How can you count by track?**  
   **Solution:** Group on $track and accumulate $sum: 1.

### Coding challenge - solved

**Challenge:** Count paid orders per customer and show only customers with at least two.

**Solution:**

~~~javascript
db.orders.aggregate([
  { $match: { status: "paid" } },
  { $group: { _id: "$customerId", paidOrders: { $sum: 1 } } },
  { $match: { paidOrders: { $gte: 2 } } },
  { $sort: { paidOrders: -1 } }
])
~~~

The second match filters the grouped summary documents, not the original orders.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB aggregation](https://www.mongodb.com/docs/manual/aggregation/)
