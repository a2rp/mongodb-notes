# Chapter 044 - Use TTL, Time-Series Collections, and Change Streams
## Use TTL, time-series collections, and change streams

Some data has a natural lifetime or arrives as time-based measurements. Other applications need to react when records change. MongoDB provides TTL indexes, time-series collections, and change streams for these use cases.

### Expire temporary records with a TTL index

A time-to-live index removes documents after a configured duration from a BSON Date field. For sessions that should expire 30 days after creation:

~~~javascript
db.sessions.createIndex(
  { createdAt: 1 },
  { expireAfterSeconds: 60 * 60 * 24 * 30 }
)
~~~

Documents need a valid date in `createdAt`. TTL cleanup runs asynchronously, so a record may remain after its expiration time. Do not use TTL deletion as an exact scheduled action, payment trigger, or workflow event. It is useful for temporary records, old logs, and short-lived tokens when delayed removal is acceptable.

### Create a time-series collection

Time-series collections are optimized for measurements recorded over time, such as sensor readings, server metrics, or weather observations. A time field identifies when a measurement occurred, and a metadata field groups measurements by a stable source or device.

~~~javascript
db.createCollection("readings", {
  timeseries: {
    timeField: "recordedAt",
    metaField: "sensor",
    granularity: "minutes"
  },
  expireAfterSeconds: 60 * 60 * 24 * 90
})

db.readings.insertMany([
  {
    recordedAt: ISODate("2026-02-10T10:00:00Z"),
    sensor: { deviceId: "S-10", room: "lab" },
    temperatureC: 21.4
  },
  {
    recordedAt: ISODate("2026-02-10T10:01:00Z"),
    sensor: { deviceId: "S-10", room: "lab" },
    temperatureC: 21.6
  }
])
~~~

Use a time-series collection when records are measurements organized around time. Keep the metadata stable and useful for grouping. A normal collection may be a better fit for records that need ordinary document behavior or have unrelated access patterns. Check the deployment's supported time-series features and restrictions before choosing it.

### Query a time range

~~~javascript
db.readings.find({
  "sensor.deviceId": "S-10",
  recordedAt: {
    $gte: ISODate("2026-02-10T10:00:00Z"),
    $lt: ISODate("2026-02-10T11:00:00Z")
  }
}).sort({ recordedAt: 1 })
~~~

Time range filters are a common access pattern. Choose metadata and additional indexes based on the queries the application actually runs.

### React to changes with change streams

Change streams let an application observe insert, update, replace, and delete events from a collection, database, or deployment. They require a supported replica set or sharded deployment.

~~~javascript
const stream = db.orders.watch([
  { $match: { "operationType": { $in: ["insert", "update"] } } }
])

stream.forEach(change => {
  printjson({
    operation: change.operationType,
    documentId: change.documentKey._id
  })
})
~~~

In an application, consume the stream with a supported driver, handle connection loss, and persist resume information if the workflow must continue after restart. Change streams are for observing database changes, not a replacement for a durable business event design when an exact event contract is required.

### Keep change handlers safe

- Make event handling idempotent so replaying an event does not duplicate work.
- Store only the fields needed by the consumer.
- Handle stream errors and reconnect according to driver guidance.
- Keep credentials and event payloads out of logs.
- Understand that change streams require replica set or sharded topology.
- Do not assume every collection type supports change streams; time-series collections have feature limitations.

### Exercises - solved

1. **Does TTL delete a document at an exact scheduled second?**  
   **Solution:** No. TTL cleanup is asynchronous and deletion may be delayed.

2. **What is the role of `timeField` in a time-series collection?**  
   **Solution:** It identifies the date value that records when each measurement occurred.

3. **What kind of data is a good fit for a time-series collection?**  
   **Solution:** Measurements or observations recorded over time, such as sensor readings or metrics.

4. **Can a change stream be treated as an exactly-once external side-effect mechanism?**  
   **Solution:** No. Consumers should handle retries and make processing idempotent.

5. **Which deployment topologies support change streams?**  
   **Solution:** Supported replica sets and sharded clusters.

### Coding challenge - solved

**Challenge:** Store machine readings for 30 days, then create a change stream that prints the identifier when a new alert document is inserted. Keep the stream on a regular collection because time-series collections do not support change streams.

**Solution:**

~~~javascript
db.createCollection("machineReadings", {
  timeseries: {
    timeField: "recordedAt",
    metaField: "device",
    granularity: "seconds"
  },
  expireAfterSeconds: 60 * 60 * 24 * 30
})

db.machineReadings.insertOne({
  recordedAt: new Date(),
  device: { deviceId: "M-204", site: "north" },
  vibration: 0.18
})

const changes = db.deviceAlerts.watch([
  { $match: { operationType: "insert" } }
])

db.deviceAlerts.insertOne({
  deviceId: "M-204",
  alertType: "high-vibration",
  createdAt: new Date()
})

printjson(changes.next().documentKey)
~~~

The TTL setting defines automatic retention for the collection. The stream example requires a supported replica set or sharded deployment and is intended for a practice environment. A production consumer should include reconnect, retry, and idempotency behavior.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
