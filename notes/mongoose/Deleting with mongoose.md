# Mongoose: Deleting Documents

Just like updating documents, Mongoose provides two categories of deletion methods depending on whether you simply want a **confirmation count** or need the **deleted document object** returned to your code:

1. **Standard Delete Methods (`deleteOne`, `deleteMany`):** Delete records and return a **metadata/status object** (such as `deletedCount`).
2. **Find & Delete Methods (`findOneAndDelete`, `findByIdAndDelete`):** Delete a record and return the **actual deleted document object**.

> **Important Modern Mongoose Update (`.remove()` is Removed):**
> Older tutorials and videos show `Model.remove()` (as well as `findOneAndRemove()` and `findByIdAndRemove()`). In modern versions of Mongoose (v7+), **`.remove()` has been completely removed** and will throw a `TypeError: Movie.remove is not a function`. Always use **`deleteOne()`**, **`deleteMany()`**, **`findOneAndDelete()`**, or **`findByIdAndDelete()`**.

---

## Comparison of Delete Methods

| Method | Syntax | Return Value | Best Use Case |
| :--- | :--- | :--- | :--- |
| **`Model.deleteOne()`** | `Movie.deleteOne(filter)` | Status object (e.g., `deletedCount: 1`) | Deleting a single document when you don't need the document data back |
| **`Model.deleteMany()`** | `Movie.deleteMany(filter)` | Status object (e.g., `deletedCount: 2`) | Bulk-deleting multiple documents matching a condition |
| **`Model.findOneAndDelete()`** | `Movie.findOneAndDelete(filter)` | The **deleted document object** | Deleting a document by a field (like `title`) and immediately using its data |
| **`Model.findByIdAndDelete()`** | `Movie.findByIdAndDelete(id)` | The **deleted document object** | Express `DELETE` routes where you delete a resource using a URL `:id` |

---

## 1. `deleteOne()` and `deleteMany()` (Returns Status Metadata)

These methods send a delete command directly to MongoDB and resolve with a confirmation object showing how many documents were deleted—they do **not** return the deleted documents themselves.

### `Model.deleteOne()`
Finds the **first** document matching the filter and deletes it. *(Replaces the deprecated `Movie.remove({ title: 'Amelie' })`)*

```javascript
// Delete one movie matching the title 'Amelie'
Movie.deleteOne({ title: 'Amelie' })
    .then(msg => console.log(msg));

// Output:
// { acknowledged: true, deletedCount: 1 }
```

### `Model.deleteMany()`
Finds **all** documents matching the filter (using standard MongoDB operators like `$gte`) and deletes every match.

```javascript
// Delete all movies released in or after 1999 (e.g., 'The Iron Giant', 'Moonrise Kingdom')
Movie.deleteMany({ year: { \$gte: 1999 } })
    .then(msg => console.log(msg));

// Output:
// { acknowledged: true, deletedCount: 2 }
```

---

## 2. `findOneAndDelete()` & `findByIdAndDelete()` (Returns the Document)

When you want access to the document that was just removed (for instance, to confirm what was deleted in a UI message or log its details), use `findOneAndDelete()` or `findByIdAndDelete()`.

* Unlike `findOneAndUpdate()`, you do **not** need a `{ new: true }` option here—there is only one version of a deleted document, so Mongoose always returns the document that was removed.

### `Model.findOneAndDelete()`
Finds the **first** matching document, deletes it from the database, and passes the deleted document object into `.then()`.

```javascript
// Find 'Alien', delete it, and log the deleted movie object
Movie.findOneAndDelete({ title: 'Alien' })
    .then(m => console.log(m));

// Output:
// { _id: ..., title: 'Alien', year: 1979, score: 8.1, rating: 'R', __v: 0 }
```

### `Model.findByIdAndDelete()`
Works identically to `findOneAndDelete()`, except you pass the document's `_id` string directly instead of a filter object.

```javascript
// Delete a movie by its _id and get the deleted document back
Movie.findByIdAndDelete('5f5697a8966a5528d4029011')
    .then(m => console.log(m));
```

---

## Summary: Mongoose Basic CRUD Cheat Sheet

| Operation | Return Status Only | Return Document Object |
| :--- | :--- | :--- |
| **Create** | `Model.insertMany([...])` *(returns array of docs)* | `new Model({...}).save()` or `Model.create({...})` |
| **Read** | — | `Model.find()`, `Model.findOne()`, `Model.findById()` |
| **Update** | `Model.updateOne()`, `Model.updateMany()` | `Model.findOneAndUpdate()`, `Model.findByIdAndUpdate()` *(add `{ new: true }`)* |
| **Delete** | `Model.deleteOne()`, `Model.deleteMany()` | `Model.findOneAndDelete()`, `Model.findByIdAndDelete()` |

