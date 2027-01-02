# Chapter 028 - Review MongoDB with a Solved Exam
## Review MongoDB with a solved exam

Answer each question before reading its solution. The tasks use the school database and emphasize safe choices.

### Exercises and questions - solved

1. **What are the main parts of the MongoDB document hierarchy?**  
   **Solution:** Deployment, database, collection, and document. A document contains fields and values.
2. **How do you find a student with age at least 18?**  
   **Solution:** db.students.find({ age: { $gte: 18 } }).
3. **What is the difference between $set and replacing a document?**  
   **Solution:** $set changes selected fields and preserves others. Replacement removes fields not included in the replacement.
4. **How can you preview records before deleting?**  
   **Solution:** Use find(filter) and countDocuments(filter), inspect the matches, then run the deletion only if intended.
5. **What does $group use as its group key?**  
   **Solution:** Its _id expression.
6. **Why should $match often be early in a pipeline?**  
   **Solution:** It reduces the input processed by later stages and may use an index.
7. **What does $lookup produce?**  
   **Solution:** A new array field containing matching documents from another collection in the same database.
8. **What is an index tradeoff?**  
   **Solution:** It can speed supported reads but costs storage and makes writes do more work.
9. **What should happen if an application credential is exposed?**  
   **Solution:** Revoke or rotate it immediately, investigate, then clean the exposed history and artifacts.
10. **Can an application rely on the former hosted HTTP Data API?**  
    **Solution:** No. It has reached end of life and is unavailable.
11. **Where should a Node application's database URI live?**  
    **Solution:** In protected server configuration such as an environment variable, never in browser code or a committed file.
12. **What is a safe deployment pattern?**  
    **Solution:** A trusted application server authenticates and authorizes requests, then uses a least-privilege driver account.

### Coding challenge - solved

**Challenge:** Produce a top-five course report with enrollment totals, but only for active enrollments.

**Solution:**

~~~javascript
db.enrollments.aggregate([
  { $match: { status: "active" } },
  { $group: { _id: "$courseCode", learners: { $sum: 1 } } },
  { $sort: { learners: -1, _id: 1 } },
  { $limit: 5 },
  { $project: { _id: 0, courseCode: "$_id", learners: 1 } }
])
~~~

The pipeline filters first, groups by course, sorts deterministically, limits results, and gives the key a readable output name.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
