# Chapter 023 - Validate Document Shapes
## Validate document shapes

MongoDB allows flexible documents by default. Collection validation can reject or warn about documents that do not match important type and required-field rules.

### Define a validator

~~~javascript
db.createCollection("products", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "price"],
      properties: {
        name: { bsonType: "string", minLength: 1 },
        price: { bsonType: ["int", "long", "double", "decimal"], minimum: 0 },
        tags: { bsonType: "array", items: { bsonType: "string" } }
      }
    }
  },
  validationAction: "error"
})
~~~

The schema requires name and price, checks their types, rejects negative prices, and requires string elements inside tags.

### Modify validation on an existing collection

~~~javascript
db.runCommand({
  collMod: "products",
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "price"],
      properties: {
        name: { bsonType: "string" },
        price: { bsonType: "number", minimum: 0 }
      }
    }
  },
  validationLevel: "moderate",
  validationAction: "error"
})
~~~

Validation level controls how rules apply to inserts and updates. Existing documents are not automatically rewritten to satisfy a new validator. Audit and repair old records separately.

### Exercises - solved

1. **Does a validator automatically fix old invalid documents?**  
   **Solution:** No. It checks writes according to its configured validation behavior.
2. **What does validationAction error do?**  
   **Solution:** It rejects a write that violates the validation rules.
3. **Why define required fields?**  
   **Solution:** To prevent documents from omitting data the application depends on.

### Coding challenge - solved

**Challenge:** Create a collection of courses that requires a non-empty string code and a numeric credits field greater than zero.

**Solution:**

~~~javascript
db.createCollection("courses", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["code", "credits"],
      properties: {
        code: { bsonType: "string", minLength: 1 },
        credits: { bsonType: "number", minimum: 0.01 }
      }
    }
  }
})
~~~

Try a valid document and a document missing code in a test database to confirm the rule.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
