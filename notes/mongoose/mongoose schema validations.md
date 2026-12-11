# Mongoose: Schema Types & Basic Validations

While basic Mongoose schemas simply map property names to data types (e.g., `name: String`), Mongoose allows you to expand each property into an **options object** to enforce rules, validations, defaults, and constraints before data is saved to MongoDB.

---

## 1. Operation Buffering

When you call `mongoose.connect()`, connecting to MongoDB takes a short amount of time. However, **you do not need to nest all of your model queries inside `.then()` of `mongoose.connect()`**.

* **How it works:** Mongoose uses **operation buffering**, meaning it lets you start using your models immediately in your script. Mongoose queues up those commands and automatically executes them once the database connection is established.

---

## 2. Shorthand vs. Expanded Schema Syntax

| Syntax Style | Code Example | When to Use |
| :--- | :--- | :--- |
| **Shorthand** | `name: String` | When you only need to specify the data type and no extra rules |
| **Expanded Object** | `name: { type: String, required: true }` | When you want to add validations, defaults, or constraints |

### Example Setup (`product.js`)
```javascript
const mongoose = require('mongoose');

mongoose.connect('mongodb://127.0.0.1:27017/shopApp')
    .then(() => {
        console.log("CONNECTION OPEN!!!");
    })
    .catch(err => {
        console.log("OH NO ERROR!!!!");
        console.log(err);
    });

// Expanded Schema Definition
const productSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true // Must be provided when creating a Product
    },
    price: {
        type: Number,
        required: true
    }
});

const Product = mongoose.model('Product', productSchema);
```

---

## 3. Built-in `required` Validation & Error Handling

By default, every field in a Mongoose schema has `required: false`. Setting `required: true` forces Mongoose to reject any document missing that field during `.save()`.

### Testing Validation Errors
```javascript
// Missing 'name', which is required: true
const bike = new Product({ price: 599 });

bike.save()
    .then(data => {
        console.log("IT WORKED!");
        console.log(data);
    })
    .catch(err => {
        console.log("OH NO ERROR!");
        // Access specific validation error messages:
        console.log(err.errors.name.properties.message);
        // Output: "Path `name` is required."
    });
```

---

## 4. Type Casting (How Mongoose Handles Data Types)

Defining `type: Number` does not strictly reject non-number inputs—instead, Mongoose attempts to **cast (convert)** the incoming value into that type.

* **Valid Cast:** Passing `'599'` (a numeric string) for `price` succeeds because Mongoose converts `'599'` into the number `599`.
* **Failed Cast (`CastError`):** Passing `'hello!'` for `price` triggers a validation error (`Cast to Number failed for value "hello!" at path "price"`) because `'hello!'` cannot be converted into a number.

```javascript
// Works! '599' is automatically cast to the number 599
const bike = new Product({ name: 'Mountain Bike', price: '599' });
```

---

## 5. Extra / Undefined Properties

If you pass fields that are **not** defined in your `productSchema` when creating a document:

```javascript
const bike = new Product({
    name: 'Mountain Bike',
    price: 999,
    color: 'red' // Not defined in productSchema
});
```

* **No Error Thrown:** Mongoose will **not** throw an error or trigger `.catch()`.
* **Silently Ignored:** Mongoose strips out any properties not listed in the schema, so `color: 'red'` will **not** be saved to MongoDB.
