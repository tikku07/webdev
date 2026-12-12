# Mongoose: Virtuals (Getters & Setters)

**Mongoose Virtuals** are document properties that you can get and set in JavaScript, **without storing them in MongoDB**. They are typically used to compute or combine existing database fields on the fly (such as combining `first` and `last` into `fullName`).

---

## Why Use Virtuals Instead of Storing Data or Instance Methods?

* **Saves Database Space:** Instead of redundantly storing `first`, `last`, and `fullName` in MongoDB, you store only `first` and `last` and compute `fullName` dynamically.
* **Behaves Like a Real Property:** Unlike an instance method (`person.getFullName()`), a virtual is accessed like a standard object property (`person.fullName`—no parentheses needed).

---

## 1. Defining a Virtual Getter (`schema.virtual().get()`)

To create a virtual property, call **`schema.virtual('propertyName')`** and chain **`.get(function () { ... })`** *before* compiling your model with `mongoose.model()`.

> **Note:** Just like instance methods, use a standard **`function()`** expression (not an arrow function) so that **`this`** refers to the specific document instance.

### Example (`person.js`)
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

// 2. Define the Virtual Getter BEFORE compiling the model
personSchema.virtual('fullName').get(function () {
    return `${this.first} ${this.last}`;
});

// 3. Compile the Model (Mongoose pluralizes 'Person' -> 'people' collection)
const Person = mongoose.model('Person', personSchema);
```

### Using the Virtual Property
```javascript
const tammy = new Person({ first: 'Tammy', last: 'Chow' });

// Access fullName just like a regular property:
console.log(tammy.fullName); // Output: 'Tammy Chow'

// Save to MongoDB:
tammy.save();
```
* **What gets saved in MongoDB (`db.people.find()`):**
  Only `{ _id: ..., first: 'Tammy', last: 'Chow', __v: 0 }`. `fullName` exists strictly on the Mongoose side in JavaScript.

---

## 2. Defining a Virtual Setter (`schema.virtual().set()`)

You can also chain **`.set(function (v) { ... })`** onto a virtual so that assigning a value to `tammy.fullName = 'Tammy Xiao'` automatically parses the input and updates the real underlying database fields (`first` and `last`).

```javascript
personSchema.virtual('fullName')
    .get(function () {
        return `${this.first} ${this.last}`;
    })
    .set(function (v) {
        // Split the incoming string 'Tammy Xiao' into first and last names
        const firstName = v.substring(0, v.indexOf(' '));
        const lastName = v.substring(v.indexOf(' ') + 1);
        this.first = firstName;
        this.last = lastName;
    });

// Usage:
const tammy = new Person({ first: 'Tammy', last: 'Chow' });
tammy.fullName = 'Tammy Xiao'; // Triggers the setter

console.log(tammy.first); // 'Tammy'
console.log(tammy.last);  // 'Xiao'
```

---

## Important Caveats to Remember

* **Cannot Query by Virtuals:** Because virtuals do not exist in MongoDB, you **cannot** use them in database queries like `Person.find({ fullName: 'Tammy Chow' })`. You must query by the actual stored fields (`first` and `last`).
* **Smart Pluralization:** When you define `mongoose.model('Person', personSchema)`, Mongoose uses a pluralization library under the hood to name the MongoDB collection **`people`** rather than `persons`.
* **JSON / Object Serialization:** By default, virtuals are omitted when converting a document to JSON (e.g., `res.json(tammy)`) or a plain object (`tammy.toObject()`). To include them, pass `{ toJSON: { virtuals: true }, toObject: { virtuals: true } }` as the second argument to `new mongoose.Schema(...)`.
