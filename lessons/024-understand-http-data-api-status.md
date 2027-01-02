# Chapter 024 - Understand the Former HTTP Data API
## Understand the former HTTP Data API

An HTTP Data API was a hosted interface that let an application send JSON requests to database operations. It aimed to avoid implementing a server-side driver layer, but it is no longer a usable service.

The Atlas Data API reached end of life on September 30, 2025. Requests to it fail, so do not use old endpoint examples as the foundation of a new project.

### Safer current application shape

~~~text
Browser or mobile app
        |
        v
Your authenticated application API
        |
        v
MongoDB driver on the trusted server
        |
        v
MongoDB deployment
~~~

The server validates identity, checks authorization, validates input, and uses a supported driver. The browser never receives a database username, password, or unrestricted connection string.

### Example: server endpoint idea

~~~javascript
app.get("/api/courses/:code", async (req, res) => {
  const course = await db.collection("courses").findOne({
    code: req.params.code
  });
  if (!course) return res.status(404).json({ error: "Not found" });
  res.json({ code: course.code, title: course.title });
});
~~~

This sketch is not a complete production server. Add authentication, authorization, input checks, rate limits, and error handling before exposing an endpoint.

### Exercises - solved

1. **Can a new app rely on the former hosted Data API?**  
   **Solution:** No. It has reached end of life and requests fail.
2. **Where should database credentials live?**  
   **Solution:** In protected server-side configuration or a secret manager, never in browser code.
3. **What should replace direct unauthenticated database access?**  
   **Solution:** A trusted application API using a supported database driver and explicit authorization.

### Coding challenge - solved

**Challenge:** Design a safe read path for showing a course by code.

**Solution:** The client requests an application route such as GET /api/courses/DB101. The server authenticates the user, validates the code format, queries courses through the driver, returns only approved fields, and maps missing records to a not-found response. The database URI remains server-side.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
