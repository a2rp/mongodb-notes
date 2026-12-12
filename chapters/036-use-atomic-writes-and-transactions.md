# Chapter 036 - Use Atomic Writes and Transactions
## Use atomic writes and transactions

Atomicity means a write is applied completely or not at all. MongoDB writes to one document atomically. When related values fit in one document, a single-document update is often the simplest way to keep them consistent. A transaction is useful when one logical operation must update multiple documents as a unit.

### Prefer one atomic document update when it fits

Suppose a course document stores a bounded counter and a small summary that must change together. Update both fields in one operation:

~~~javascript
db.courses.updateOne(
  { _id: "db101" },
  {
    $inc: { enrollmentCount: 1 },
    $set: { lastEnrollmentAt: new Date() }
  }
)
~~~

The changes to this document are atomic. Embedding related data can sometimes avoid the need for a multi-document transaction, but do not put unbounded records into one document just to avoid transactions.

### Understand when a transaction is needed

Suppose moving money between two account documents requires debiting one and crediting another. If one update succeeds and the other does not, the balances become inconsistent. A transaction groups both changes so they commit or abort together.

Transactions require a deployment configuration that supports them, such as a replica set or sharded cluster. A standalone local server may not support the example. Transactions also add coordination and resource cost, so use them only when the operation needs multi-document atomicity.

### Run a transaction in mongosh

The following example uses a session and two account documents. Choose test accounts with enough balance before running it:

~~~javascript
const session = db.getMongo().startSession()
const bank = session.getDatabase("school")

try {
  session.startTransaction()

  const debit = bank.accounts.updateOne(
    { _id: "A-100", balance: { $gte: 25 } },
    { $inc: { balance: -25 } },
    { session }
  )

  if (debit.matchedCount !== 1 || debit.modifiedCount !== 1) {
    throw new Error("Source account is missing or has insufficient funds")
  }

  const credit = bank.accounts.updateOne(
    { _id: "B-200" },
    { $inc: { balance: 25 } },
    { session }
  )

  if (credit.matchedCount !== 1 || credit.modifiedCount !== 1) {
    throw new Error("Destination account does not exist")
  }

  session.commitTransaction()
  print("Transfer committed")
} catch (error) {
  session.abortTransaction()
  print(`Transfer aborted: ${error.message}`)
} finally {
  session.endSession()
}
~~~

The balance condition is part of the debit filter, so the debit only succeeds when the account has enough funds. If either account update fails, the code aborts the transaction. The session is ended whether the transaction commits or aborts.

### Use transactions carefully in applications

- Keep the transaction short. Do not wait for user input or call unrelated services inside it.
- Include the session on every operation that belongs to the transaction.
- Check matched or modified counts when the operation's success depends on them.
- Handle errors by aborting when appropriate, and follow the driver's transaction retry guidance for retryable errors.
- Avoid assuming a transaction can undo an email, payment-provider call, or other external side effect. Coordinate external actions separately, often with an outbox or an idempotent workflow.
- Test failure paths, not only the successful path.

### Transactions do not replace good modeling

If an application frequently needs to update several documents together, reconsider whether related information can be represented in one document or whether the workflow can be redesigned. Keep transactions for real multi-document invariants, such as transferring value between accounts or reserving inventory with related records.

### Exercises - solved

1. **Is a single `$inc` update to one document atomic?**  
   **Solution:** Yes. A write to one document is atomic.

2. **An order update changes two fields in the same order document. Is a transaction required?**  
   **Solution:** Usually no. One update operation can change both fields atomically.

3. **Why does an account transfer need a transaction when accounts are separate documents?**  
   **Solution:** Both the debit and credit must happen together. A partial result would violate the transfer invariant.

4. **What should happen if the destination account is missing after the debit is attempted?**  
   **Solution:** Abort the transaction so the debit is not committed by itself.

5. **Can a database transaction roll back an email already sent by the application?**  
   **Solution:** No. The email is an external side effect and needs separate coordination or an idempotent workflow.

### Coding challenge - solved

**Challenge:** In a supported replica set deployment, transfer 10 units from one wallet to another. Refuse a transfer if the source has insufficient funds or either wallet is missing. Ensure that a failed credit does not leave the source debited.

**Solution:** Use the session transaction pattern and include the sufficient-balance condition in the source update:

~~~javascript
const session = db.getMongo().startSession()
const app = session.getDatabase("school")
const amount = 10

try {
  session.startTransaction()

  const debit = app.wallets.updateOne(
    { _id: "wallet-source", balance: { $gte: amount } },
    { $inc: { balance: -amount } },
    { session }
  )
  if (debit.matchedCount !== 1) throw new Error("Source missing or insufficient")

  const credit = app.wallets.updateOne(
    { _id: "wallet-target" },
    { $inc: { balance: amount } },
    { session }
  )
  if (credit.matchedCount !== 1) throw new Error("Target wallet missing")

  session.commitTransaction()
} catch (error) {
  session.abortTransaction()
  print(`No transfer was committed: ${error.message}`)
} finally {
  session.endSession()
}
~~~

The transfer commits only after both updates match a wallet. Any thrown error leads to an abort, preserving the all-or-nothing behavior.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB write operations](https://www.mongodb.com/docs/manual/crud/); [Transactions](https://www.mongodb.com/docs/manual/core/transactions/)
