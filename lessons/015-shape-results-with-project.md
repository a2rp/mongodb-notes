# Chapter 015 - Choose and Compute Fields with Project
## Choose and compute fields with $project

$project controls which fields continue in an aggregation pipeline and can compute new output fields.

### Include or exclude fields

~~~javascript
db.students.aggregate([
  { $project: { _id: 0, name: 1, track: 1 } }
])
~~~

An inclusion projection lists fields to keep. An exclusion projection lists fields to remove. Do not mix inclusion and exclusion in one projection except for excluding _id.

### Rename and compute

~~~javascript
db.orders.aggregate([
  {
    $project: {
      _id: 0,
      buyer: "$customerName",
      amount: 1,
      tax: { $multiply: ["$amount", 0.08] },
      labeledAmount: { $concat: ["$currency", " ", { $toString: "$amount" }] }
    }
  }
])
~~~

Computed expressions can combine field paths and operators. If a field is absent or has an unexpected type, test how the expression handles that data.

### Exercises - solved

1. **Return only name and track, excluding _id.**  
   **Solution:** Use { $project: { _id: 0, name: 1, track: 1 } }.
2. **How can output field buyer come from customerName?**  
   **Solution:** Assign buyer: "$customerName".
3. **Can an inclusion projection also exclude an arbitrary field?**  
   **Solution:** Generally no; the special exception is excluding _id.

### Coding challenge - solved

**Challenge:** For each order, return a readable amount and a computed 10 percent fee.

**Solution:**

~~~javascript
db.orders.aggregate([
  {
    $project: {
      _id: 0,
      orderId: 1,
      amount: 1,
      fee: { $multiply: ["$amount", 0.10] }
    }
  }
])
~~~

The original amount remains visible beside the computed fee.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
