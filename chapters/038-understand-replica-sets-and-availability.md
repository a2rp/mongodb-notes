# Chapter 038 - Understand Replica Sets and Availability
## Understand replica sets and availability

A replica set is a group of MongoDB server processes that maintain the same data. One data-bearing member is primary and receives writes. Other data-bearing members are secondary and replicate the primary's operations. If the primary becomes unavailable, eligible members can elect a new primary.

### Why use a replica set?

Replication provides redundant copies and supports availability when a member fails. It is not a substitute for backups: mistakes and unwanted writes can replicate too. A replica set also provides the deployment foundation used by transactions and change streams.

### Primary, secondary, and election basics

- The primary accepts writes.
- Secondaries replicate changes from the primary.
- An election selects a new primary when the existing primary cannot serve.
- During an election, writes may be temporarily unavailable.
- A member can lag behind the primary, so a read from a secondary may be stale.

Use a majority of voting members across independent failure domains for a resilient deployment. The precise topology depends on the availability requirements and hosting environment.

### Inspect replica set status

In a shell connected to a replica set, inspect membership and state:

~~~javascript
rs.status()
~~~

The output includes member states and health. Replica set status is operational information; avoid exposing connection credentials or private host details when sharing output.

### Understand write concern

Write concern controls how much acknowledgement the client requests for a write. For example, `{ w: "majority" }` asks for acknowledgement from a majority of voting data-bearing members under the deployment's rules:

~~~javascript
db.orders.insertOne(
  { _id: "order-501", status: "created" },
  { writeConcern: { w: "majority", wtimeout: 5000 } }
)
~~~

The write timeout means the client stops waiting after the specified interval. A timeout does not always prove that the write was not applied. Applications should design retry behavior to avoid duplicate effects, commonly using stable unique identifiers and idempotent operations.

### Understand read preference and read concern

Read preference selects which replica set members can serve reads. The default primary preference reads from the primary. Reading from secondaries can distribute read load, but data may be behind the latest primary write.

Read concern controls the consistency and isolation properties of data returned by a read. Settings such as `local` and `majority` have different guarantees. Choose them based on the application requirement, not as a universal performance switch.

Example shape for a read that prefers a secondary:

~~~javascript
db.orders.find({ status: "shipped" })
  .readPref("secondary")
~~~

Use secondary reads for workloads that can tolerate replication lag, such as some reports. Do not assume a just-written record will immediately appear on a secondary.

### Plan for failover in applications

Use a supported driver and a replica set connection configuration so the driver can discover members and respond to elections. Keep application timeouts reasonable, handle temporary network and server selection errors, and make important writes safe to retry. Do not hard-code a single member address as the only server endpoint for a replica set workload.

### Replication does not replace backups

Replication copies normal operations, including accidental updates and deletes. Maintain backups, restrict destructive permissions, and test restoration. For point-in-time recovery, use a backup strategy designed for the deployment and its recovery objectives.

### Exercises - solved

1. **Which member normally receives writes in a replica set?**  
   **Solution:** The primary.

2. **What happens to a secondary read during replication lag?**  
   **Solution:** It may return data that does not include the most recent primary writes.

3. **Does replication protect against an accidental delete?**  
   **Solution:** No. The delete can replicate to all members. Use backups and recovery procedures as well.

4. **What does `w: "majority"` request?**  
   **Solution:** Acknowledgement from a majority of voting data-bearing members, subject to the deployment's write concern rules.

5. **Does a write timeout prove that the write did not happen?**  
   **Solution:** No. The client may have stopped waiting even though the operation was applied. Retrying must account for possible duplicate effects.

### Coding challenge - solved

**Challenge:** Insert an order with a stable application-generated identifier and request majority acknowledgement with a five-second wait limit. Explain how to recover safely if the client receives a timeout.

**Solution:**

~~~javascript
db.orders.insertOne(
  {
    _id: "checkout-session-77-order-1",
    customerId: 501,
    status: "created",
    createdAt: new Date()
  },
  { writeConcern: { w: "majority", wtimeout: 5000 } }
)
~~~

If the client times out, check whether the stable `_id` already exists before retrying. A duplicate key then signals that the original insert likely succeeded, rather than creating a second order. The application should still handle other possible failures explicitly.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB replication](https://www.mongodb.com/docs/manual/replication/); [MongoDB operations](https://www.mongodb.com/docs/manual/administration/)
