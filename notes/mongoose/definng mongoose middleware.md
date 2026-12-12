# Mongoose: Middleware (`pre` & `post` Hooks)

**Mongoose Middleware** (also called **pre and post hooks**) are functions that run automatically **before** or **after** specific Mongoose operations occur—such as `save`, `validate`, `findOneAndDelete`, or `updateMany`.

---

## Why Use Mongoose Middleware?

Middleware is especially powerful when working with **related models** or automated side effects:
* **Cascading Deletes:** When deleting a `User`, a middleware hook can automatically delete all associated `Posts`, `Comments`, and `Photos` belonging to that user.
* **Recalculating Stats:** When saving or updating a `Review`, a `post` hook can automatically recalculate the average rating of the associated product or campground.
* **Password Hashing:** Before saving a `User` (`pre('save')`), middleware can automatically hash their plain-text password.

---

## `.pre()` vs. `.post()` Hooks

| Hook Method | When It Runs | Common Use Cases |
| :--- | :--- | :--- |
| **`schema.pre('event', fn)`** | **Before** the Mongoose operation executes | Modifying fields before saving (`this.first = ...`), hashing passwords, cleaning up related records before deletion |
| **`schema.post('event', fn)`** | **After** the Mongoose operation completes | Logging actions, updating average scores/counters, sending notifications |

---

## How Control Flow Works (`next()` vs. `async` Functions)

Because middleware runs in the middle of a database lifecycle, Mongoose needs to know when your middleware function has finished so it can proceed to the next step. You have two options:

1. **Return a Promise / Use an `async` Function (Recommended):**
   Making the callback `async` automatically returns a `Promise`. Mongoose waits for that promise to resolve before moving on—no `next()` call needed.
2. **Use the `next` Callback:**
   Accept `next` as a parameter (`function(next) { ... }`) and explicitly call `next()` at the end of your function.

> **Important Rules:**
> * Define all `.pre()` and `.post()` hooks on your schema **before** compiling the model with `mongoose.model()`.
> * Use a traditional **`function()`** expression (not an arrow function) so **`this`** refers to the document instance being saved or modified.

---

## Code Example (`person.js`)

```javascript
const mongoose = require('mongoose');

mongoose.connect('mongodb://127.0.0.1:27017/shopApp')
    .then(() => console.log("CONNECTION OPEN!!!"))
    .catch(err => console.log("OH NO ERROR!!!!", err));

// 1. Define the Schema
const personSchema = new mongoose.Schema({
    first: String,
    last: String
});

// 2. Define Middleware Hooks BEFORE compiling the model

// Runs BEFORE .save()
personSchema.pre('save', async function () {
    // `this` refers to the individual Person document being saved
    this.first = 'YO';
    this.last = 'MAMA';
    console.log("ABOUT TO SAVE!!!!");
});

// Runs AFTER .save()
personSchema.post('save', async function () {
    console.log("JUST SAVED!!!!");
});

// 3. Compile the Model
const Person = mongoose.model('Person', personSchema);
```

### Testing in the Node REPL
```javascript
const p = new Person({ first: 'Colt', last: 'Steele' });

// Hooks do NOT run yet—nothing has been saved to MongoDB.

p.save().then(savedPerson => console.log(savedPerson));

// Console Output:
// ABOUT TO SAVE!!!!
// JUST SAVED!!!!
// { _id: ..., first: 'YO', last: 'MAMA', __v: 0 }
```

---

## Modern Mongoose Note on Delete Hooks (`remove` vs. `findOneAndDelete`)

In the lecture, the instructor mentions `pre('remove')` and `post('remove')`. Because `.remove()` was removed in **Mongoose v7+**, modern apps trigger deletion middleware on query methods instead—most commonly **`findOneAndDelete`** (which also runs when you call `Model.findByIdAndDelete()`):

```javascript
// Modern cascading delete hook (runs when findByIdAndDelete or findOneAndDelete is called)
userSchema.post('findOneAndDelete', async function (deletedDoc) {
    if (deletedDoc) {
        // Delete all comments associated with the deleted user
        await Comment.deleteMany({ _id: { \$in: deletedDoc.comments } });
    }
});
```
