# Mongoose: Querying & Finding Documents

Mongoose models provide several built-in methods for querying and retrieving existing documents from a MongoDB database. These methods use the same key-value pair syntax and query operators (`$gt`, `$lt`, `$gte`, etc.) as native MongoDB.

---

## Core Finding Methods

| Method | Syntax | Return Value | Best Use Case |
| :--- | :--- | :--- | :--- |
| **`Model.find()`** | `Movie.find({ criteria })` | **Array** of matching documents (even if 0 or 1 match) | Retrieving multiple documents or all documents in a collection |
| **`Model.findOne()`** | `Movie.findOne({ criteria })` | **Single document object** (the first match found) | Finding one specific record by a field other than `_id` |
| **`Model.findById()`** | `Movie.findById(idString)` | **Single document object** matching the `_id` | Express routes (e.g., `/movies/:id`) where you extract an ID from a URL or request |

---

## How Mongoose Queries Work (Thenables vs. Promises)

Database queries are asynchronous operations because Node must wait for MongoDB to return the data.

* **Mongoose Query Objects:** Calling `Movie.find()` does **not** immediately return your data, nor does it return a full-fledged JavaScript `Promise`. It returns a **Mongoose Query object**.
* **Thenable Objects:** Query objects have a `.then()` method, making them *"thenable"* (you can treat them like promises by chaining `.then()` or using `async/await`).
* **`.exec()` (Optional):** Calling `.exec()` at the end of a query converts it into a genuine `Promise` and provides a cleaner stack trace if an error occurs (e.g., `Movie.find({}).exec()`).
* **Legacy Note (Callbacks):** Older documentation may show callbacks like `Movie.find({}, (err, docs) => { ... })`. *Note: Modern Mongoose (v7+) no longer supports callbacks; always use `.then()` or `async/await`.*

---

## Testing Queries in the Node REPL

To experiment with queries directly in your terminal using an existing `index.js` setup:

```bash
node
```
```javascript
// Inside the Node REPL:
.load index.js

// Verify the Movie model is loaded by typing `Mov` and pressing Tab
Movie
```

---

## Code Examples

### 1. `Model.find()` (Returns an Array)

#### Find All Documents
Passing an empty object `{}` (or omitting arguments) retrieves every document in the collection.
```javascript
Movie.find({}).then(data => console.log(data));
```

#### Find by Exact Match
Even when only one document matches, `.find()` wraps the result inside an array (`[ { ... } ]`).
```javascript
Movie.find({ rating: 'PG-13' }).then(data => console.log(data));
// Returns: [ { title: 'Moonrise Kingdom', rating: 'PG-13', ... } ]
```

#### Find Using Comparison Operators
Use standard MongoDB operators like `$gte` (greater than or equal to) and `$lt` (less than).
```javascript
// Movies released in or after 2010
Movie.find({ year: { \$gte: 2010 } }).then(data => console.log(data));

// Movies released before 1990
Movie.find({ year: { \$lt: 1990 } }).then(data => console.log(data));
// Returns: Amadeus, Alien, Stand By Me
```

---

### 2. `Model.findOne()` (Returns a Single Object)

Use `findOne()` when you only want a single document object rather than an array. If multiple documents match the filter, Mongoose returns only the **first** match it encounters.

```javascript
// Returns the first document in the collection
Movie.findOne({}).then(m => console.log(m));

// Find a specific single document by title
Movie.findOne({ title: 'Moonrise Kingdom' }).then(m => console.log(m));
```

---

### 3. `Model.findById()` (Returns a Single Object)

`findById(id)` is a convenient shorthand for `findOne({ _id: id })`. Notice that you pass the ID string directly rather than wrapping it in a query object `{}`.

```javascript
// Using findById (Preferred)
Movie.findById('5f5697a8966a5528d4029011').then(m => console.log(m));

// Equivalent to:
Movie.findOne({ _id: '5f5697a8966a5528d4029011' }).then(m => console.log(m));
```

#### Common Express.js Pattern
This method is heavily used in Express route handlers to look up resources from URL parameters:
```javascript
// Preview of how this is used in Express:
app.get('/movies/:id', async (req, res) => {
    const movie = await Movie.findById(req.params.id);
    res.send(movie);
});
```
