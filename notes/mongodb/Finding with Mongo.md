# MongoDB CRUD: Querying (Reading) Documents

Notes on reading and filtering data from MongoDB collections using the MongoDB Shell (`mongosh`).

---

## Core Concepts

* **Read Operations:** Corresponds to the **R** in CRUD—retrieving stored documents from a collection based on specific criteria (e.g., loading posts by subreddit, sorting by top/new, or filtering posts by a specific username).
* **Query Object:** Passing a JavaScript object `{ key: value }` into a find method filters the results to documents matching those exact properties. Omitting the object (or passing `{}`) returns all documents in the collection.
* **Case Sensitivity:** Exact-match queries in MongoDB are **case-sensitive** (`"Corgi"` will not match `"corgi"`).
* **Multiple Criteria (Implicit AND):** Including multiple key-value pairs in the query object requires documents to match **all** specified conditions.
* **`find()` vs. `findOne()`:**
  * `find()` returns a **cursor** (a pointer/reference to the matching documents, which the shell automatically prints out) and can match zero, one, or many documents.
  * `findOne()` returns the **actual single document** (the first match found) rather than a cursor.

---

## Shell Commands & Query Methods

| Command / Method | Description | Example |
| :--- | :--- | :--- |
| `db.<col>.find()` | Returns a cursor to all documents in the collection (same as `db.<col>.find({})`). | `db.dogs.find()` |
| `db.<col>.find({ <query> })` | Returns a cursor to all documents matching the specified criteria. | `db.dogs.find({ breed: "Corgi" })` |
| `db.<col>.findOne({ <query> })` | Returns only the first single document matching the criteria (not a cursor). | `db.dogs.findOne({ catFriendly: true })` |

---

## Code Examples

### 1. Finding All Documents in a Collection
```javascript
db.dogs.find()
// Equivalent to:
db.dogs.find({})
```

### 2. Filtering by a Single Field
```javascript
// Exact string match (case-sensitive)
db.dogs.find({ breed: "Corgi" })

// Boolean match (returns all matching documents)
db.dogs.find({ catFriendly: true })
```

### 3. Finding Only One Document (`findOne`)
```javascript
// Returns the first matching document directly instead of a cursor
db.dogs.findOne({ catFriendly: true })
```

### 4. Filtering with Multiple Criteria
```javascript
// Matches documents where BOTH conditions are true
db.dogs.find({ catFriendly: true, age: 17 })
```

### 5. Querying with No Matches
```javascript
// Returns nothing (an empty cursor) if no documents match
db.dogs.find({ age: 99 })
```
