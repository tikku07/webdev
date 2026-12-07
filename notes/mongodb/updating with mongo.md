# MongoDB CRUD: Updating Documents

Notes on modifying existing documents in MongoDB collections using the MongoDB Shell (`mongosh`).

---

## Core Concepts

* **Two-Argument Structure:** Update methods require at least two object arguments:
  1. **Filter / Selector (`{ <query> }`):** Criteria to find the document(s) to update.
  2. **Update Operation (`{ $<operator>: { ... } }`):** Instructions on how to change the matched document(s).
* **Atomic Operators (`$`):** You cannot pass plain key-value pairs as the second argument (this throws *"The update operation document must contain atomic operators"*). Instead, you must use operators prefixed with a dollar sign (`$`), such as `$set` or `$currentDate`.
* **Adding New Fields:** If you use `$set` on a field name that does not yet exist on the matched document, MongoDB automatically adds that new key-value pair to the document.
* **Shell Tip:** You can press `Tab` in the Mongo shell to autocomplete method names like `updateOne` and `updateMany`.

---

## Shell Commands & Update Methods

| Command / Operator | Description | Example |
| :--- | :--- | :--- |
| `db.<col>.updateOne()` | Updates only the **first** document matching the filter criteria. | `db.dogs.updateOne({ name: "Charlie" }, { $set: { age: 4 } })` |
| `db.<col>.updateMany()` | Updates **all** documents matching the filter criteria. | `db.dogs.updateMany({ catFriendly: true }, { $set: { isAvailable: false } })` |
| `$set` | Replaces the value of a field with a specified value, or creates the field if it doesn't exist. | `{ $set: { age: 5, breed: "Lab" } }` |
| `$currentDate` | Sets the value of a field to the current date/time as a BSON `ISODate`. | `{ $currentDate: { lastChanged: true } }` |

---

## Code Examples

### 1. Updating a Single Field (`updateOne` + `$set`)
```javascript
db.dogs.updateOne(
  { name: "Charlie" },
  { \$set: { age: 4 } }
)
```
* **Result:** Returns `{ acknowledged: true, matchedCount: 1, modifiedCount: 1 }`.

### 2. Updating Multiple Fields & Adding a New Field
```javascript
// Updates existing fields (age, breed) and adds a brand-new field (color)
db.dogs.updateOne(
  { name: "Charlie" },
  {
    \$set: {
      age: 5,
      breed: "Lab",
      color: "chocolate"
    }
  }
)
```

### 3. Updating Multiple Documents at Once (`updateMany`)
```javascript
// Finds all cat-friendly dogs and adds/sets isAvailable to false
db.dogs.updateMany(
  { catFriendly: true },
  { \$set: { isAvailable: false } }
)
```
* **Result:** Returns `{ acknowledged: true, matchedCount: 2, modifiedCount: 2 }`.

### 4. Combining Multiple Operators (`$set` + `$currentDate`)
```javascript
db.cats.updateOne(
  { age: 6 },
  {
    \(set: { age: 7 },\)currentDate: { lastChanged: true }
  }
)
```
* **Output Example (`db.cats.findOne()`):**
```javascript
{
  "_id" : ObjectId("..."),
  "name" : "Blue Steele",
  "age" : 7,
  "lastChanged" : ISODate("2020-08-18T...")
}
```
