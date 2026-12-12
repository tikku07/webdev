# Mongoose: Custom Validation Error Messages & `enum`

Mongoose allows you to customize the error messages returned when built-in validators fail, and provides the **`enum`** validator to restrict a string field to a predefined list of allowed values.

---

## 1. Custom Validation Error Messages

Instead of passing a single value to a built-in validator (like `min: 0`), you can pass a **two-element array**:
1. **First element:** The validation rule/value (e.g., `0`)
2. **Second element:** The custom error message string to display if validation fails

### Syntax
```javascript
validatorName: [ruleValue, 'Custom error message']
```

### Example (`min` with a custom message)
```javascript
const productSchema = new mongoose.Schema({
    name: {
        type: String,
        required: [true, 'Product name cannot be blank!'],
        maxlength: [20, 'Product name must be 20 characters or fewer']
    },
    price: {
        type: Number,
        required: true,
        min: [0, 'Price must be positive, ya dodo!']
    }
});

// Triggering the custom error message:
const bike = new Product({ name: 'Tire Pump', price: -9 });

bike.save()
    .then(data => console.log(data))
    .catch(err => {
        console.log(err.errors.price.message);
        // Output: "Price must be positive, ya dodo!"
    });
```

> **Real-World Note:** In full-stack applications, validation typically happens in multiple layers: first on the **client side** (HTML/JS forms), second on the **server side** (using tools like Joi or Express middleware before touching the database), and finally at the **database/ODM layer** with Mongoose as a safety net.

---

## 2. The `enum` Validator (Restricting Allowed Values)

The **`enum`** validator is used on `String` fields to restrict the value to a specific, predefined list (array) of valid options. Any value not found in the array triggers a `ValidationError`.

### Syntax
```javascript
fieldName: {
    type: String,
    enum: ['Option1', 'Option2', 'Option3']
}
```

### Example (`size` property)
```javascript
const productSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true
    },
    price: {
        type: Number,
        required: true,
        min: [0, 'Price must be positive, ya dodo!']
    },
    categories: [String],
    size: {
        type: String,
        enum: ['S', 'M', 'L'] // Only 'S', 'M', or 'L' are valid
    }
});

// Passing an invalid enum value ('XS'):
const jersey = new Product({
    name: 'Cycling Jersey',
    price: 28.50,
    categories: ['Cycling'],
    size: 'XS'
});

jersey.save()
    .then(data => console.log(data))
    .catch(err => {
        console.log(err.errors.size.message);
        // Output: "`XS` is not a valid enum value for path `size`."
    });
```

### Common Use Cases for `enum`
* **Clothing/Product Sizes:** `['XS', 'S', 'M', 'L', 'XL']`
* **User Roles:** `['user', 'moderator', 'admin']`
* **Order Statuses:** `['pending', 'shipped', 'delivered', 'cancelled']`
* **Movie Ratings:** `['G', 'PG', 'PG-13', 'R', 'NC-17']`
