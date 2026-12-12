# Express RESTful Routes: Generating Unique IDs with `uuid`

When we create new comments in `POST /comments`, hardcoding ascending numeric IDs (`1, 2, 3, 4...`) quickly breaks down once new items are added dynamically. To mimic the unique identifiers generated automatically by a real database like MongoDB, we use the **`uuid`** (**U**niversally **U**nique **Id**entifier) npm package.

---

## 1. Installing & Importing `uuid`

Install the `uuid` package via npm:
```bash
npm i uuid
```

> **Modern `uuid` Version Note (ESM vs. CommonJS):**
> * In **`uuid` v8 / v9** (CommonJS `require`), you destructure `v4` and rename it to `uuid`:
>   ```javascript
>   const { v4: uuid } = require('uuid');
>   ```
> * In **`uuid` v10+** (pure ESM), `require('uuid')` may throw `ERR_REQUIRE_ESM` in older Node setups. If you encounter that, either use Node's built-in `crypto.randomUUID()` (no package needed!) or install `npm i uuid@9`.

Calling `uuid()` generates a unique string identifier every time (e.g., `'9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d'`).

---

## 2. Updating `index.js` to Use `uuid()`

1. **Assign `uuid()` to initial comments** so every existing record has a unique string ID.
2. **Generate a new `uuid()` inside `POST /comments`** whenever a new comment is created.
3. **Remove `parseInt(id)` in `GET /comments/:id`** because `uuid()` returns a **string**, which now matches the string `id` extracted from `req.params.id` directly.

```javascript
const express = require('express');
const app = express();
const path = require('path');
const { v4: uuid } = require('uuid'); // Destructure v4 and rename it to uuid

app.use(express.urlencoded({ extended: true }));
app.use(express.json());
app.set('views', path.join(__dirname, 'views'));
app.set('view engine', 'ejs');

// Simulated database with UUIDs
let comments = [
    { id: uuid(), username: 'Todd', comment: 'lol that is so funny!' },
    { id: uuid(), username: 'Skyler', comment: 'I like to go birdwatching with my dog' },
    { id: uuid(), username: 'Sk8erBoi', comment: 'Plz delete your account, Todd' },
    { id: uuid(), username: 'onlysayswoof', comment: 'woof woof woof' }
];

// INDEX ROUTE
app.get('/comments', (req, res) => {
    res.render('comments/index', { comments });
});

// NEW ROUTE
app.get('/comments/new', (req, res) => {
    res.render('comments/new');
});

// CREATE ROUTE: Now attaches a fresh uuid() to every new comment
app.post('/comments', (req, res) => {
    const { username, comment } = req.body;
    comments.push({ username, comment, id: uuid() });
    res.redirect('/comments');
});

// SHOW ROUTE: Compare strings directly (no parseInt needed!)
app.get('/comments/:id', (req, res) => {
    const { id } = req.params;
    const comment = comments.find(c => c.id === id);
    res.render('comments/show', { comment });
});

app.listen(3000, () => {
    console.log("ON PORT 3000!");
});
```

---

## Key Takeaways
1. **`{ v4: uuid } = require('uuid')`** uses object destructuring with renaming to give the `v4` generator function a cleaner name (`uuid()`).
2. **String-to-String Comparison:** Since `uuid()` generates strings and `req.params.id` is already a string, `c.id === id` works without `parseInt()`.
3. **In-Memory Limitation:** Because `comments` is still stored in a JavaScript array in memory, all newly created comments and generated UUIDs reset whenever the server restarts.
