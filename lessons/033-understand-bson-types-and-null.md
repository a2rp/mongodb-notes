# Chapter 033 - Understand BSON Types and Null Values
## Understand BSON types and null values

MongoDB stores documents using BSON, a typed format for documents and arrays. A field's type affects comparisons, sorting, validation, and how an application handles the value. Two values that look similar when printed can have different types.

### Common BSON value types

| Type | Example | Typical use |
| --- | --- | --- |
| String | `"Mira"` | Names, labels, text |
| Int32 or Int64 | `7`, `NumberLong("9000000000")` | Whole-number counts and identifiers |
| Double | `4.5` | Approximate decimal measurements |
| Decimal128 | `NumberDecimal("19.99")` | Decimal values that need predictable precision, such as prices |
| Boolean | `true` | On/off state |
| Date | `ISODate("2026-01-15T10:30:00Z")` | A point in time |
| ObjectId | `ObjectId("...")` | Common generated document identifier |
| Array | `["sql", "mongodb"]` | Ordered list of values |
| Embedded document | `{ city: "Pune" }` | Related fields stored together |
| Null | `null` | An explicitly empty or unknown value |

MongoDB does not require every document in a collection to have the exact same shape. Consistent types still make queries and application code easier to reason about.

### Inspect a value's type

The aggregation `$type` expression returns the BSON type name for a field:

~~~javascript
db.products.aggregate([
  {
    $project: {
      name: 1,
      price: 1,
      priceType: { $type: "$price" }
    }
  }
])
~~~

This helps find inconsistent data, such as some `price` values saved as strings and others saved as numbers:

~~~javascript
db.products.find({ price: { $type: "string" } })
~~~

If a price was stored as the string `"19.99"`, a numeric comparison may not behave as the application expects. Validate incoming values and migrate inconsistent records to one intended type.

### Choose numeric types deliberately

Whole-number values can use integer types. For approximate measurements, a double may be suitable. For decimal amounts where predictable decimal precision matters, use Decimal128 rather than relying on binary floating-point arithmetic.

~~~javascript
db.products.insertOne({
  name: "Notebook",
  stock: NumberInt(12),
  views: NumberLong("9000000000"),
  weightKg: 0.75,
  price: NumberDecimal("19.99")
})
~~~

Avoid mixing types in the same logical field. A query such as `{ stock: { $gte: 5 } }` is clearest when every `stock` value is numeric. Use collection validation to enforce important types on future writes.

### Store dates as dates

A BSON Date represents milliseconds from the Unix epoch and is commonly used as a UTC instant. Save a date value, rather than a formatted date string, when the application needs date comparisons, sorting, or date aggregation.

~~~javascript
db.events.insertOne({
  name: "lesson-finished",
  happenedAt: ISODate("2026-01-15T10:30:00Z")
})

db.events.find({
  happenedAt: { $gte: ISODate("2026-01-01T00:00:00Z") }
})
~~~

Store a timezone-aware instant consistently, commonly in UTC. Convert it to a user's local timezone for display in the application. A string such as `"15/01/2026"` is text, so date range comparisons and sorting do not have normal date semantics.

### Missing fields and explicit null are different

Consider these documents:

~~~javascript
db.students.insertMany([
  { _id: 1, name: "Mira", middleName: null },
  { _id: 2, name: "Ishan" },
  { _id: 3, name: "Noor", middleName: "A." }
])
~~~

The first document has `middleName` with a null value. The second has no `middleName` field. A query for `{ middleName: null }` matches both documents where the field is null and documents where the field is missing. Use `$exists` to distinguish them:

~~~javascript
// Field exists, even if its value is null.
db.students.find({ middleName: { $exists: true } })

// Field is absent.
db.students.find({ middleName: { $exists: false } })

// Explicit null only.
db.students.find({ middleName: { $type: "null" } })
~~~

Decide what each state means in the application. For example, a missing `publishedAt` might mean "not yet published," while `publishedAt: null` might mean "publication date intentionally cleared." If the distinction is not useful, use one convention consistently.

### Validate types and required fields

A validator can require a date and numeric amount so that new or updated documents follow the intended shape:

~~~javascript
db.createCollection("payments", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["amount", "createdAt"],
      properties: {
        amount: { bsonType: "decimal", minimum: NumberDecimal("0.00") },
        createdAt: { bsonType: "date" },
        note: { bsonType: ["string", "null"] }
      }
    }
  }
})
~~~

This validator allows an optional `note`, and if present it must be a string or null. A missing field and a nullable field remain separate choices.

### Exercises - solved

1. **Should a purchase amount be stored as the string `"12.50"`?**  
   **Solution:** No. Store it as an appropriate numeric BSON value, commonly Decimal128 for decimal currency amounts.

2. **What is the difference between `{ phone: null }` and a document with no `phone` field?**  
   **Solution:** The first explicitly stores a null value. The second omits the field. A query for `{ phone: null }` can match both; `$exists` distinguishes presence.

3. **Why store a timestamp as BSON Date instead of a formatted string?**  
   **Solution:** BSON Date supports date comparisons, date sorting, and date aggregation without parsing a text format first.

4. **How can you find records where `score` was incorrectly stored as a string?**  
   **Solution:** `db.records.find({ score: { $type: "string" } })`.

5. **When should an application convert UTC to local time?**  
   **Solution:** Usually at the presentation boundary when displaying the stored instant for a user's timezone.

### Coding challenge - solved

**Challenge:** Create a `deliveries` collection where `orderId` is a string, `deliveredAt` is a date, `fee` is a Decimal128 value, and `proofUrl` may be omitted or explicitly null. Insert one delivery and query deliveries from the start of January 2026.

**Solution:**

~~~javascript
db.createCollection("deliveries", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["orderId", "deliveredAt", "fee"],
      properties: {
        orderId: { bsonType: "string" },
        deliveredAt: { bsonType: "date" },
        fee: { bsonType: "decimal", minimum: NumberDecimal("0.00") },
        proofUrl: { bsonType: ["string", "null"] }
      }
    }
  }
})

db.deliveries.insertOne({
  orderId: "ORD-204",
  deliveredAt: ISODate("2026-01-15T10:30:00Z"),
  fee: NumberDecimal("45.50"),
  proofUrl: null
})

db.deliveries.find({
  deliveredAt: { $gte: ISODate("2026-01-01T00:00:00Z") }
})
~~~

The validator keeps the important fields typed consistently. The range query compares actual dates, and `proofUrl` can be either absent or explicitly null.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [BSON types](https://www.mongodb.com/docs/manual/reference/bson-types/)
