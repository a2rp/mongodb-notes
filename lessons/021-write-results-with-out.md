# Chapter 021 - Save Pipeline Results with Out
## Save pipeline results with $out

$out is a terminal aggregation stage that writes the pipeline result into a collection. It replaces the destination collection's contents when that collection already exists. Treat the target as data that may be overwritten.

### Create a report collection

~~~javascript
db.orders.aggregate([
  { $match: { status: "paid" } },
  {
    $group: {
      _id: "$customerId",
      orderCount: { $sum: 1 },
      totalPaid: { $sum: "$amount" }
    }
  },
  { $sort: { totalPaid: -1 } },
  { $out: "paid_sales_report" }
])
~~~

After the pipeline completes, read the report from its destination:

~~~javascript
db.paid_sales_report.find().sort({ totalPaid: -1 })
~~~

$out must be the final stage. It stores the result as documents and does not modify the source orders collection.

### Safer workflow

Test the pipeline without $out first. Confirm the number and shape of results, then select a clearly named report collection. For append or merge behavior, study $merge rather than assuming $out adds to old data.

### Exercises - solved

1. **Can another stage follow $out?**  
   **Solution:** No. $out is a terminal stage.
2. **Does $out append to the destination collection?**  
   **Solution:** No. It replaces that collection's contents.
3. **Does $out change the source collection?**  
   **Solution:** No. It writes pipeline output to the specified destination.

### Coding challenge - solved

**Challenge:** Create a collection containing count and average amount for delivered orders.

**Solution:**

~~~javascript
db.orders.aggregate([
  { $match: { status: "delivered" } },
  {
    $group: {
      _id: null,
      orderCount: { $sum: 1 },
      averageAmount: { $avg: "$amount" }
    }
  },
  { $out: "delivered_order_summary" }
])
db.delivered_order_summary.find()
~~~

Test the pipeline without the final stage before using it on any valuable database.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
