# Express RESTful Routes: EJS Setup & the `Index` Route (`GET /comments`)

The **Index route** is responsible for retrieving and displaying a list of multiple items for a given resource (e.g., all comments, all posts, or all products). When building a server-rendered web application with HTML forms, we pair Express with a templating engine like **EJS** to render these views.

---

## 1. Project & Folder Structure Setup

Install EJS (no `require('ejs')` is needed in `index.js` once configured):
```bash
npm i ejs
```

Organize your templates inside a nested resource folder (`views/comments/`) so that if you add other resources later (like `users` or `posts`), each can have its own `index.ejs`:

```text
project-folder/
├── index.js
└── views/
    └── comments/
        └── index.ejs
```

---

## 2. Express Server & `Index` Route (`index.js`)

Before connecting a real database like MongoDB, we simulate our database using an in-memory array of comment objects (`comments`).

```javascript
const express = require('express');
const app = express();
const path = require('path');

// Parse form data and JSON payloads
app.use(express.urlencoded({ extended: true }));
app.use(express.json());

// Configure EJS and absolute path to the views folder
app.set('views', path.join(__dirname, 'views'));
app.set('view engine', 'ejs');

// Simulated database (array of comment objects)
let comments = [
    {
        username: 'Todd',
        comment: 'lol that is so funny!'
    },
    {
        username: 'Skyler',
        comment: 'I like to go birdwatching with my dog'
    },
    {
        username: 'Sk8erBoi',
        comment: 'Plz delete your account, Todd'
    },
    {
        username: 'onlysayswoof',
        comment: 'woof woof woof'
    }
];

// INDEX ROUTE: GET /comments -> Renders all comments
app.get('/comments', (req, res) => {
    res.render('comments/index', { comments });
});

app.listen(3000, () => {
    console.log("ON PORT 3000!");
});
```

---

## 3. Creating the Index Template (`views/comments/index.ejs`)

In `views/comments/index.ejs`, loop over the passed-in `comments` array using a `for...of` loop and render each comment's text and username inside a `<ul>`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Comments Index</title>
</head>
<body>
    <h1>Comments</h1>
    <ul>
        <% for (let c of comments) { %>
            <li>
                <%= c.comment %> - <b><%= c.username %></b>
            </li>
        <% } %>
    </ul>
</body>
</html>
```

### EJS Tag Quick Reminder
* **`<% ... %>`**: Executes JavaScript control flow (like `for` loops or `if` statements) without outputting anything to the HTML.
* **`<%= ... %>`**: Evaluates a JavaScript expression and escapes/outputs the value directly into the HTML.

---

## Key Takeaways
1. **Index Route Convention:** Uses **`GET /<resource>`** (pluralized, e.g., `GET /comments`) to display a collection of items.
2. **Template Organization:** Grouping templates inside `views/<resource>/index.ejs` keeps multi-resource Express apps clean and modular.
3. **Path Safety:** Using `path.join(__dirname, 'views')` ensures Express finds your `views` folder regardless of which directory you launch `node` or `nodemon` from.
