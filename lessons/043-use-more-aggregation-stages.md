# Chapter 043 - Shape and Branch Aggregation Pipelines
## Shape and branch aggregation pipelines

Aggregation pipelines can filter, reshape, expand, group, and combine documents. The existing chapters cover the basic pipeline, `$match`, `$project`, `$group`, `$sort`, `$limit`, `$lookup`, and `$out`. This chapter adds stages for arrays, document roots, multiple report branches, buckets, and controlled updates to a results collection.

### Expand array values with `$unwind`

`$unwind` emits one pipeline document for each element in an array. A course may have an array of tags:

~~~javascript
db.courses.aggregate([
  { $unwind: "$tags" },
  { $group: { _id: "$tags", courseCount: { $sum: 1 } } },
  { $sort: { courseCount: -1, _id: 1 } }
])
~~~

An input course with three tags contributes three pipeline documents. By default, a missing, null, or empty array does not produce a normal output document. Use `preserveNullAndEmptyArrays` when those parent records should remain:

~~~javascript
db.courses.aggregate([
  {
    $unwind: {
      path: "$tags",
      preserveNullAndEmptyArrays: true
    }
  }
])
~~~

### Replace the document root

`$replaceRoot` promotes an embedded document to the top level. If each event contains a `payload` object, promote that object:

~~~javascript
db.events.aggregate([
  { $match: { "payload.kind": "lesson" } },
  { $replaceRoot: { newRoot: "$payload" } },
  { $project: { kind: 1, lessonId: 1, durationSeconds: 1 } }
])
~~~

The selected new root must resolve to a document. Use `$mergeObjects` with a default object if some records may have a missing embedded value.

### Remove fields with `$unset`

`$unset` removes one or more fields from pipeline output:

~~~javascript
db.students.aggregate([
  { $match: { active: true } },
  { $unset: ["internalNotes", "temporaryToken"] }
])
~~~

This reshapes the pipeline result. It does not change the stored source documents unless a terminal write stage is used.

### Create multiple report branches with `$facet`

`$facet` runs multiple sub-pipelines over the same input and returns each branch as an array field. For example, return a page of products and a count of all matching products together:

~~~javascript
db.products.aggregate([
  { $match: { status: "published" } },
  {
    $facet: {
      items: [
        { $sort: { createdAt: -1, _id: -1 } },
        { $limit: 10 },
        { $project: { name: 1, price: 1, createdAt: 1 } }
      ],
      totals: [
        { $count: "matchingProducts" }
      ]
    }
  }
])
~~~

Each branch receives the documents that reached `$facet`. Keep input selective and branch results bounded. `$facet` has memory and output size limits, so it is not a substitute for an unbounded report store.

### Group numeric values into buckets

`$bucket` assigns values into explicit ranges and summarizes each group:

~~~javascript
db.students.aggregate([
  {
    $bucket: {
      groupBy: "$score",
      boundaries: [0, 50, 70, 85, 101],
      default: "outside-defined-ranges",
      output: {
        studentCount: { $sum: 1 },
        averageScore: { $avg: "$score" }
      }
    }
  }
])
~~~

The boundaries define lower-inclusive buckets and an upper boundary that is not included in the last range. The `default` bucket handles values outside the ranges. Choose boundaries that match the data's valid range.

### Write aggregate results with `$merge`

`$merge` writes pipeline output to a collection and can insert or update matching result documents. Create a unique identity for the report row and choose the merge behavior deliberately:

~~~javascript
db.courseReports.createIndex({ _id: 1 }, { unique: true })

db.enrollments.aggregate([
  { $match: { status: "active" } },
  {
    $group: {
      _id: "$courseId",
      activeEnrollments: { $sum: 1 }
    }
  },
  {
    $merge: {
      into: "courseReports",
      on: "_id",
      whenMatched: "replace",
      whenNotMatched: "insert"
    }
  }
])
~~~

`$merge` changes the target collection. Test the aggregation before writing, verify the `on` fields and unique index, and understand what happens to old report rows that no longer appear in the new results. `$merge` does not automatically delete stale target records.

### Exercises - solved

1. **What does `$unwind` do to an array with four elements?**  
   **Solution:** It produces four pipeline documents, one for each array element.

2. **Does `$unset` in a normal pipeline delete fields from stored documents?**  
   **Solution:** No. It reshapes pipeline results unless a write stage persists results.

3. **What shape does `$facet` return for each branch?**  
   **Solution:** Each branch becomes an array field in the single output document.

4. **What happens to values outside `$bucket` boundaries?**  
   **Solution:** They are placed in the configured `default` bucket, or handled according to the stage's configured behavior.

5. **Will `$merge` remove old target records missing from the new output?**  
   **Solution:** No. Stale rows require a separate cleanup strategy if they should be removed.

### Coding challenge - solved

**Challenge:** For published products, return one result containing the 5 most recently updated items and a count of all published products. Exclude internal notes from the returned item fields.

**Solution:**

~~~javascript
db.products.aggregate([
  { $match: { status: "published" } },
  {
    $facet: {
      recentItems: [
        { $sort: { updatedAt: -1, _id: -1 } },
        { $limit: 5 },
        { $unset: "internalNotes" },
        { $project: { name: 1, price: 1, updatedAt: 1 } }
      ],
      total: [
        { $count: "publishedProducts" }
      ]
    }
  }
])
~~~

The shared `$match` limits input to published products. The item branch sorts, limits, and shapes the page, while the total branch counts every matching product.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB aggregation](https://www.mongodb.com/docs/manual/aggregation/)
