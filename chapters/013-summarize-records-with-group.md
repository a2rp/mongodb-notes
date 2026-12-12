# Chapter 013 - Summarize Documents with Group
## Summarize documents with $group

$group combines documents with the same group key and calculates values for each group. The group key is assigned to _id.

### Count and sum by category

~~~javascript
db.orders.aggregate([
  { $group: { _id: "$status", orderCount: { $sum: 1 }, revenue: { $sum: "$amount" } } },
  { $sort: { revenue: -1 } }
])
~~~

A group of all documents uses _id: null.

~~~javascript
db.orders.aggregate([
  {
    $group: {
      _id: null,
      orders: { $sum: 1 },
      averageAmount: { $avg: "$amount" },
      highestAmount: { $max: "$amount" }
    }
  }
])
~~~

### Group by multiple fields

~~~javascript
db.orders.aggregate([
  {
    $group: {
      _id: { status: "$status", year: "$year" },
      orderCount: { $sum: 1 }
    }
  }
])
~~~

Common accumulators include $sum, $avg, $min, $max, $push, and $addToSet. Use $addToSet when you need unique values in the result array.

### Exercises - solved

1. **What does _id mean in a $group stage?**  
   **Solution:** It is the expression that defines each group.
2. **How can you count documents per status?**  
   **Solution:** Group by $status and sum the constant 1.
3. **How do you get a single average over all input documents?**  
   **Solution:** Set _id to null and use $avg on the numeric field.

### Coding challenge - solved

**Challenge:** Calculate order count, total sales, and average order amount for each customer.

**Solution:**

~~~javascript
db.orders.aggregate([
  {
    $group: {
      _id: "$customerId",
      orderCount: { $sum: 1 },
      totalSales: { $sum: "$amount" },
      averageOrder: { $avg: "$amount" }
    }
  },
  { $sort: { totalSales: -1 } }
])
~~~

The result contains one summary per customer, ordered by total sales.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB aggregation](https://www.mongodb.com/docs/manual/aggregation/)
