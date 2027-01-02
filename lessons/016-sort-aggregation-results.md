# Chapter 016 - Sort Aggregation Results
## Sort aggregation results

The $sort stage orders documents at its position in the pipeline. Use 1 for ascending and -1 for descending order.

### One or several sort keys

~~~javascript
db.students.aggregate([
  { $sort: { age: 1, name: 1 } }
])
~~~

MongoDB sorts by age first and uses name to order equal ages.

~~~javascript
db.orders.aggregate([
  { $match: { status: "paid" } },
  { $sort: { createdAt: -1, _id: -1 } },
  { $limit: 20 }
])
~~~

Sorting before limiting is essential when the goal is a top-N result.

### Sort computed summaries

~~~javascript
db.orders.aggregate([
  { $group: { _id: "$customerId", total: { $sum: "$amount" } } },
  { $sort: { total: -1, _id: 1 } }
])
~~~

An aggregation sort can use fields produced by earlier stages. If sorting a large collection, a suitable index may reduce work for a compatible initial match and sort.

### Exercises - solved

1. **Sort age from youngest to oldest.**  
   **Solution:** Use { $sort: { age: 1 } }.
2. **Show newest records first.**  
   **Solution:** Sort the timestamp descending with -1.
3. **Why add _id as another sort field?**  
   **Solution:** It breaks ties to make the final order deterministic.

### Coding challenge - solved

**Challenge:** Show the ten newest paid orders, with consistent ordering for equal timestamps.

**Solution:**

~~~javascript
db.orders.aggregate([
  { $match: { status: "paid" } },
  { $sort: { createdAt: -1, _id: -1 } },
  { $limit: 10 }
])
~~~

The filter narrows the data, the sort defines newest order, and the limit selects ten.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB aggregation](https://www.mongodb.com/docs/manual/aggregation/)
