# Chapter 020 - Join Collections with Lookup
## Join collections with $lookup

$lookup combines documents from another collection in the same database. It adds an array containing matching foreign documents.

### Equality join

Suppose orders contain customerId and customers contain _id:

~~~javascript
db.orders.aggregate([
  {
    $lookup: {
      from: "customers",
      localField: "customerId",
      foreignField: "_id",
      as: "customer"
    }
  }
])
~~~

The customer result is an array because a lookup can match more than one record. If you expect at most one match, $unwind can turn the single-item array into an object.

### Filter and shape joined output

~~~javascript
db.orders.aggregate([
  { $match: { status: "paid" } },
  {
    $lookup: {
      from: "customers",
      localField: "customerId",
      foreignField: "_id",
      as: "customer"
    }
  },
  { $unwind: "$customer" },
  { $project: { _id: 0, orderId: 1, amount: 1, customerName: "$customer.name" } }
])
~~~

The foreignField should usually be indexed for efficient matching. Keep the returned joined documents small and consider whether embedding would better fit the access pattern.

### Exercises - solved

1. **What type of value does a basic $lookup add?**  
   **Solution:** An array field containing matching foreign documents.
2. **Why might $unwind follow a lookup?**  
   **Solution:** To turn each element of the joined array into an individual pipeline document.
3. **Can this basic form join collections in different databases?**  
   **Solution:** No. The from collection is in the same database.

### Coding challenge - solved

**Challenge:** Join each order to its customer, then show customer name and order amount for delivered orders.

**Solution:**

~~~javascript
db.orders.aggregate([
  { $match: { status: "delivered" } },
  {
    $lookup: {
      from: "customers",
      localField: "customerId",
      foreignField: "_id",
      as: "customer"
    }
  },
  { $unwind: "$customer" },
  { $project: { _id: 0, customerName: "$customer.name", amount: 1 } }
])
~~~

The final projection exposes only the fields needed by the report.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
