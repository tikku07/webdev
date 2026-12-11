# Mongoose: Updating Documents

Mongoose offers two main categories of methods for updating existing documents in MongoDB:
1. **Standard Update Methods (`updateOne`, `updateMany`):** Update records in the database and return a **metadata/status object** (not the document itself).
2. **Find & Update Methods (`findOneAndUpdate`, `findByIdAndUpdate`):** Update a record and return the **actual document object**.

---

## Comparison of Update Methods

| Method | Syntax | Return Value | Best Use Case |
| :--- | :--- | :--- | :--- |
| **`Model.updateOne()`** | `Movie.updateOne(filter, update)` | Status object (e.g., `modifiedCount: 1`) | Updating a single document when you don't need the updated object back |
| **`Model.updateMany()`** | `Movie.updateMany(filter, update)` | Status object (e.g., `modifiedCount: 2`) | Bulk-updating multiple documents matching a condition |
| **`Model.findOneAndUpdate()`** | `Movie.findOneAndUpdate(filter, update, options)` | The matched **document object** | Updating a document by a field (like `title`) and immediately using the data |
| **`Model.findByIdAndUpdate()`** | `Movie.findByIdAndUpdate(id, update, options)` | The matched **document object** | Express `PUT`/`PATCH` routes where you update a resource by URL `:id` |

> **Note on `$set`:** Unlike native MongoDB shell commands where `$set` is required to avoid overwriting the entire document, Mongoose automatically wraps your update fields in `$set` behind the scenes.

---

## 1. `updateOne()` and `updateMany()` (Returns Status Metadata)

These methods modify documents in the database, but the resolved value in `.then()` only tells you how many documents matched and how many were modified—it does **not** return the updated movie data.

*(Note: In older Mongoose versions, the property was named `nModified`; in modern Mongoose, it is `modifiedCount`.)*

### `Model.updateOne()`
Finds the **first** document matching the filter and applies the update.

```javascript
// Update the year of 'Amadeus' to 1984
Movie.updateOne({ title: 'Amadeus' }, { year: 1984 })
    .then(res => console.log(res));

// Output:
// { acknowledged: true, modifiedCount: 1, upsertedId: null, upsertedCount: 0, matchedCount: 1 }
```

### `Model.updateMany()`
Finds **all** documents matching the filter (using standard MongoDB operators like `$in`) and applies the update to every match.

```javascript
// Give both 'Amadeus' and 'Stand By Me' a score of 10
Movie.updateMany(
    { title: { \$in: ['Amadeus', 'Stand By Me'] } },
    { score: 10 }
).then(res => console.log(res));

// Output:
// { acknowledged: true, modifiedCount: 2, upsertedId: null, upsertedCount: 0, matchedCount: 2 }
```

---

## 2. `findOneAndUpdate()` & `findByIdAndUpdate()` (Returns the Document)

When you actually need access to the document data after updating it (for example, to send it back in an Express response or render it on a page), use `findOneAndUpdate()` or `findByIdAndUpdate()`.

### Important Gotcha: `{ new: true }`
By default, Mongoose returns the **original (pre-update)** version of the document even though the database was successfully updated.

To get the **newly modified** document back, pass `{ new: true }` as the third argument (the `options` object):

```javascript
// 1. Default behavior ({ new: false }): Returns the OLD document
Movie.findOneAndUpdate({ title: 'The Iron Giant' }, { score: 7.0 })
    .then(m => console.log(m)); // Logs the movie with its OLD score

// 2. With { new: true }: Returns the UPDATED document
Movie.findOneAndUpdate(
    { title: 'The Iron Giant' },
    { score: 7.8 },
    { new: true }
).then(m => console.log(m)); // Logs the movie with score: 7.8
```

### `Model.findByIdAndUpdate()`
Works identically to `findOneAndUpdate()`, except the first argument is simply the document's `_id` string rather than a filter object.

```javascript
// Update a movie by its _id and return the updated version
Movie.findByIdAndUpdate(
    '5f5697a8966a5528d4029011',
    { score: 9.5 },
    { new: true }
).then(m => console.log(m));
```

---

## Note on Legacy Deprecation Warnings

In older versions of Mongoose (v5), calling `findOneAndUpdate()` or `findByIdAndUpdate()` triggered a console warning:
> `DeprecationWarning: Mongoose: findOneAndUpdate() and findOneAndDelete() without the useFindAndModify option set to false are deprecated.`

* **Mongoose v5 fix:** You had to pass `{ useFindAndModify: false }` inside `mongoose.connect()`.
* **Mongoose v6+ / Modern Mongoose:** This option is now the default behavior and is **no longer supported** (passing it will throw an error). No extra connection flags are needed.
