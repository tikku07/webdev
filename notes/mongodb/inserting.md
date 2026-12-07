# MongoDB CRUD: Inserting Documents

Notes on inserting data into MongoDB collections using the MongoDB Shell (`mongosh`).

---

## Core Concepts

* **Documentation Navigation:** When looking up commands on the official MongoDB site, select **Server** (not Cloud) and navigate to **CRUD Operations**.
* **Collections:** Groupings of related documents within a database (analogous to tables in SQL). For example, an `animalShelter` database might contain separate `dogs`, `cats`, and `users` collections.
* **Automatic Creation:** Inserting a document into a collection that does not yet exist automatically creates both the database (if new) and the collection.
* **Flexible Schema:** MongoDB does not enforce a rigid structure by default—documents in the same collection can have different fields.
* **JS Objects to BSON:** In the shell, you pass standard JavaScript objects (keys do not require double quotes). MongoDB converts them into **BSON** (Binary JSON) under the hood.
* **`_id` & `ObjectId`:** Every inserted document automatically receives a unique `_id` field as its primary key. If omitted, MongoDB generates an `ObjectId` (a small, fast, ordered, unique identifier).

---

## Shell Commands & Insert Methods

| Command / Method | Description | Example |
| :--- | :--- | :--- |
| `use <dbName>` | Switches to the specified database. | `use animalShelter` |
| `show collections` | Lists all collections in the current database. | `show collections` |
| `db.<col>.insertOne()` | Inserts a single document object into the collection. | `db.dogs.insertOne({ name: "Charlie" })` |
| `db.<col>.insertMany()` | Inserts multiple documents passed inside an array `[...]`. | `db.dogs.insertMany([{ name: "Wyatt" }, { name: "Tanya" }])` |
| `db.<col>.insert()` | Accepts either a single object or an array of objects. *(Note: Deprecated in modern `mongosh` in favor of `insertOne`/`insertMany`)*. | `db.dogs.insert([{ name: "Wyatt" }, { name: "Tanya" }])` |
| `db.<col>.find()` | Queries and displays all documents in a collection. | `db.dogs.find()` |

---

## Code Examples

### 1. Switching Databases & Checking Collections
```javascript
use animalShelter
show collections
```

### 2. Inserting a Single Document (`insertOne`)
```javascript
db.dogs.insertOne({
  name: "Charlie",
  age: 3,
  breed: "Corgi",
  catFriendly: true
})
```
* **Result:** Returns an acknowledgement containing `"acknowledged": true` and the generated `insertedId`.

### 3. Inserting Multiple Documents (`insert` / `insertMany`)
```javascript
db.dogs.insert([
  {
    name: "Wyatt",
    breed: "golden",
    age: 14,
    catFriendly: false
  },
  {
    name: "Tanya",
    breed: "Chihuahua",
    age: 17,
    catFriendly: true
  }
])
```
* **Result:** Returns a `BulkWriteResult` confirming `nInserted: 2`.

### 4. Viewing Inserted Documents
```javascript
db.dogs.find()
```
* **Output Example:**
```javascript
{ "_id" : ObjectId("5f3c..."), "name" : "Charlie", "age" : 3, "breed" : "Corgi", "catFriendly" : true }
```
