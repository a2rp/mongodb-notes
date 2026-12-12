# Chapter 026 - Connect to MongoDB from Node.js
## Connect to MongoDB from Node.js

The official Node.js driver lets a Node application connect to MongoDB and perform asynchronous database operations.

### Install and configure

~~~sh
npm init -y
npm install mongodb
~~~

Put the connection string into an environment variable named MONGODB_URI. Do not hard-code a password or commit a real environment file.

### One-time script

~~~javascript
import { MongoClient } from "mongodb";

const uri = process.env.MONGODB_URI;
if (!uri) throw new Error("MONGODB_URI is required");

const client = new MongoClient(uri);

try {
  await client.connect();
  const db = client.db("school");
  const students = db.collection("students");

  const result = await students.find({ active: true }).toArray();
  console.log(result.map(({ name, track }) => ({ name, track })));
} finally {
  await client.close();
}
~~~

If using ES modules, configure the project accordingly. For a long-running web server, create the client during startup and reuse it, rather than closing it after every request.

### Insert and update examples

~~~javascript
await students.insertOne({ name: "Leela", age: 20, active: true });
await students.updateOne(
  { name: "Leela" },
  { $set: { track: "data" } }
);
~~~

### Exercises - solved

1. **Why use an environment variable for the URI?**  
   **Solution:** It keeps credentials out of source code and allows deployment-specific configuration.
2. **Why is the client closed in finally in a short script?**  
   **Solution:** The finally block runs even when a database operation throws.
3. **Should a web server connect a new client for every request?**  
   **Solution:** No. Reuse a client and its connection pool.

### Coding challenge - solved

**Challenge:** Read all courses with at least three credits and print only course codes.

**Solution:**

~~~javascript
const courses = await db.collection("courses")
  .find({ credits: { $gte: 3 } }, { projection: { _id: 0, code: 1 } })
  .toArray();
console.log(courses.map((course) => course.code));
~~~

Run the query after connecting, and close the client in the script's finally block.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB Node.js driver](https://www.mongodb.com/docs/drivers/node/current/); [Node.js guide](https://nodejs.org/en/learn)
