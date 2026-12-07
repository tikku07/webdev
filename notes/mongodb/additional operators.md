# MongoDB Advanced Querying: Nested Properties & Query Operators

Notes on querying nested sub-documents and using comparison and logical operators in the MongoDB Shell (`mongosh`).

---

## Core Concepts

* **Documentation Navigation:** To look up query operators in the official MongoDB docs, go to **Reference** $\rightarrow$ **Operators** $\rightarrow$ **Query and Projection Operators**.
* **Querying Nested Objects (Dot Notation):** When a field is nested inside an embedded sub-document (e.g., `personality.childFriendly`), you must use **dot notation** wrapped in quotes (`"parent.child"`).
* **Comparison Operators (`$`):** Allow you to match ranges, inequalities, and lists of values instead of only exact matches. Every operator is wrapped in its own nested object `{ field: { $operator: value } }`.
* **Implicit AND with Operators:** You can combine multiple operator conditions in a single query object by separating them with commas.

---

## Query Operators Reference

| Operator | Meaning | Example |
| :--- | :--- | :--- |
| `$gt` | Greater than (`>`) | `{ age: { $gt: 8 } }` |
| `$gte` | Greater than or equal to (`>=`) | `{ age: { $gte: 10 } }` |
| `$lt` | Less than (`<`) | `{ age: { $lt: 10 } }` |
| `$lte` | Less than or equal to (`<=`) | `{ age: { $lte: 8 } }` |
| `$ne` | Not equal to (`!=`) | `{ breed: { $ne: "Mutt" } }` |
| `$in` | Matches **any** value specified in an array | `{ breed: { $in: ["Mutt", "Corgi"] } }` |
| `$nin` | Matches **none** of the values specified in an array | `{ breed: { $nin: ["Mutt", "Corgi"] } }` |
| `$or` | Logical OR (matches if at least one expression is true) | `{ $or: [ { quantity: { $lt: 20 } }, { price: 10 } ] }` |

*(Other operator categories mentioned: `$and`, `$not`, `$nor`, Geospatial operators for GeoJSON coordinates, and Array operators).*

---

## Code Examples

### 1. Querying Nested Sub-Documents (Dot Notation)
Given a document structure with a nested `personality` object:
```javascript
{
  name: "Mishka",
  breed: "Corgi",
  age: 10,
  size: "M",
  personality: {
    catFriendly: true,
    childFriendly: true
  }
}
```
Use quotes and dot notation to filter by nested fields:
```javascript
// Find all child-friendly dogs
db.dogs.find({ "personality.childFriendly": true })

// Combine nested property with top-level criteria
db.dogs.find({ "personality.childFriendly": true, age: 10 })
```

### 2. Comparison Operators (`$gt`, `$gte`, `$lt`, `$lte`)
```javascript
// Dogs strictly older than 8
db.dogs.find({ age: { \$gt: 8 } })

// Dogs 10 years old or older
db.dogs.find({ age: { \$gte: 10 } })

// Dogs 8 years old or younger
db.dogs.find({ age: { \$lte: 8 } })
```

### 3. Matching Lists of Values (`$in` and `$nin`)
```javascript
// Find dogs whose breed is Mutt, Corgi, OR Chihuahua
db.dogs.find({
  breed: { \$in: ["Mutt", "Corgi", "Chihuahua"] }
})

// Find dogs whose breed is NOT Mutt, Corgi, or Chihuahua
db.dogs.find({
  breed: { \$nin: ["Mutt", "Corgi", "Chihuahua"] }
})
```

### 4. Combining `$in` with Other Comparison Operators
```javascript
// Breed is Mutt, Corgi, or Chihuahua AND age is less than 10
db.dogs.find({
  breed: { \$in: ["Mutt", "Corgi", "Chihuahua"] },
  age: { \$lt: 10 }
})
```

### 5. Logical `$or` Operator Syntax
```javascript
// Matches if EITHER condition inside the array is true
db.inventory.find({
  \$or: [
    { quantity: { \$lt: 20 } },
    { price: 10 }
  ]
})
```
