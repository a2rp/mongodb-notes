# Chapter 034 - Design and Maintain Indexes
## Design and maintain indexes

An index is an ordered data structure that helps MongoDB find documents without scanning every record. Indexes can improve reads, sorting, and uniqueness checks. They also use storage and add work to inserts, updates, and deletes, so create indexes for real query patterns.

### Review existing indexes

Every collection has an index on `_id`. List a collection's indexes before adding more:

~~~javascript
db.students.getIndexes()
~~~

An index on one field can support equality filters, ranges, and sorts on that field:

~~~javascript
db.students.createIndex({ email: 1 })
~~~

Use `1` for ascending order and `-1` for descending order. For an equality lookup, direction often does not matter. Direction is important when an index must support a particular sort, especially across multiple fields.

### Order compound index keys around query patterns

A compound index stores multiple keys in the declared order. Its leftmost prefix matters. An index on `{ studentId: 1, status: 1, enrolledAt: -1 }` can support queries on `studentId`, on `studentId` plus `status`, and on all three fields. It generally cannot efficiently support a query using only `status` because that skips the first key.

~~~javascript
db.enrollments.createIndex({ studentId: 1, status: 1, enrolledAt: -1 })

db.enrollments.find({ studentId: 101, status: "active" })
  .sort({ enrolledAt: -1 })
~~~

A practical first design often puts exact-match fields before range and sort fields, but verify the actual query shape and plan. An index is not automatically useful just because its fields appear somewhere in a filter.

### Enforce uniqueness

A unique index prevents two documents from having the same indexed key. A compound unique index can enforce uniqueness for a pair:

~~~javascript
db.enrollments.createIndex(
  { studentId: 1, courseId: 1 },
  { unique: true }
)
~~~

Before creating a unique index on existing data, find and resolve duplicates. Otherwise the index build can fail. Also decide how missing or null values should behave for the particular index pattern before applying uniqueness to optional fields.

### Use partial indexes for selected documents

A partial index stores entries only for documents that match a filter expression. This can reduce index size when queries repeatedly target a subset, such as active enrollments:

~~~javascript
db.enrollments.createIndex(
  { studentId: 1, enrolledAt: -1 },
  { partialFilterExpression: { status: "active" } }
)
~~~

Queries need to include conditions that make their results a subset of the partial filter for MongoDB to safely use that index. Confirm index use with an explain plan.

### Index fields inside arrays

An index on an array field is a multikey index. MongoDB creates index entries for array values so that a query can match an element:

~~~javascript
db.courses.createIndex({ tags: 1 })
db.courses.find({ tags: "beginner" })
~~~

Multikey indexes have design restrictions, especially when a compound index would include multiple array fields from the same document. Keep arrays bounded and validate the exact query plan for array filters.

### Use TTL indexes for expiring records

A TTL index can automatically remove documents after a date field reaches an expiration time. For example, temporary sessions may expire 30 days after `createdAt`:

~~~javascript
db.sessions.createIndex(
  { createdAt: 1 },
  { expireAfterSeconds: 60 * 60 * 24 * 30 }
)
~~~

TTL deletion is performed asynchronously, so a document can remain for a while after its expiration time. Do not use TTL as an exact timer or as a replacement for business logic that must run at a precise moment. The indexed field must contain a date value.

### Text indexes and regular indexes solve different problems

A basic text index supports token-based text search over selected fields:

~~~javascript
db.courses.createIndex({ title: "text", description: "text" })
db.courses.find({ $text: { $search: "database basics" } })
~~~

Text search is not the same as arbitrary substring matching. A text index has specific tokenization and language behavior. Use the index type that matches the application's search needs, and learn the limits before designing around it.

### Remove an index carefully

Inspect index names first, then drop an obsolete index by its name:

~~~javascript
db.students.getIndexes()
db.students.dropIndex("email_1")
~~~

Do not remove the `_id` index. In production, review query usage and expected effects before removing an index used by an important workload.

### Index design checklist

1. Identify the actual filter and sort shape from application queries.
2. Check whether the collection already has an index that can support it.
3. Consider equality, range, and sort fields and the order of compound keys.
4. Consider whether uniqueness, a partial condition, array values, or expiration is required.
5. Compare explain output before and after the index on representative data.
6. Account for added storage and write maintenance.
7. Revisit indexes as query patterns and data volume change.

### Exercises - solved

1. **Can `{ studentId: 1, status: 1 }` efficiently support a query filtering only on `status`?**  
   **Solution:** Usually not as an efficient prefix lookup because the query omits the leading `studentId` key.

2. **What does a unique compound index on `studentId` and `courseId` enforce?**  
   **Solution:** It prevents duplicate documents with the same pair of values, while allowing a student or course to appear in other pairs.

3. **Does a TTL index remove a record at the exact second it expires?**  
   **Solution:** No. Expiration cleanup is asynchronous, so deletion may happen after the expiration instant.

4. **Why does adding every possible index cause harm?**  
   **Solution:** Each index consumes storage and must be updated as documents change, increasing write work and maintenance cost.

5. **What kind of index can support matching a value inside an array field?**  
   **Solution:** A multikey index, created by indexing the array field.

### Coding challenge - solved

**Challenge:** Prevent duplicate product SKUs, speed up queries for published products in a category sorted by newest first, and expire login sessions 14 days after creation.

**Solution:**

~~~javascript
db.products.createIndex({ sku: 1 }, { unique: true })

db.products.createIndex(
  { category: 1, publishedAt: -1 },
  { partialFilterExpression: { status: "published" } }
)

db.sessions.createIndex(
  { createdAt: 1 },
  { expireAfterSeconds: 60 * 60 * 24 * 14 }
)

db.products.find({ category: "books", status: "published" })
  .sort({ publishedAt: -1 })
~~~

The unique SKU index protects data integrity. The partial index focuses on published products and supports the category plus newest-first query. The TTL index eventually removes old sessions; application behavior must not depend on exact-second deletion.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB indexes](https://www.mongodb.com/docs/manual/indexes/); [Explain results](https://www.mongodb.com/docs/manual/reference/explain-results/)
