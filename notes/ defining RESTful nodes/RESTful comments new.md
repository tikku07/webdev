# Express RESTful Routes: `New` & `Create` (`GET /comments/new` & `POST /comments`)

Creating a new resource in a browser-based Express application requires **two separate routes** working together:
1. **`New` Route (`GET /comments/new`):** Serves the HTML `<form>` so the user can enter data.
2. **`Create` Route (`POST /comments`):** Receives the submitted form payload via `req.body`, extracts the fields, saves the new record, and sends a response.

---

## Route Overview

| Route Name | HTTP Verb | URL Path | Template / Action |
| :--- | :--- | :--- | :--- |
| **New** | `GET` | `/comments/new` | Renders `views/comments/new.ejs` (the HTML form) |
| **Create** | `POST` | `/comments` | Parses `req.body`, adds the new comment to the data store |

---

## 1. Server Routes (`index.js`)

Make sure `app.use(express.urlencoded({ extended: true }))` is configured above your routes so Express can parse the incoming HTML form data into `req.body`.

```javascript
// NEW ROUTE: Render the form to create a new comment
app.get('/comments/new', (req, res) => {
    res.render('comments/new');
});

// CREATE ROUTE: Process form submission and create a new comment
app.post('/comments', (req, res) => {
    // Destructure only the expected fields (safer than pushing the entire req.body)
    const { username, comment } = req.body;
    comments.push({ username, comment });
    res.send("IT WORKED!"); // (In the next step, we will replace this with res.redirect('/comments'))
});
```

### Why Destructure `{ username, comment }` Instead of Pushing `req.body` Directly?
A client (or someone using Postman) could inject extra, unwanted fields into the request body. Destructuring `{ username, comment } = req.body` ensures only the specific properties your resource expects get saved.

---

## 2. The Creation Form Template (`views/comments/new.ejs`)

In `views/comments/new.ejs`, configure the `<form>` with two critical attributes:
* **`action="/comments"`**: Tells the browser which URL path to send the form data to.
* **`method="post"`**: Tells the browser to send an HTTP `POST` request (instead of the default `GET` request, which would expose form data in the URL query string).

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>New Comment</title>
</head>
<body>
    <h1>Make a new comment</h1>
    <form action="/comments" method="post">
        <section>
            <label for="username">Enter username:</label>
            <input type="text" id="username" placeholder="username" name="username">
        </section>
        <section>
            <label for="comment">Comment Text</label>
            <br>
            <textarea id="comment" cols="30" rows="5" name="comment"></textarea>
        </section>
        <button>Submit</button>
    </form>
</body>
</html>
```

### Important Form Attribute Checklist
* **`name` attribute (`name="username"`, `name="comment"`):** Determines the exact key names inside `req.body`. If `name` is missing on an `<input>` or `<textarea>`, Express will **not** include that field in `req.body`.
* **`for` & `id` attributes (`for="username"` $\leftrightarrow$ `id="username"`):** Connects the `<label>` to its form control for accessibility and click-to-focus behavior.

---

## Key Takeaways
1. **Two-Step Creation Flow:** `GET /comments/new` renders the form; `POST /comments` handles the submission.
2. **Form `method` & `action`:** HTML forms default to `GET`. Always explicitly set `method="post"` and `action="/comments"`.
3. **Always Include `name`:** Every form field you want to access via `req.body` must have a `name` attribute matching the property you destructure in Express.
