# Chapter 014 - Limit Aggregation Results
## Limit aggregation results

The $limit stage keeps only the first N documents reaching that point in a pipeline. It does not choose the most important records unless a sort comes first.

### Sort then limit

~~~javascript
db.products.aggregate([
  { $sort: { rating: -1, _id: 1 } },
  { $limit: 5 }
])
~~~

The unique _id tie-breaker makes the ordering deterministic when two ratings match.

### Limit after a filter or summary

~~~javascript
db.orders.aggregate([
  { $match: { status: "paid" } },
  { $group: { _id: "$customerId", total: { $sum: "$amount" } } },
  { $sort: { total: -1, _id: 1 } },
  { $limit: 10 }
])
~~~

The position changes meaning. A limit before a group summarizes only a subset; a limit after a group selects from the completed summaries.

### Exercises - solved

1. **Does $limit(5) guarantee the top five scores?**  
   **Solution:** No. Sort by score first, then limit.
2. **Why include a tie-break field in the sort?**  
   **Solution:** It gives consistent ordering when the main sort values are equal.
3. **What does a limit before $group do?**  
   **Solution:** It restricts the input documents being grouped and can change the totals.

### Coding challenge - solved

**Challenge:** Return the five highest paid customers by sales total.

**Solution:**

~~~javascript
db.orders.aggregate([
  { $group: { _id: "$customerId", total: { $sum: "$amount" } } },
  { $sort: { total: -1, _id: 1 } },
  { $limit: 5 }
])
~~~

The group creates per-customer totals before sorting and limiting.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB aggregation](https://www.mongodb.com/docs/manual/aggregation/)
