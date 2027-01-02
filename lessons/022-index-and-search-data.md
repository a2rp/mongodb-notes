# Chapter 022 - Index and Search Data
## Index and search data

An index stores an ordered structure that helps MongoDB find matching documents without scanning every document. Indexes improve selected reads but consume storage and add work to inserts and updates.

### Create and inspect indexes

~~~javascript
db.students.createIndex({ email: 1 }, { unique: true })
db.students.createIndex({ track: 1, age: -1 })
db.students.getIndexes()
db.students.find({ track: "data" }).explain("executionStats")
~~~

A compound index follows its field order. A query that filters on the leftmost index fields can often use it; choose keys based on real filters and sorts, then inspect the query plan.

### Text search

A text index supports basic language-aware text matching over selected string fields:

~~~javascript
db.articles.createIndex({ title: "text", body: "text" })
db.articles.find(
  { $text: { $search: "document database" } },
  { score: { $meta: "textScore" }, title: 1 }
).sort({ score: { $meta: "textScore" } })
~~~

Text indexes have different capabilities and limits from ordinary equality indexes. A collection generally has one text index definition. Search for exact phrase or language behavior only when you understand how text tokenization works. A hosted search service is a separate feature with its own index configuration.

### Index review

~~~javascript
db.students.dropIndex({ track: 1, age: -1 })
~~~

Remove an index only after checking workload impact. The unique index on email also prevents duplicate values, so it enforces a rule as well as helping lookup.

### Exercises - solved

1. **What is the main cost of adding many indexes?**  
   **Solution:** More storage and slower writes because each affected index must be maintained.
2. **Why does field order matter in a compound index?**  
   **Solution:** Prefix fields determine which filters and sort patterns can use the index efficiently.
3. **What does a unique index do?**  
   **Solution:** It rejects duplicate indexed values, enforcing uniqueness.

### Coding challenge - solved

**Challenge:** Add a unique index to student email and inspect the query plan for an email lookup.

**Solution:**

~~~javascript
db.students.createIndex({ email: 1 }, { unique: true })
db.students.find({ email: "mira@example.invalid" }).explain("executionStats")
~~~

The invalid example domain is reserved for learning and is not a real address.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB indexes](https://www.mongodb.com/docs/manual/indexes/); [Explain results](https://www.mongodb.com/docs/manual/reference/explain-results/)
