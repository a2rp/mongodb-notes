# Chapter 032 - Design Document Data Models
## Design document data models

A MongoDB data model describes how an application stores related information in documents and collections. A good model starts from the questions the application must answer, then chooses document shapes that make those reads and writes clear and efficient.

This chapter uses a learning platform with students, courses, and enrollments. The same decisions apply to stores, blogs, booking systems, and other applications.

### Start with access patterns

Before creating collections, write down the common operations. For the learning platform, suppose the application must:

- Show a student's profile and current preferences.
- Show the courses a student is enrolled in.
- Show all students enrolled in a course.
- Update a course description without rewriting every enrollment.

The first and second operations often read student information together, so a student's small profile and preferences can live in one document. The many-to-many relationship between students and courses may be clearer in a separate `enrollments` collection.

### Embed related data when it is read together

Embedding stores related fields inside the parent document. It is useful when the child data is bounded, usually read with its parent, and updated as part of the same operation.

~~~javascript
db.students.insertOne({
  _id: 101,
  name: "Mira Shah",
  email: "mira@example.invalid",
  preferences: {
    language: "en",
    weeklyGoalHours: 5
  },
  addresses: [
    { label: "home", city: "Pune", country: "India" },
    { label: "work", city: "Pune", country: "India" }
  ]
})
~~~

One read returns the profile, preferences, and a small address list. A focused update can change a nested value without replacing the entire document:

~~~javascript
db.students.updateOne(
  { _id: 101 },
  { $set: { "preferences.weeklyGoalHours": 7 } }
)
~~~

Keep embedded arrays bounded. A few addresses or a fixed set of contact methods are predictable. A growing activity history or an unlimited list of messages can make the parent document grow without bound. Store that growing data separately and query it by its parent identifier.

### Reference data when it is shared or grows independently

A reference stores another document's identifier. Put the related records in their own collection when they are numerous, shared by many parents, independently updated, or commonly queried by themselves.

~~~javascript
db.courses.insertMany([
  { _id: "db101", title: "Database Basics", instructor: "Ravi" },
  { _id: "js201", title: "JavaScript Practice", instructor: "Anya" }
])

db.enrollments.insertMany([
  { studentId: 101, courseId: "db101", enrolledAt: ISODate("2026-01-10"), status: "active" },
  { studentId: 101, courseId: "js201", enrolledAt: ISODate("2026-01-12"), status: "active" },
  { studentId: 102, courseId: "db101", enrolledAt: ISODate("2026-01-13"), status: "active" }
])
~~~

Here `studentId` and `courseId` connect an enrollment to the student and course. A course title can be updated once in `courses`; the enrollment records do not need to duplicate it. To display a student's enrollments with course details, query the enrollment records and join the course collection when needed:

~~~javascript
db.enrollments.aggregate([
  { $match: { studentId: 101, status: "active" } },
  {
    $lookup: {
      from: "courses",
      localField: "courseId",
      foreignField: "_id",
      as: "course"
    }
  },
  { $unwind: "$course" },
  {
    $project: {
      _id: 0,
      enrolledAt: 1,
      courseId: 1,
      courseTitle: "$course.title"
    }
  }
])
~~~

Create an index for a frequent access pattern such as finding enrollments by student and status:

~~~javascript
db.enrollments.createIndex({ studentId: 1, status: 1 })
~~~

### Choose between embedding and references

Use these questions as a practical starting point:

| Question | Embedding is often a good fit | A reference is often a good fit |
| --- | --- | --- |
| Are the related records small and limited in number? | Yes | Not necessary |
| Are they almost always read with the parent? | Yes | Not necessary |
| Do many documents share the same related record? | Usually no | Yes |
| Can the related list grow without a clear limit? | Usually no | Yes |
| Does the related information change independently? | Sometimes | Often |
| Must the values be updated together in one atomic write? | Often | May require a transaction or a different model |

These are design clues, not absolute rules. A model can embed a small summary while keeping the full shared record in another collection. This deliberate duplication can make common reads simpler, but the application must decide how and when to refresh the summary.

### Model many-to-many relationships

Students can take many courses, and each course can have many students. A separate enrollment document represents each relationship and can also hold relationship-specific data, such as enrollment date, grade, or status.

~~~javascript
db.enrollments.createIndex({ studentId: 1, courseId: 1 }, { unique: true })

db.enrollments.insertOne({
  studentId: 101,
  courseId: "db101",
  enrolledAt: new Date(),
  status: "active",
  progressPercent: 0
})
~~~

The unique compound index prevents the same student-course pair from being enrolled twice. If the application frequently lists students for one course, add an index whose leading field is `courseId`:

~~~javascript
db.enrollments.createIndex({ courseId: 1, status: 1 })
~~~

Design indexes around actual query patterns. Each additional index needs storage and must be maintained when records change.

### Avoid unbounded arrays and oversized documents

This design becomes risky as a course accumulates enrollments:

~~~javascript
// Avoid storing an indefinitely growing list on one course document.
{
  _id: "db101",
  title: "Database Basics",
  studentIds: [101, 102, 103 /* keeps growing */]
}
~~~

Instead, use the `enrollments` collection and index `courseId`. Each enrollment is independently searchable and updateable. The same principle applies to chat messages, audit events, orders, and activity logs. Put an embedded array in the parent only when its maximum size is known and comfortably small.

### Evolve a schema safely

Flexible documents can have different fields over time. When a field is introduced, application code can temporarily handle both old and new documents:

~~~javascript
db.students.updateMany(
  { weeklyGoalHours: { $exists: false } },
  { $set: { weeklyGoalHours: 5 } }
)
~~~

For larger changes, plan a migration: define the new shape, update application reads and writes to support the transition, migrate old records in batches, verify counts and sample documents, then remove compatibility code. A collection validator can help enforce the settled shape for future writes.

### Exercises - solved

1. **A profile has two addresses and both are shown with the profile. Embed or reference?**  
   **Solution:** Embedding is a reasonable choice because the list is small, bounded, and read with the profile.

2. **A course has hundreds of thousands of enrollments. Should all student IDs be stored in one course array?**  
   **Solution:** No. Store one enrollment per document in a separate collection and index `courseId`. This avoids an unbounded array and supports independent queries.

3. **Several students enroll in the same course, and the course title changes occasionally. Where should the canonical title live?**  
   **Solution:** Keep the canonical title in the `courses` collection. Enrollment documents should store a course reference. Duplicate a title only when a deliberate historical snapshot is required.

4. **Why can a small embedded settings object be useful?**  
   **Solution:** It is read with the parent and can be updated in the same single-document write.

5. **What index helps list active enrollments for a student?**  
   **Solution:** `{ studentId: 1, status: 1 }` supports filtering by both fields, with `studentId` as the leading key.

### Coding challenge - solved

**Challenge:** Design storage for a reading app. A user has one profile and a small list of saved display settings. Users can save many books. A book can be saved by many users. Each save needs a date and reading status. Prevent a user from saving the same book twice.

**Solution:** Embed the bounded display settings in `users`, keep shared book details in `books`, and represent each user-book relationship in `savedBooks`:

~~~javascript
db.users.insertOne({
  _id: 501,
  name: "Noor",
  settings: { theme: "dark", fontSize: 18 }
})

db.books.insertOne({
  _id: "book-42",
  title: "The Quiet River",
  author: "K. Sen"
})

db.savedBooks.createIndex({ userId: 1, bookId: 1 }, { unique: true })

db.savedBooks.insertOne({
  userId: 501,
  bookId: "book-42",
  savedAt: new Date(),
  status: "reading"
})
~~~

The user settings are small and usually read with the profile. Books are shared records, while `savedBooks` stores relationship-specific date and status. The unique index rejects duplicate saves for the same user and book.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
