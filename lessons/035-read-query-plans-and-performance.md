# Chapter 035 - Read Query Plans and Improve Performance
## Read query plans and improve performance

A query can return correct results and still do unnecessary work. MongoDB builds a query plan for reads and aggregation pipelines. Explain output helps you inspect the chosen plan and measure work, such as documents examined and index keys examined.

### Begin with a representative query

Suppose a collection contains enrollments and the application lists active enrollments for one student, newest first:

~~~javascript
db.enrollments.find({ studentId: 101, status: "active" })
  .sort({ enrolledAt: -1 })
  .limit(20)
~~~

Test the real filter, sort, and limit together. An explain result for a different query shape may not tell you whether this operation is efficient.

### Inspect execution statistics

Use `explain("executionStats")` to see the winning plan and actual execution counts:

~~~javascript
db.enrollments.find({ studentId: 101, status: "active" })
  .sort({ enrolledAt: -1 })
  .limit(20)
  .explain("executionStats")
~~~

Useful values include:

- `nReturned`: how many records the operation returned.
- `totalDocsExamined`: how many documents the plan inspected.
- `totalKeysExamined`: how many index entries the plan inspected.
- Plan stages such as `COLLSCAN`, `IXSCAN`, or a sort stage.

A collection scan (`COLLSCAN`) reads documents to find matches. An index scan (`IXSCAN`) walks index entries. A collection scan is not always bad: for a small collection or a query returning most records, scanning can be reasonable. Compare the amount of work with the result size and expected workload.

### Compare before and after an index

Run the query plan before adding an index, then create an index that matches the filter and sort:

~~~javascript
db.enrollments.createIndex({ studentId: 1, status: 1, enrolledAt: -1 })

db.enrollments.find({ studentId: 101, status: "active" })
  .sort({ enrolledAt: -1 })
  .limit(20)
  .explain("executionStats")
~~~

Compare documents and keys examined, returned documents, and whether an in-memory sort is required. Use enough representative data to make the comparison meaningful. A tiny sample can hide problems that appear as a collection grows.

### Read the ratio with context

If the query returns 20 documents but examines 100,000 documents, the filter or index may need attention. If it returns 90,000 of 100,000 documents, examining many records may be appropriate because most records match.

No single ratio is a universal pass/fail rule. Also consider latency, document size, data distribution, cache state, concurrent load, and how often the query runs. Use production monitoring and realistic tests for important workloads.

### Reduce unnecessary work

Project only the fields the caller needs:

~~~javascript
db.enrollments.find(
  { studentId: 101, status: "active" },
  { _id: 0, courseId: 1, enrolledAt: 1 }
).sort({ enrolledAt: -1 }).limit(20)
~~~

Keep filters selective, return bounded result sets, and avoid doing the same join or aggregation repeatedly if a suitable summary or different data model would be simpler. Check that a `$lookup` has appropriate indexes on the joined keys. Avoid creating a large number of indexes without measuring their read benefit and write cost.

### Diagnose slow aggregations

Place selective `$match` stages early when that preserves the intended result. An early match can reduce the documents that later stages process:

~~~javascript
db.enrollments.aggregate([
  { $match: { status: "active", enrolledAt: { $gte: ISODate("2026-01-01T00:00:00Z") } } },
  { $group: { _id: "$courseId", activeCount: { $sum: 1 } } },
  { $sort: { activeCount: -1 } },
  { $limit: 10 }
]).explain("executionStats")
~~~

Explain output for aggregation includes planning and execution information for the pipeline. Inspect the whole operation, not just one stage. Stage movement and plan details can vary with the pipeline and server version.

### A repeatable tuning process

1. Capture the exact slow query or pipeline and its parameters.
2. Record expected result size, current latency, and relevant data volume.
3. Run explain with execution statistics on representative data.
4. Identify broad scans, unnecessary sorts, large examined counts, or expensive joins.
5. Change one thing, such as a compound index, projection, or filter order.
6. Measure again with the same query shape and dataset.
7. Check write overhead and storage cost before keeping the index.

Explain plans are diagnostic evidence, not a promise that every run will have identical timing. Avoid relying on hard-coded stage tree positions because plan shapes can differ.

### Exercises - solved

1. **What does `COLLSCAN` indicate?**  
   **Solution:** The plan scans collection documents to locate results rather than using an index scan for that access path.

2. **A query returns 500 documents and examines 510 documents. Is that automatically a problem?**  
   **Solution:** No. It may be efficient when most examined records are returned. Compare with the query's workload and latency needs.

3. **A query returns 5 records but examines 200,000. What should you investigate first?**  
   **Solution:** Inspect the filter and plan, then consider a selective index that matches the filter and sort.

4. **Why compare the exact sort and limit along with the filter?**  
   **Solution:** They affect whether the index can provide the requested order and avoid extra work.

5. **Does `IXSCAN` alone prove that a query is fast?**  
   **Solution:** No. The index scan could still examine many keys or documents, and the full workload context matters.

### Coding challenge - solved

**Challenge:** The application returns 15 newest active lessons for a student. Write the query, inspect its plan, add a suitable index, and inspect the plan again.

**Solution:**

~~~javascript
const filter = { studentId: 501, status: "active" }

db.lessons.find(filter, {
  _id: 0,
  title: 1,
  courseId: 1,
  updatedAt: 1
})
  .sort({ updatedAt: -1 })
  .limit(15)
  .explain("executionStats")

db.lessons.createIndex({ studentId: 1, status: 1, updatedAt: -1 })

db.lessons.find(filter, {
  _id: 0,
  title: 1,
  courseId: 1,
  updatedAt: 1
})
  .sort({ updatedAt: -1 })
  .limit(15)
  .explain("executionStats")
~~~

Compare both outputs on realistic sample data. Confirm whether the index supports the filter and sort, then review the examined counts and write overhead before keeping it.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB indexes](https://www.mongodb.com/docs/manual/indexes/); [Explain results](https://www.mongodb.com/docs/manual/reference/explain-results/)
