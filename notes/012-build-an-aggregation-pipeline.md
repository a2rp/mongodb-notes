# Chapter 012 - Build an Aggregation Pipeline
## Build an aggregation pipeline

An aggregation pipeline passes documents through ordered stages. Each stage filters, reshapes, groups, sorts, or writes the current results.

### A simple pipeline

~~~javascript
db.orders.aggregate([
  { $match: { status: "paid" } },
  { $project: { _id: 0, customer: 1, total: 1 } },
  { $sort: { total: -1 } }
])
~~~

The output of one stage becomes the input of the next. Stage order matters: filtering early reduces later work, while projecting too early can remove a field a later stage needs.

### Computed output

~~~javascript
db.orders.aggregate([
  {
    $project: {
      _id: 0,
      customer: 1,
      total: 1,
      tax: { $multiply: ["$total", 0.08] }
    }
  }
])
~~~

In an aggregation expression, a field path is written as a string beginning with a dollar sign. That is different from a literal string value.

### When to use aggregation

Use find for straightforward document retrieval. Use aggregation when the result needs several processing steps, summaries, joins, or computed fields. Aggregation does not change source documents unless a terminal output stage such as $out or $merge is used.

### Exercises - solved

1. **What is a pipeline stage?**  
   **Solution:** One operation that transforms or filters the current stream of documents.
2. **Why place a selective $match early?**  
   **Solution:** It reduces the number of documents processed by later stages.
3. **Does a normal aggregate call update the source documents?**  
   **Solution:** No. It returns transformed results unless an output stage is included.

### Coding challenge - solved

**Challenge:** From paid orders, return customer and amount, sorted from largest amount to smallest.

**Solution:**

~~~javascript
db.orders.aggregate([
  { $match: { status: "paid" } },
  { $project: { _id: 0, customer: 1, amount: 1 } },
  { $sort: { amount: -1 } }
])
~~~

The pipeline first filters, then chooses fields, then orders the output.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB aggregation](https://www.mongodb.com/docs/manual/aggregation/)
