# Chapter 042 - Use Bulk Writes and Retry Safely
## Use bulk writes and retry safely

Bulk writes combine multiple insert, update, replace, or delete operations into one request. They can reduce network overhead when processing many independent records. They do not automatically make every operation one all-or-nothing transaction.

### Use `bulkWrite` for batches

~~~javascript
db.inventory.bulkWrite([
  {
    updateOne: {
      filter: { sku: "PEN-10" },
      update: { $inc: { quantity: 5 } },
      upsert: true
    }
  },
  {
    updateOne: {
      filter: { sku: "BOOK-22" },
      update: { $set: { category: "books" } },
      upsert: true
    }
  },
  {
    insertOne: {
      document: { sku: "MUG-04", quantity: 12, category: "gifts" }
    }
  }
], { ordered: true })
~~~

With ordered execution, operations run in order and execution stops after an error. With unordered execution, MongoDB can continue processing other operations after an individual failure. The result reports counts and errors, so inspect it and handle partial success deliberately.

### Choose a batch size

Do not build an unbounded batch in application memory. Use bounded batches, record progress, and make it possible to resume safely. Batch size should account for document size, network limits, latency, and operational load.

### Make retries safe with stable identifiers

Networks can fail after the server applied a write but before the client received its response. A retry can then duplicate the operation unless the action is idempotent or guarded by a unique key.

For event ingestion, use a stable event identifier and a unique index:

~~~javascript
db.events.createIndex({ eventId: 1 }, { unique: true })

db.events.updateOne(
  { eventId: "evt-2026-0081" },
  {
    $setOnInsert: {
      eventId: "evt-2026-0081",
      eventType: "lesson-finished",
      studentId: 501,
      receivedAt: new Date()
    }
  },
  { upsert: true }
)
~~~

Repeated requests with the same event ID do not create another event document. A unique index is still important because concurrent requests can race.

### Distinguish failure types

- A validation or duplicate-key error usually requires correcting the input or recognizing an already-recorded operation.
- A network timeout can leave the result uncertain. Check by stable operation identifier before repeating a non-idempotent action.
- A transaction failure should follow the transaction retry rules for that error class.
- A bulk operation can partially succeed depending on ordering and error type. Inspect write errors and counts before resuming.

Avoid broad catch blocks that report success after a partial failure. Log a safe operation identifier and error category, but never log passwords, full connection strings, or sensitive document contents.

### Use upserts intentionally

An upsert inserts a document when the filter does not match. Use a stable, unique filter that represents the record's identity:

~~~javascript
db.profiles.updateOne(
  { userId: 501 },
  { $set: { displayName: "Noor" }, $setOnInsert: { createdAt: new Date() } },
  { upsert: true }
)
~~~

An overly broad or unstable filter can create duplicates or update the wrong document. Add a unique index where the identity must be enforced.

### Exercises - solved

1. **Does a bulk write always run as one transaction?**  
   **Solution:** No. Bulk execution combines operations, but partial success can occur. Use a transaction when multi-document all-or-nothing behavior is required.

2. **When does an ordered bulk write stop?**  
   **Solution:** It stops after an operation fails, while earlier operations may already have succeeded.

3. **Why use a stable event ID with a unique index?**  
   **Solution:** It prevents retries or concurrent submissions from creating duplicate event records.

4. **What should an application do after an ambiguous network timeout?**  
   **Solution:** Check whether the operation with its stable identifier already took effect before retrying a non-idempotent action.

5. **Why are unbounded batches risky?**  
   **Solution:** They can consume excessive application memory, exceed request limits, and create large bursts of database work.

### Coding challenge - solved

**Challenge:** Import a list of products where `sku` identifies a product. Re-running the import must update existing records rather than create duplicates. Use bounded operations and a unique index.

**Solution:**

~~~javascript
db.products.createIndex({ sku: 1 }, { unique: true })

const products = [
  { sku: "P-101", name: "Pencil", price: 1.25 },
  { sku: "P-102", name: "Notebook", price: 4.50 }
]

const operations = products.map(product => ({
  updateOne: {
    filter: { sku: product.sku },
    update: { $set: product, $setOnInsert: { createdAt: new Date() } },
    upsert: true
  }
}))

const result = db.products.bulkWrite(operations, { ordered: false })
printjson({ matched: result.matchedCount, modified: result.modifiedCount, upserted: result.upsertedCount })
~~~

The SKU filter plus unique index gives each product a stable identity. For a very large import, divide `operations` into bounded slices, inspect each result, and record progress so the import can safely resume.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB write operations](https://www.mongodb.com/docs/manual/crud/); [Transactions](https://www.mongodb.com/docs/manual/core/transactions/)
