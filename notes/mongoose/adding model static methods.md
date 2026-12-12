# Mongoose: Custom Static (Model) Methods

In addition to **instance methods** (which run on individual documents), Mongoose lets you define **static methods** directly on the **Model class itself** (e.g., `Product.fireSale()`).

Static methods are typically built on top of existing Mongoose model methods (`find`, `updateMany`, `deleteMany`, etc.) to create reusable, custom queries or bulk operations for the entire collection.

---

## Instance Methods vs. Static Methods (Complete Comparison)

| Feature | Instance Methods (`schema.methods`) | Static Methods (`schema.statics`) |
| :--- | :--- | :--- |
| **Where Defined** | `productSchema.methods.methodName` | `productSchema.statics.methodName` |
| **Called On** | A **single document instance** (`foundProduct.toggleOnSale()`) | The **Model class itself** (`Product.fireSale()`) |
| **Value of `this`** | The **specific document instance** | The **Model class itself** (`Product`) |
| **Best Use Case** | Operations tied to one record (toggling a flag, checking a user's password) | Collection-wide queries, bulk updates, or custom finders (e.g., `findByCategory`) |

---

## Defining a Static Method (`schema.statics`)

Attach a traditional function expression to **`schema.statics.methodName`** *before* compiling your model with `mongoose.model()`.

> **Why use `this` instead of hardcoding `Product`?**
> Inside a static method, **`this`** refers to the **Model class** (`Product`). Using `this.updateMany(...)` instead of `Product.updateMany(...)` keeps your schema reusable even if you later rename the model. *(As with instance methods, avoid arrow functions so `this` binds properly.)*

### Example: `fireSale()`
This static method updates every product in the collection at once, setting `onSale` to `true` and `price` to `0`.

```javascript
// 1. Define the schema
const productSchema = new mongoose.Schema({
    name: { type: String, required: true },
    price: { type: Number, required: true, min: 0 },
    onSale: { type: Boolean, default: false },
    categories: [String]
});

// 2. Define the static method BEFORE creating the model
productSchema.statics.fireSale = function () {
    // `this` refers to the Product model itself
    return this.updateMany({}, { onSale: true, price: 0 });
};

// 3. Compile the model
const Product = mongoose.model('Product', productSchema);

// 4. Call the static method directly on the Model
Product.fireSale().then(res => console.log(res));

// Output:
// { acknowledged: true, modifiedCount: 4, upsertedId: null, upsertedCount: 0, matchedCount: 4 }
```

---
```

> [!NOTE]
> The empty curly braces `{}` act as an empty filter object that matches every single document in the collection because it specifies no conditions. Passing `{}` as the first argument to `updateMany()` is required whenever you want to apply the update (`{ onSale: true, price: 0 }`) to all documents rather than filtering for specific ones.
>
> **Specific filter (updates only matching documents):**
> ```javascript
> this.updateMany({ category: 'Cycling' }, { onSale: true, price: 0 });
> ```

---

## Other Common Static Method Patterns

Static methods are frequently used as cleaner, semantic shortcuts for common queries:

```javascript
// Custom finder: Product.findByCategory('Cycling')
productSchema.statics.findByCategory = function (category) {
    return this.find({ categories: category });
};

// Usage:
Product.findByCategory('Cycling')
    .then(products => console.log(products));
```

---

## Key Takeaways
1. Define static methods on **`schema.statics.<name>`** *before* calling `mongoose.model()`.
2. Call static methods directly on the capitalized **Model** (`Product.fireSale()`), not on an individual document.
3. Inside a static method, **`this`** refers to the **Model** itself, allowing you to chain `this.find()`, `this.updateMany()`, or `this.deleteMany()` and `return` the query/promise.

