# Mongoose: Custom Instance Methods

Mongoose allows you to define your own custom methods directly on your schemas. This keeps model-related logic cleanly organized with the data it operates on rather than scattered across separate files.

---

## Instance Methods vs. Static (Model) Methods

| Type | Called On | Example | Purpose |
| :--- | :--- | :--- | :--- |
| **Instance Method** | A **single document instance** (`bike`, `foundProduct`) | `bike.save()`, `foundProduct.toggleOnSale()` | Operates on one specific document |
| **Static (Model) Method** | The **Model class itself** (`Product`) | `Product.find()`, `Product.deleteMany()` | Operates on the entire collection or queries multiple documents |

---

## Defining an Instance Method (`schema.methods`)

To create an instance method, attach a function to **`schema.methods.methodName`** *before* compiling your model with `mongoose.model()`.

> **CRITICAL RULE: Do NOT use Arrow Functions (`=>`)**
> Always use a traditional `function () { ... }` expression. In a traditional function, the keyword **`this`** refers to the **specific document instance** calling the method. An arrow function changes the lexical binding of `this`, breaking access to the document's properties.

### Basic Example (`greet`)
```javascript
// 1. Define the schema
const productSchema = new mongoose.Schema({
    name: { type: String, required: true },
    price: { type: Number, required: true, min: 0 },
    onSale: { type: Boolean, default: false },
    categories: [String]
});

// 2. Attach an instance method BEFORE creating the model
productSchema.methods.greet = function () {
    console.log("HELLLO!!! HI!! HOWDY!!!");
    console.log(`- from ${this.name}`); // `this` = the specific Product document
};

// 3. Compile the model
const Product = mongoose.model('Product', productSchema);
```

### Calling Instance Methods
Instance methods are available on **both** newly created documents (`new Product(...)`) and documents retrieved from MongoDB (`Product.findOne(...)`):

```javascript
// On a newly created instance:
const p = new Product({ name: 'Bike Bag', price: 10 });
p.greet();
// Output:
// HELLLO!!! HI!! HOWDY!!!
// - from Bike Bag

// On a document queried from the database:
const findProduct = async () => {
    const foundProduct = await Product.findOne({ name: 'Mountain Bike' });
    foundProduct.greet();
    // Output:
    // HELLLO!!! HI!! HOWDY!!!
    // - from Mountain Bike
};
```

---

## Practical Example: `toggleOnSale()` (With Async `.save()`)

Instance methods are frequently used to modify a document's fields and persist those changes to MongoDB (for example, toggling a product's sale status or verifying a user's password during login).

Because `this.save()` is asynchronous, **return `this.save()`** from the instance method so the caller can `await` it or chain `.then()`.

```javascript
// Define the instance method on productSchema
productSchema.methods.toggleOnSale = function () {
    this.onSale = !this.onSale; // Flip true <-> false
    return this.save();          // Return the save promise/thenable
};

const Product = mongoose.model('Product', productSchema);

// Using the instance method inside an async function:
const findProduct = async () => {
    const foundProduct = await Product.findOne({ name: 'Mountain Bike' });
    console.log(foundProduct); // onSale: false

    await foundProduct.toggleOnSale();
    console.log(foundProduct); // onSale: true
};

findProduct();
```

---

## Key Takeaways
1. Define instance methods on **`schema.methods.<name>`** *before* calling `mongoose.model()`.
2. Use a standard **`function()`** (never an arrow function) so **`this`** points to the individual document.
3. If the method updates data using `this.save()`, **`return this.save()`** so you can `await` its completion.
