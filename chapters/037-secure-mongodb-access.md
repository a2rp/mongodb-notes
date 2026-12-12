# Chapter 037 - Secure MongoDB Access
## Secure MongoDB access

Database security controls who can connect, what they can do, and how data moves between an application and the server. A secure setup uses authentication, least-privilege authorization, protected network access, encrypted transport, and careful secret handling.

### Authentication and authorization are different

- **Authentication** verifies who or what is connecting.
- **Authorization** decides which databases and operations that identity may use.

A valid username and password do not automatically justify broad access. Give each application and person only the permissions required for their work.

### Use dedicated database users and least privilege

An application that reads and writes only the `school` database should not use a cluster-wide administrator account. Create a dedicated user with the required role for that database. The exact account setup depends on whether the deployment is self-managed or hosted.

Example role assignment shape:

~~~javascript
{
  user: "school-app",
  roles: [
    { role: "readWrite", db: "school" }
  ]
}
~~~

In a self-managed practice deployment, an administrator can create a database-scoped user like this. Run user creation only in a trusted administrative session and follow the deployment's authentication setup:

~~~javascript
use school

db.createUser({
  user: "school-app",
  pwd: passwordPrompt(),
  roles: [{ role: "readWrite", db: "school" }]
})
~~~

Use separate identities for applications, administrators, reporting jobs, and read-only tasks. Review roles periodically and remove unused users. Avoid giving an app `root`, `dbAdminAnyDatabase`, or other broad roles when narrower permissions are sufficient.

### Keep connection credentials out of source code

Do not commit passwords, private keys, or full connection strings to a repository. Load credentials from environment variables or a managed secret store and keep local secret files ignored by version control.

~~~javascript
import { MongoClient } from "mongodb";

const uri = process.env.MONGODB_URI;
if (!uri) throw new Error("MONGODB_URI must be configured");

const client = new MongoClient(uri);
~~~

Do not print the URI in logs or expose it in error messages. Rotate a credential if it was accidentally shared, and remove it from active use. Deleting a secret from the latest file does not make an already exposed credential safe.

### Protect network access

Allow database connections only from the application hosts and trusted administrative paths that need them. Avoid exposing a database listener to every internet address. Use firewall rules, private networking, or the provider's network access controls as appropriate.

Use separate development and production deployments. Do not use production credentials in local examples, and do not put real personal or payment data into a practice database.

### Encrypt connections

Use TLS for application connections, especially across networks. Verify server certificates and hostnames. Do not disable certificate verification to make a connection error disappear. A secure driver configuration should use the deployment's trusted certificate setup and documented connection options.

~~~javascript
const client = new MongoClient(process.env.MONGODB_URI, {
  tls: true
});
~~~

Many hosted deployments require TLS by default. Confirm the actual deployment configuration rather than assuming the client option alone establishes a secure connection.

### Protect queries from untrusted input

Build filters as data structures and validate allowed values. Do not concatenate raw user text into a query or evaluate user-provided query documents without strict validation.

~~~javascript
const allowedStatuses = new Set(["active", "completed"]);
const requestedStatus = input.status;

if (!allowedStatuses.has(requestedStatus)) {
  throw new Error("Unsupported status");
}

const filter = { status: requestedStatus };
const results = await db.collection("enrollments").find(filter).toArray();
~~~

The application controls the query shape and accepts only a known status string. Also validate identifiers, enforce authorization in application logic, and avoid passing arbitrary client-supplied operators directly into filters.

### Plan for auditing and incident response

Record security-relevant events according to the deployment's capabilities and privacy requirements. Protect logs from secrets. Know how to disable a compromised user, rotate credentials, review access, and restore service. Test the incident steps before an emergency.

### Security checklist

1. Enable authentication and authorization for the deployment.
2. Create dedicated users with narrow roles for each workload.
3. Restrict network paths to approved clients.
4. Use TLS with certificate verification.
5. Keep credentials in environment configuration or a managed secret store.
6. Validate user input and construct filters in application code.
7. Review access and rotate exposed or stale credentials.
8. Keep backups and administrative access protected too.

### Exercises - solved

1. **What does authentication answer?**  
   **Solution:** It answers which identity is connecting.

2. **What does authorization answer?**  
   **Solution:** It answers which operations and resources that identity may access.

3. **Should a web application connect with a cluster administrator account?**  
   **Solution:** No. Give it a dedicated identity with only the roles and database access it needs.

4. **Why should a connection string not be committed to source control?**  
   **Solution:** It may contain credentials that allow unauthorized access. Public or shared history can preserve the secret even after a later edit.

5. **Why is disabling TLS certificate checks an unsafe fix?**  
   **Solution:** It prevents the client from verifying the server identity and can expose the connection to interception.

### Coding challenge - solved

**Challenge:** Write a Node.js connection setup that reads a database URI from the environment, rejects missing configuration, and uses a dedicated application identity. Do not place a password in the source.

**Solution:**

~~~javascript
import { MongoClient } from "mongodb";

const uri = process.env.MONGODB_URI;
if (!uri) {
  throw new Error("Set MONGODB_URI in the runtime environment");
}

const client = new MongoClient(uri, { tls: true });

try {
  await client.connect();
  const db = client.db("school");
  const count = await db.collection("students").countDocuments();
  console.log(`Student records: ${count}`);
} finally {
  await client.close();
}
~~~

Configure `MONGODB_URI` outside the source repository. The database user behind it should have only the access required by this application, and the deployment must trust and verify its TLS certificate.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB security](https://www.mongodb.com/docs/manual/security/); [Authorization](https://www.mongodb.com/docs/manual/core/authorization/)
