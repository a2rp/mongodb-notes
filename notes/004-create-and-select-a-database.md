# Chapter 004 - Create and Select a Database
## Create and select a database

A database groups collections. In mongosh, use selects a database name, but it does not by itself write a database to disk.

### Select, create, and verify

~~~javascript
use school
db
db.createCollection("students")
show dbs
show collections
~~~

Creating the first collection or inserting the first document makes the database visible in the database list. MongoDB can also create the database and collection automatically on the first insert.

~~~javascript
use library
db.books.insertOne({ title: "River Atlas", year: 2022 })
~~~

The selected database is available through db. Use descriptive database names and avoid names reserved for system databases.

### Database commands and safety

Administration commands such as listing or dropping databases should be run with the right permissions. For practice, create a dedicated name like school_sandbox.

To remove a test database, first confirm the selected database:

~~~javascript
db
db.dropDatabase()
~~~

dropDatabase removes the selected database. It is destructive, so never run it in a production shell or when uncertain which database is selected.

### Exercises - solved

1. **Does use school immediately create stored data?**  
   **Solution:** No. It only selects the name. A write or explicit collection creation makes it persistent.
2. **How can you verify the current selection before dropping a database?**  
   **Solution:** Run db and confirm the name, then avoid the drop unless it is the intended sandbox.
3. **How can a database be created without an explicit create command?**  
   **Solution:** Select the name and insert a document into a collection.

### Coding challenge - solved

**Challenge:** Create a practice database, create a courses collection, and verify both.

**Solution:**

~~~javascript
use academy_sandbox
db.createCollection("courses")
db
show collections
~~~

The collection is explicitly created, so the database is stored even before course records are inserted.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
