# Chapter 011 - Change Fields with Update Operators
## Change fields with update operators

Update operators change selected parts of a document. They help preserve unrelated fields and make intent explicit.

### Set and remove values

~~~javascript
db.students.updateOne(
  { name: "Mira" },
  { $set: { track: "data", active: true } }
)
db.students.updateOne(
  { name: "Dev" },
  { $unset: { temporaryNote: "" } }
)
~~~

$set creates or replaces the named field. $unset removes it.

### Numbers and arrays

~~~javascript
db.students.updateOne({ name: "Mira" }, { $inc: { points: 5 } })
db.students.updateOne({ name: "Mira" }, { $mul: { points: 2 } })
db.students.updateOne({ name: "Mira" }, { $addToSet: { skills: "MongoDB" } })
db.students.updateOne({ name: "Mira" }, { $push: { notes: "Finished lesson 1" } })
db.students.updateOne({ name: "Mira" }, { $pull: { skills: "outdated" } })
~~~

$addToSet avoids adding a duplicate value. $push appends even if the same value is already present. $pull removes matching array entries. $inc is safer than reading a number, adding in application code, and writing the whole value back.

### Rename and current date

~~~javascript
db.students.updateOne(
  { name: "Noor" },
  { $rename: { oldTrack: "track" }, $currentDate: { updatedAt: true } }
)
~~~

### Exercises - solved

1. **Add 3 to a points field.**  
   **Solution:** Use { $inc: { points: 3 } }.
2. **Add a skill only if it is not already present.**  
   **Solution:** Use $addToSet.
3. **Remove every array value equal to retired.**  
   **Solution:** Use { $pull: { skills: "retired" } }.

### Coding challenge - solved

**Challenge:** For the student named Mira, add 10 points, add MongoDB to skills only once, and mark the update time.

**Solution:**

~~~javascript
db.students.updateOne(
  { name: "Mira" },
  {
    $inc: { points: 10 },
    $addToSet: { skills: "MongoDB" },
    $currentDate: { updatedAt: true }
  }
)
~~~

Check matchedCount in the returned result to confirm the filter found a student.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
