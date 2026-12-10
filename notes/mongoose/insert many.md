# Inserting Multiple Documents with `insertMany()`

## 1. Overview
While creating a single document (`new Movie(...)`) requires calling `.save()` to persist it to MongoDB, Mongoose provides a static model method called **`Model.insertMany()`** to insert multiple documents at once directly into the database.

* **Use Case:** Less common in standard web requests (where users typically create one post, comment, or account at a time), but very useful for seeding databases or bulk-inserting records.
* **No `.save()` Needed:** Calling `insertMany()` automatically validates and inserts the documents directly into MongoDB without needing `.save()`.
* **Returns a Promise:** Because database insertion is asynchronous, `insertMany()` returns a Promise that resolves to the array of newly inserted documents.

---

## 2. Code Example (`index.js`)

```javascript
const mongoose = require('mongoose');

mongoose.connect('mongodb://127.0.0.1:27017/movieApp')
    .then(() => {
        console.log("CONNECTION OPEN!!!");
    })
    .catch(err => {
        console.log("OH NO ERROR!!!!");
        console.log(err);
    });

const movieSchema = new mongoose.Schema({
    title: String,
    year: Number,
    score: Number,
    rating: String
});

const Movie = mongoose.model('Movie', movieSchema);

// Insert multiple movies at once
Movie.insertMany([
    { title: 'Amelie', year: 2001, score: 8.3, rating: 'R' },
    { title: 'Alien', year: 1979, score: 8.1, rating: 'R' },
    { title: 'The Iron Giant', year: 1999, score: 7.5, rating: 'PG' },
    { title: 'Stand By Me', year: 1986, score: 8.6, rating: 'R' },
    { title: 'Moonrise Kingdom', year: 2012, score: 7.3, rating: 'PG-13' }
])
    .then(data => {
        console.log("IT WORKED!");
        console.log(data);
    })
    .catch(err => {
        console.log("ERROR!");
        console.log(err);
    });
```

---

## 3. Running & Verifying

### Run in Node
Execute the file directly (no need for `.load` in the REPL since `.then()` handles the execution):
```bash
node index.js
```
> **Note:** Remember to comment out or remove `Movie.insertMany(...)` after running it once, otherwise re-running `index.js` will insert duplicate movies.

### Verify in Mongo Shell (`mongosh`)
```javascript
use movieApp
db.movies.find()
```

---

## 4. `new Model()` vs. `Model.insertMany()`

| Feature | `new Movie({ ... })` + `.save()` | `Movie.insertMany([ ... ])` |
| :--- | :--- | :--- |
| **Quantity** | Single document | Array of multiple documents |
| **Called On** | Model **instance** (`amadeus.save()`) | Model **class** (`Movie.insertMany()`) |
| **Saves Automatically?** | No (must call `.save()`) | Yes (inserts immediately) |
| **Return Value** | `.save()` returns a Promise | `insertMany()` returns a Promise |
