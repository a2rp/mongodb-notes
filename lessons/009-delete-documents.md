# Chapter 009 - Delete Matching Documents Carefully
## Delete matching documents carefully

Delete methods permanently remove matching documents. Use a narrow filter and inspect matches before deleting.

### Delete one or many

~~~javascript
db.students.deleteOne({ name: "Zoya" })
db.students.deleteMany({ status: "archived" })
~~~

deleteOne removes at most one matching document. If multiple documents match, which one is removed should not be treated as a selection guarantee. Use a unique key such as _id when a specific record is intended.

deleteMany removes every match. Do not pass an empty filter unless removing every document is explicitly intended.

### Preview first

~~~javascript
const filter = { status: "archived", graduationYear: { $lt: 2020 } };
db.students.find(filter);
db.students.countDocuments(filter);
~~~

After reviewing the result and count, the same filter can be used in deleteMany.

### Remove all documents but retain collection

~~~javascript
db.students.deleteMany({})
~~~

This removes all documents while leaving the collection itself. Dropping a collection is a different operation and also removes its indexes and collection configuration.

### Exercises - solved

1. **What is dangerous about deleteMany with an empty filter?**  
   **Solution:** The empty filter matches all documents in the collection.
2. **How do you remove one specific record reliably?**  
   **Solution:** Filter by its unique _id.
3. **Does deleteMany remove the collection definition?**  
   **Solution:** No. It removes matching documents but leaves the collection.

### Coding challenge - solved

**Challenge:** Preview and then remove only inactive students from the web track.

**Solution:**

~~~javascript
const filter = { active: false, track: "web" };
db.students.find(filter);
db.students.countDocuments(filter);
// After confirming the preview:
db.students.deleteMany(filter);
~~~

Do not run the deletion until the preview is correct.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
