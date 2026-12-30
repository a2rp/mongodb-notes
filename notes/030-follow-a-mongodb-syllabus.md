# Chapter 030 - Follow a Structured MongoDB Syllabus
## Follow a structured MongoDB syllabus

This syllabus moves from basic document work to production-aware application design. Complete the stages in order and keep a working example database throughout.

| Stage | Skills to demonstrate |
| --- | --- |
| Document foundations | Explain BSON values, documents, collections, and databases |
| Shell and CRUD | Create data, query filters, update safely, and delete deliberately |
| Query operators | Combine comparison, logical, array, and field-existence filters |
| Aggregation | Filter, project, compute, sort, limit, group, count, join, and write reports |
| Data quality | Design indexes and schema validation rules |
| Application access | Connect with a driver, protect credentials, and expose authorized routes |
| Reporting and review | Build a dashboard plan, solve exercises, and explain tradeoffs |

### Evidence of mastery

For each stage, save a small example, explain the query in plain language, and test both matching and nonmatching cases. For write operations, show the filter preview and the result counts. For indexes, explain which query the index supports and its write cost.

### Exercises - solved

1. **What comes after basic CRUD in this path?**  
   **Solution:** Query operators, then aggregation.
2. **How can a learner show an index is useful?**  
   **Solution:** Relate it to a real filter or sort and inspect the query execution plan.
3. **What should an application-access lesson demonstrate?**  
   **Solution:** A driver connection, server-side credentials, input validation, and authorization.

### Coding challenge - solved

**Challenge:** Define a capstone that proves the syllabus skills.

**Solution:** Build a course enrollment database with validated course and enrollment documents, unique course codes, a useful index on enrollment filters, CRUD operations through a server-side Node driver, and an aggregation report of active learners by course. Include tests for invalid data and verify that public routes return only authorized fields.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
