# Chapter 017 - Filter Pipeline Input with Match
## Filter pipeline input with $match

$match applies a query filter inside an aggregation pipeline. It uses the same kinds of query predicates as find.

### Filter before grouping

~~~javascript
db.orders.aggregate([
  { $match: { status: "paid", amount: { $gte: 100 } } },
  { $group: { _id: "$customerId", sales: { $sum: "$amount" } } }
])
~~~

Only paid orders of at least 100 contribute to each customer's total.

### Combine conditions

~~~javascript
db.students.aggregate([
  {
    $match: {
      active: true,
      $or: [{ track: "data" }, { age: { $lt: 18 } }]
    }
  },
  { $project: { _id: 0, name: 1, track: 1, age: 1 } }
])
~~~

A selective $match near the beginning can reduce work and may use indexes when placed before transformations that prevent index use.

### Exercises - solved

1. **What does $match do?**  
   **Solution:** It keeps documents that satisfy its query filter.
2. **Why usually filter before grouping?**  
   **Solution:** It prevents irrelevant documents from contributing and reduces processing.
3. **Can $match use $gte and $or?**  
   **Solution:** Yes. It accepts standard query filter operators.

### Coding challenge - solved

**Challenge:** Group only completed orders placed in 2026 by payment method.

**Solution:**

~~~javascript
db.orders.aggregate([
  { $match: { status: "complete", year: 2026 } },
  { $group: { _id: "$paymentMethod", count: { $sum: 1 }, total: { $sum: "$amount" } } },
  { $sort: { total: -1 } }
])
~~~

The match stage defines which orders count before the summary is calculated.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB aggregation](https://www.mongodb.com/docs/manual/aggregation/)
