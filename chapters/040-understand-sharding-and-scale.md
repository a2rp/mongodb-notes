# Chapter 040 - Understand Sharding and Horizontal Scaling
## Understand sharding and horizontal scaling

Sharding distributes a collection's documents across multiple servers so storage and workload can scale horizontally. It is a deployment architecture, not a first step for every application. Begin with a replica set and consider sharding when measured data size or workload requires it.

### Sharded cluster components

- **Shards** store portions of the data. Production shards are commonly replica sets.
- **Config servers** store metadata about the cluster and data placement.
- **`mongos` routers** receive client operations and route them to the relevant shard or shards.
- **Chunks** represent ranges of shard key values that MongoDB distributes among shards.

Applications connect through `mongos`, not directly to an individual shard for normal cluster operations.

### Understand the shard key

A shard key is one field or a compound set of fields used to distribute documents. It also influences query routing. A good candidate should have useful cardinality and distribution, and should align with frequent query patterns.

For example, an event collection might use a compound key based on tenant and event identifier:

~~~javascript
{ tenantId: 1, eventId: 1 }
~~~

This is only a design sketch. Measure the actual distribution and query patterns before choosing a production key. A low-cardinality field such as `status` alone may concentrate many documents into a small number of values. A monotonically increasing key can also direct new writes toward a narrow range.

### Range and hashed strategies

- **Range-based sharding** keeps nearby key values in nearby ranges. It can support targeted range queries when the query includes the shard key, but a poor key can cause uneven distribution.
- **Hashed sharding** distributes hashed key values more evenly for some workloads. It can make range queries on the original value less targeted.

The best choice depends on write distribution, key cardinality, and how the application filters data.

### Targeted queries and scatter-gather

If a query includes the shard key or a useful prefix of a compound shard key, `mongos` may route it to only the relevant shards. If it omits the key, the router may send the query to every shard and combine results. This scatter-gather pattern can add network and coordination work.

~~~javascript
// Potentially targeted when tenantId is part of the shard key.
db.events.find({ tenantId: "tenant-17", eventId: "evt-902" })

// May need to search across shards if the query omits the shard key.
db.events.find({ eventType: "login" })
~~~

Not every scatter-gather query is wrong. A report that intentionally scans a large dataset may be suitable for parallel work. Evaluate the workload and plan.

### Learn the shell operations in a test cluster

Sharding is operationally advanced. In a disposable sharded environment, an administrator can enable sharding for a database and configure a collection's shard key:

~~~javascript
sh.enableSharding("analytics")
sh.shardCollection("analytics.events", { tenantId: 1, eventId: 1 })
~~~

Do not run setup commands against a production cluster without understanding its topology, indexes, backups, and change plan. A populated collection has requirements for a supporting index, and changing the shard key later needs deliberate planning.

### Sharding is not a substitute for query and schema design

Before sharding, measure slow queries, review indexes, right-size the deployment, and confirm whether the workload is CPU, memory, disk, or network constrained. Sharding cannot fix an unselective query by itself. It can make operations more complex and can increase the impact of a poor shard key.

### Exercises - solved

1. **What does `mongos` do?**  
   **Solution:** It routes application operations to the appropriate shard or shards and combines results when needed.

2. **Why is a `status` field alone often a weak shard key?**  
   **Solution:** It may have low cardinality, causing uneven distribution and limiting how effectively data can be divided.

3. **What is scatter-gather?**  
   **Solution:** A query is sent to multiple or all shards because the router cannot target only the shard containing the requested data.

4. **Should every new small application start sharded?**  
   **Solution:** No. Sharding adds infrastructure and operational complexity. Start simpler and scale based on measured need.

5. **Can hashed sharding always make range queries faster?**  
   **Solution:** No. Hashing can spread writes but often prevents nearby original values from being stored together for a targeted range scan.

### Coding challenge - solved

**Challenge:** An events collection belongs to many tenants. The common application query loads one tenant's event by its event ID. Propose a compound shard key, show a targeted query shape, and identify a query likely to scatter across shards.

**Solution:**

~~~javascript
// Candidate key for evaluation in a test environment:
{ tenantId: 1, eventId: 1 }

// Common query includes the key prefix and full identifier:
db.events.findOne({ tenantId: "tenant-17", eventId: "evt-902" })

// This query omits the shard key and may need to visit many shards:
db.events.find({ eventType: "login" })
~~~

Before adopting the key, test cardinality, write distribution, tenant sizes, and query shapes. If one tenant dominates the workload, the key may still need refinement. Compare targeted and scatter-gather behavior on a representative sharded test cluster.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB replication](https://www.mongodb.com/docs/manual/replication/); [MongoDB operations](https://www.mongodb.com/docs/manual/administration/)
