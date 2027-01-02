# Chapter 029 - Practice with Solved MongoDB Exercises
## Practice with solved MongoDB exercises

Use a disposable school database. Insert the sample data before attempting the tasks:

~~~javascript
db.students.insertMany([
  { name: "Mira", age: 20, track: "data", active: true, score: 88 },
  { name: "Dev", age: 17, track: "web", active: true, score: 72 },
  { name: "Noor", age: 22, track: "data", active: false, score: 91 },
  { name: "Asha", age: 19, track: "web", active: true, score: 65 }
])
~~~

### Exercises - solved

1. **Find active web learners.**  
   **Solution:** db.students.find({ active: true, track: "web" }).
2. **Return names of learners scoring 70 or more.**  
   **Solution:** db.students.find({ score: { $gte: 70 } }, { _id: 0, name: 1 }).
3. **Increase Mira's score by five.**  
   **Solution:** db.students.updateOne({ name: "Mira" }, { $inc: { score: 5 } }).
4. **Add a skill without duplicates.**  
   **Solution:** db.students.updateOne({ name: "Mira" }, { $addToSet: { skills: "MongoDB" } }).
5. **Count learners per track.**  
   **Solution:** db.students.aggregate([{ $group: { _id: "$track", count: { $sum: 1 } } }]).
6. **Remove only one test record by identifier.**  
   **Solution:** First inspect the document and its _id, then call deleteOne({ _id: inspectedId }).

### Coding challenge - solved

**Challenge:** Report average score and learner count by track, highest average first.

**Solution:**

~~~javascript
db.students.aggregate([
  {
    $group: {
      _id: "$track",
      learners: { $sum: 1 },
      averageScore: { $avg: "$score" }
    }
  },
  { $sort: { averageScore: -1, _id: 1 } },
  { $project: { _id: 0, track: "$_id", learners: 1, averageScore: 1 } }
])
~~~

The answer groups once per track, calculates two measures, orders the summaries, and returns readable names.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
