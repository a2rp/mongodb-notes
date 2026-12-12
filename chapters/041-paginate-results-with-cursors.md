# Chapter 041 - Paginate Results with Cursors
## Paginate results with cursors

Pagination returns a large result set in manageable pieces. MongoDB queries return a cursor, and the application can limit how many documents it reads for one page. A stable sort is essential so records do not jump unpredictably between pages.

### Basic limit and skip

For a small collection or shallow page numbers, sort and use `skip()` with `limit()`:

~~~javascript
const page = 2
const pageSize = 10
const offset = (page - 1) * pageSize

db.products.find({ status: "published" })
  .sort({ createdAt: -1, _id: -1 })
  .skip(offset)
  .limit(pageSize)
~~~

`skip(10)` omits the first ten sorted results. Large offsets can become slower because the server must advance through earlier results. Also, if documents are inserted or removed between requests, a later offset page may contain duplicates or omit records.

### Use a deterministic sort

Sorting only by a field that can have duplicate values does not define a unique order. Add a tie-breaker such as `_id`:

~~~javascript
db.products.find({ status: "published" })
  .sort({ createdAt: -1, _id: -1 })
  .limit(10)
~~~

The tie-breaker makes the order deterministic for records with the same `createdAt`. Store the last record's sort values in a signed or otherwise validated page token if the client is allowed to request subsequent pages.

### Cursor-based range pagination

For descending order by `createdAt` and `_id`, use the last document on the previous page as a cursor. The next query requests values that come after that pair in descending order:

~~~javascript
const lastCreatedAt = ISODate("2026-01-18T12:00:00Z")
const lastId = ObjectId("65a000000000000000000123")

db.products.find({
  status: "published",
  $or: [
    { createdAt: { $lt: lastCreatedAt } },
    { createdAt: lastCreatedAt, _id: { $lt: lastId } }
  ]
})
  .sort({ createdAt: -1, _id: -1 })
  .limit(10)
~~~

The application should use actual typed values from the last returned document, not strings that only look like dates or ObjectIds. An index such as `{ status: 1, createdAt: -1, _id: -1 }` may support this pattern. Verify with an explain plan.

### Return a next-page token

After retrieving a page, use the final record's cursor fields to construct the next token:

~~~javascript
const nextPageToken = lastItem
  ? { createdAt: lastItem.createdAt, id: lastItem._id }
  : null
~~~

The server should validate token contents and bind them to relevant filters or the current user when needed. A token is navigation state, not authorization. Re-check access control on every request.

### Handle empty pages and page sizes

- Enforce a reasonable maximum page size so one request cannot fetch an unbounded result.
- Return an empty array when there are no matching documents.
- Return no next token when the current page has no more results.
- Do not trust client-supplied filters, sort specifications, or identifiers without validation.
- Decide whether the result set needs a consistent snapshot across pages. Ordinary separate requests can observe concurrent changes.

### When to use each approach

| Pattern | Good fit | Tradeoff |
| --- | --- | --- |
| `skip()` and `limit()` | Small result sets and shallow page numbers | Large offsets require walking past earlier results |
| Cursor-based range | Large or frequently updated collections | Requires a stable sort and a token carrying the last sort values |

### Exercises - solved

1. **Why should a paginated sort include a tie-breaker?**  
   **Solution:** It makes the ordering deterministic when the primary sort field has duplicate values.

2. **Why can a high `skip()` offset be slow?**  
   **Solution:** The query must advance through earlier sorted results before returning the requested page.

3. **Which values should a cursor token hold for a sort by `createdAt` and `_id`?**  
   **Solution:** The last record's typed `createdAt` value and `_id` value.

4. **Does a page token replace authorization checks?**  
   **Solution:** No. Every request must enforce the user's current permissions.

5. **Can a cursor-based page sequence be a snapshot of a changing collection?**  
   **Solution:** Not automatically. Separate requests can observe inserts, deletes, or updates between pages.

### Coding challenge - solved

**Challenge:** Fetch the first 20 newest published articles, then show how to fetch the next 20 using the final article from the first page. Use a deterministic order and propose an index.

**Solution:**

~~~javascript
db.articles.createIndex({ status: 1, createdAt: -1, _id: -1 })

const pageSize = 20
const firstPage = db.articles.find({ status: "published" })
  .sort({ createdAt: -1, _id: -1 })
  .limit(pageSize)
  .toArray()

const last = firstPage.length > 0 ? firstPage[firstPage.length - 1] : null
const nextPage = last
  ? db.articles.find({
      status: "published",
      $or: [
        { createdAt: { $lt: last.createdAt } },
        { createdAt: last.createdAt, _id: { $lt: last._id } }
      ]
    })
      .sort({ createdAt: -1, _id: -1 })
      .limit(pageSize)
      .toArray()
  : []
~~~

The next-page filter starts after the last sort-key pair from the first page. The index is a candidate and should be checked with explain on representative data.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB cursor](https://www.mongodb.com/docs/manual/reference/method/js-cursor/)
