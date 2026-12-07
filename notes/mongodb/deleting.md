# MongoDB CRUD: Deleting Documents

Notes on removing documents from MongoDB collections using the MongoDB Shell (`mongosh`).

---

## Core Concepts

* **Delete Operations:** Corresponds to the **D** in CRUD—removing documents from a collection based on query filter criteria.
* **Filter Syntax:** Passing criteria to delete methods uses the exact same query object syntax (`{ key: value }`) as `find()`.
* **Multiple Criteria (Implicit AND):** You can pass multiple key-value pairs inside the filter object to narrow down deletions (e.g., `{ isAvailable: false, age: 1 }`).
* **Wiping a Collection:** Passing an empty object `{}` to `deleteMany()` removes **all** documents in that collection at once (leaving the empty collection itself intact).
* **Query Operators:** Just like `find()`, delete methods support advanced query operators (such as `$or` or `$gt` for greater than) to target specific ranges or conditions.

---

## Shell Commands & Delete Methods

| Command / Method | Description | Example |
| :--- | :--- | :--- |
| `db.<col>.deleteOne({ <query> })` | Deletes only the **first** document matching the specified criteria. | `db.cats.deleteOne({ name: "Blue Steele" })` |
| `db.<col>.deleteMany({ <query> })` | Deletes **all** documents matching the specified criteria. | `db.dogs.deleteMany({ isAvailable: false })` |
| `db.<col>.deleteMany({})` | Deletes **every** document inside the collection. | `db.dogs.deleteMany({})` |

---

## Code Examples

### 1. Deleting a Single Document (`deleteOne`)
```javascript
db.cats.deleteOne({ name: "Blue Steele" })
```
* **Result:** Returns `{ acknowledged: true, deletedCount: 1 }`.

### 2. Deleting Multiple Matching Documents (`deleteMany`)
```javascript
// Removes all dogs where isAvailable is false
db.dogs.deleteMany({ isAvailable: false })
```
* **Result:** Returns `{ acknowledged: true, deletedCount: 2 }`.

### 3. Deleting with Multiple Criteria
```javascript
// Only deletes documents matching BOTH conditions
db.dogs.deleteMany({ isAvailable: false, age: 1 })
```

### 4. Deleting All Documents in a Collection
```javascript
// Wipes all documents from the dogs collection
db.dogs.deleteMany({})
```
