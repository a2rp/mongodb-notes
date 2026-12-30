# Chapter 046 - Test and Operate MongoDB Applications
## Test and operate MongoDB applications

Reliable MongoDB applications need more than correct queries. Test behavior against a real test database, configure connections for the deployment, monitor query and server health, and practice recovery before production incidents.

### Separate development, test, and production environments

Use separate database deployments or databases for local development, automated tests, staging, and production. Never let an automated test point at a production connection string. Use synthetic or sanitized test data and a dedicated test identity with limited access.

~~~javascript
const uri = process.env.MONGODB_TEST_URI
if (!uri) throw new Error("Set MONGODB_TEST_URI for integration tests")
~~~

Failing early is safer than silently falling back to a production URI or a default deployment.

### Write integration tests around observable behavior

Test the operations the application promises: creating a record, reading it back, rejecting invalid input, and handling duplicate identifiers. Clean up test data even if an assertion fails.

~~~javascript
import { test } from "node:test"
import assert from "node:assert/strict"
import { MongoClient } from "mongodb"
import { randomUUID } from "node:crypto"

test("student can be created and read back", async () => {
  const uri = process.env.MONGODB_TEST_URI
  assert.ok(uri, "Set MONGODB_TEST_URI")

  const client = new MongoClient(uri)
  const collectionName = `students_test_${randomUUID().replaceAll("-", "")}`
  let connected = false

  try {
    await client.connect()
    connected = true
    const students = client.db("school_test").collection(collectionName)
    const student = { studentId: "test-101", name: "Mira", track: "data" }

    await students.insertOne(student)
    const saved = await students.findOne({ studentId: student.studentId })

    assert.equal(saved.name, "Mira")
    assert.equal(saved.track, "data")
  } finally {
    if (connected) {
      await client.db("school_test").collection(collectionName).drop().catch(() => {})
    }
    await client.close()
  }
})
~~~

Use unique test data or isolated collections so tests do not interfere with one another. In a shared environment, cleanup should be scoped to records created by that test. Do not drop a shared collection from an ordinary test unless it was created specifically for that test.

### Test failure cases too

Include cases for:

- Missing required fields and invalid BSON types.
- Duplicate unique keys.
- Empty results and pagination boundaries.
- Network interruption or server selection timeout.
- Transaction aborts and retry-safe operations where used.
- Authorization failures for users that should not have write access.
- Restore tests using isolated backup copies.

An integration test suite should be repeatable and should leave the test environment in a known state.

### Configure a connection pool deliberately

Drivers reuse connections through a pool. Pool settings should reflect application concurrency, deployment capacity, and request behavior. Avoid opening a new client for every request. Create one client per application process and close it during shutdown.

~~~javascript
const client = new MongoClient(process.env.MONGODB_URI, {
  maxPoolSize: 50,
  serverSelectionTimeoutMS: 5000,
  connectTimeoutMS: 10000,
  waitQueueTimeoutMS: 5000
})

await client.connect()
~~~

These values are examples, not universal production defaults. Load test with realistic concurrency and tune them for the application's latency budget and the deployment's connection capacity. Monitor pool wait time and server selection errors before increasing limits.

### Use health checks carefully

A readiness check can verify that the application can reach the database without exposing sensitive data:

~~~javascript
async function checkMongoReady(client) {
  await client.db("admin").command({ ping: 1 })
  return true
}
~~~

Keep health endpoints minimal. Do not return connection strings, server topology, credentials, or raw database errors to unauthenticated callers. Distinguish process liveness from dependency readiness so a brief database outage does not create a restart loop.

### Monitor query and deployment health

Monitor the signals that matter to the workload:

- Query latency, slow operations, and error rates.
- Documents and index keys examined for important query shapes.
- Connection pool saturation and server selection failures.
- CPU, memory, disk latency, storage growth, and replication lag.
- Index size and write workload.
- Backup completion and restore-test results.

Hosted and self-managed deployments expose different monitoring tools. Set alerts for service objectives and investigate trends before capacity becomes urgent. Avoid logging full documents or secrets while diagnosing issues.

### Plan deploys and schema changes

- Roll out schema changes in compatible steps so old and new application versions can coexist when needed.
- Add indexes with awareness of deployment load and data size.
- Test application behavior against the target MongoDB version and topology.
- Keep rollback steps and a tested backup or recovery plan.
- Review permissions, network changes, and TLS configuration for each environment.

### Exercises - solved

1. **Why should integration tests use a dedicated test URI?**  
   **Solution:** It prevents test writes and cleanup from changing production data.

2. **Should an application create a new `MongoClient` for each request?**  
   **Solution:** No. Reuse a client per process so the driver can reuse its connection pool.

3. **What should a health endpoint avoid returning?**  
   **Solution:** Credentials, connection strings, raw internal errors, and sensitive topology details.

4. **Why test a restore instead of only checking that a backup file exists?**  
   **Solution:** A restore test verifies that the backup can actually be recovered and that the application can use the restored data.

5. **Are the example pool limits universal production values?**  
   **Solution:** No. Tune them using realistic load, latency goals, and deployment capacity.

### Coding challenge - solved

**Challenge:** Write a Node.js readiness check that pings MongoDB using an existing shared client, returns a simple status, and does not expose the underlying database error to the HTTP caller.

**Solution:**

~~~javascript
async function readinessHandler(client, response) {
  try {
    await client.db("admin").command({ ping: 1 })
    response.writeHead(200, { "content-type": "application/json" })
    response.end(JSON.stringify({ status: "ready" }))
  } catch (error) {
    // Send detailed diagnostics only to a protected server-side logger.
    console.error("MongoDB readiness check failed", error.name)
    response.writeHead(503, { "content-type": "application/json" })
    response.end(JSON.stringify({ status: "unavailable" }))
  }
}
~~~

The shared client should be created during application startup and closed during graceful shutdown. The endpoint reports only a simple status, while server-side logs avoid connection secrets and document contents.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
