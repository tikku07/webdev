# Mongoose: Validating Updates (`runValidators: true`)

By default, Mongoose schema validations (`required`, `min`, `max`, `maxlength`, etc.) **only run automatically when creating new documents** (such as via `.save()` or `.create()`). They are **skipped during updates** unless you explicitly enable them.

---

## The Problem: Validations Are Ignored on Updates

When you update a document using `findOneAndUpdate()`, `findByIdAndUpdate()`, `updateOne()`, or `updateMany()`, Mongoose bypasses schema constraints by default (`runValidators` defaults to `false`).

```javascript
// Even though `price` has `min: 0` in the schema, this succeeds!
Product.findOneAndUpdate(
    { name: 'Tire Pump' },
    { price: -19.99 },
    { new: true }
)
    .then(data => console.log("IT WORKED!", data))
    .catch(err => console.log("OH NO ERROR!", err));

// Output:
// IT WORKED! { name: 'Tire Pump', price: -19.99, ... }
```

---

## The Solution: `{ runValidators: true }`

To enforce your schema's validation rules when updating existing documents, pass **`runValidators: true`** inside the options object (the third argument).

```javascript
Product.findOneAndUpdate(
    { name: 'Tire Pump' },
    { price: -9 },
    { new: true, runValidators: true } // Enforces schema validations on update
)
    .then(data => {
        console.log("IT WORKED!");
        console.log(data);
    })
    .catch(err => {
        console.log("OH NO ERROR!");
        console.log(err);
    });

// Output:
// OH NO ERROR!
// ValidationError: Validation failed: price: Path `price` (-9) is less than minimum allowed value (0).
```

---

## Common Update Options Summary

When calling `findOneAndUpdate()` or `findByIdAndUpdate()`, you will almost always pass both of these options together:

| Option | Default | Effect When Set to `true` |
| :--- | :--- | :--- |
| **`new: true`** | `false` | Returns the **updated** document instead of the original pre-update document |
| **`runValidators: true`** | `false` | Runs your schema's **validation rules** against the new update values |

### Standard Express Update Pattern
```javascript
// Typical update query combining both options:
const updatedProduct = await Product.findByIdAndUpdate(
    id,
    { price: 19.99 },
    { new: true, runValidators: true }
);
```
