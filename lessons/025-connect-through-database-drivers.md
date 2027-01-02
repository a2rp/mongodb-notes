# Chapter 025 - Connect Applications with MongoDB Drivers
## Connect applications with MongoDB drivers

A driver is a language library that manages connections and translates application operations into database requests. Drivers are available for common languages including JavaScript, Python, Java, C#, Go, and PHP.

### Typical driver flow

1. Read a connection string from protected configuration.
2. Create a client and connect.
3. Select a database and collection.
4. perform CRUD or aggregation operations.
5. Handle errors and close or reuse the client according to the application lifecycle.

A server application normally creates a client once and reuses its connection pool. A short command-line script may connect, perform work, and close in a finally block.

### Security basics

Use a database account with only the permissions the application needs. Restrict network access, rotate credentials, and never commit the URI. Do not build a query by concatenating raw user text into a command; validate input and pass a structured filter.

~~~javascript
const filter = { status: "active", age: { $gte: 18 } };
const rows = await collection.find(filter).toArray();
~~~

### Error handling idea

~~~javascript
try {
  const result = await collection.insertOne({ name: "Mira" });
  console.log("created", result.insertedId);
} catch (error) {
  console.error("Database operation failed");
}
~~~

Log enough to diagnose a failure, but do not log secrets or sensitive document contents.

### Exercises - solved

1. **Should each web request create a fresh client?**  
   **Solution:** Usually no. Reuse a configured client and its pool in a long-running server.
2. **Where can a connection string be stored?**  
   **Solution:** In an environment variable or protected secret store.
3. **How can a user-provided filter be passed safely?**  
   **Solution:** Validate and construct a structured filter object instead of concatenating query text.

### Coding challenge - solved

**Challenge:** Write the basic steps for a one-time import script.

**Solution:** Read the URI from an environment variable, create the driver client, connect, insert validated documents, report a count without exposing document contents, and close the client in a finally block. If an operation fails, return a nonzero process status.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
