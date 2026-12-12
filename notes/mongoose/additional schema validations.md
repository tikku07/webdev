# Mongoose: Additional Schema Validations, Arrays & Nested Objects

Beyond `required`, Mongoose provides built-in schema type options that apply to **all** data types (like `default`), as well as type-specific validators for **Strings**, **Numbers**, **Arrays**, and **Nested Objects**.

---

## 1. Universal Schema Options (Valid for All Types)

* **`default`**: Sets a fallback value if the property is omitted when creating a document.
* **`immutable`**: Prevents a property from being changed after the document is created (`immutable: true`).
* **`validate`**: Lets you define custom validation functions.

```javascript
onSale: {
    type: Boolean,
    default: false // Automatically set to false if not provided
}
```

---

## 2. Type-Specific Validations

### String Validators
These options apply **only** to `String` properties:

| Option | Purpose | Example |
| :--- | :--- | :--- |
| **`maxlength`** | Sets the maximum allowed character length | `maxlength: 20` |
| **`minlength`** | Sets the minimum allowed character length | `minlength: 3` |
| **`lowercase`** | Automatically converts the string to lowercase before saving | `lowercase: true` |
| **`uppercase`** | Automatically converts the string to uppercase before saving | `uppercase: true` |
| **`trim`** | Automatically removes leading and trailing whitespace | `trim: true` |
| **`match`** | Validates the string against a Regular Expression pattern | `match: /^[a-zA-Z0-9]+$/` |

### Number Validators
These options apply **only** to `Number` properties (as well as `Date`):

| Option | Purpose | Example |
| :--- | :--- | :--- |
| **`min`** | Sets the minimum allowed numeric value | `min: 0` (prevents negative prices) |
| **`max`** | Sets the maximum allowed numeric value | `max: 10000` |

---

## 3. Defining Arrays in a Schema

To define an array of a specific type, wrap the data type in square brackets `[]`.

* **Shorthand Syntax:** `categories: [String]`
* **Expanded Syntax (with options):** `categories: { type: [String], default: ['cycling'] }`

### How Casting Works with Arrays
* **Primitives inside an array:** Passing `[123, 'Safety']` into a `[String]` field succeeds because Mongoose casts the number `123` into the string `'123'`.
* **Invalid nested arrays/objects:** Passing an incompatible structure like `[['nested']]` fails casting and triggers a `ValidationError`.

---

## 4. Defining Nested Objects

You can nest key-value pairs directly inside a schema property without giving the parent property its own `type`. Each nested sub-property gets its own type and options (such as `default`).

```javascript
qty: {
    online: {
        type: Number,
        default: 0
    },
    inStore: {
        type: Number,
        default: 0
    }
}
```
* Even if you omit `qty` entirely when creating a `new Product(...)`, Mongoose automatically populates `{ qty: { online: 0, inStore: 0 } }`.

---

## Complete Example (`product.js`)

```javascript
const productSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true,
        maxlength: 20
    },
    price: {
        type: Number,
        required: true,
        min: 0
    },
    onSale: {
        type: Boolean,
        default: false
    },
    categories: [String],
    qty: {
        online: {
            type: Number,
            default: 0
        },
        inStore: {
            type: Number,
            default: 0
        }
    }
});

const Product = mongoose.model('Product', productSchema);

// Creating a valid product
const bike = new Product({
    name: 'Bike Helmet',
    price: 19.50,
    categories: ['Cycling', 'Safety']
});

bike.save()
    .then(data => console.log("IT WORKED!", data))
    .catch(err => console.log("OH NO ERROR!", err));
```

---

## Validation Error Triggers (Quick Reference)

* **String exceeds `maxlength` (20):**
  `new Product({ name: 'Bike Helmet From Helmet Makers', price: 29.50 })`
  $\rightarrow$ *Fails: Path `name` is longer than the maximum allowed length (20).*
* **Number below `min` (0):**
  `new Product({ name: 'Bike Helmet', price: -9.50 })`
  $\rightarrow$ *Fails: Path `price` (-9.5) is less than minimum allowed value (0).*
