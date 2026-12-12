# Express RESTful Routes: `Edit` Form & `method-override`

Standard HTML `<form>` elements in web browsers **only support `GET` and `POST` requests**—they cannot natively send `PATCH`, `PUT`, or `DELETE` requests. To let users edit or delete resources through browser forms while still keeping our clean RESTful routes (`app.patch()`, `app.delete()`), we use the **`method-override`** middleware package.

---

## 1. Installing & Configuring `method-override`

Install the `method-override` package via npm:
```bash
npm i method-override
```

Require and register it as middleware in `index.js` **before** your routes, passing `'_method'` as the query-string key to watch for:

```javascript
const methodOverride = require('method-override');

// Overrides POST requests when ?_method=PATCH or ?_method=DELETE is in the URL
app.use(methodOverride('_method'));
```

> **Why `'_method'` instead of `'method'`?**
> Using an underscore (`_method`) prevents accidental collisions with normal query parameters your app might use (e.g., `?method=filter`).

---

## 2. How `method-override` Works with HTML Forms

1. The HTML `<form>` is configured with **`method="POST"`** (so the browser sends the updated text inside the HTTP request body rather than exposing it in the URL).
2. The `<form>` `action` URL appends **`?_method=PATCH`** (e.g., `action="/comments/<%= comment.id %>?_method=PATCH"`).
3. When the request hits Express, `method-override` intercepts the incoming `POST` request, sees `?_method=PATCH` in the query string, and **rewrites `req.method` to `'PATCH'`**, routing it directly into `app.patch('/comments/:id', ...)`.

---

## 3. Server Routes (`index.js`)

Just like creating a resource requires two routes (`New` + `Create`), editing a resource requires two routes (`Edit` + `Update`):

| Route Name | HTTP Verb | URL Path | Purpose / Action |
| :--- | :--- | :--- | :--- |
| **Edit** | `GET` | `/comments/:id/edit` | Find the existing comment by `:id` and render `views/comments/edit.ejs` pre-filled with its data |
| **Update** | `PATCH` | `/comments/:id` | Receive the `POST` request overridden as `PATCH`, update the comment text, and redirect |

```javascript
// EDIT ROUTE: GET /comments/:id/edit -> Renders the pre-filled edit form
app.get('/comments/:id/edit', (req, res) => {
    const { id } = req.params;
    const comment = comments.find(c => c.id === id);
    res.render('comments/edit', { comment });
});

// UPDATE ROUTE: PATCH /comments/:id -> Updates the comment and redirects
app.patch('/comments/:id', (req, res) => {
    const { id } = req.params;
    const newCommentText = req.body.comment;
    const foundComment = comments.find(c => c.id === id);
    foundComment.comment = newCommentText;
    res.redirect('/comments');
});
```

---

## 4. Templates (`edit.ejs` & `show.ejs`)

### Edit Form Template (`views/comments/edit.ejs`)
Pre-populate a `<textarea>` by placing `<%= comment.comment %>` **between** the opening and closing `<textarea>` tags (unlike `<input>`, `<textarea>` does not use a `value` attribute).

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Edit Comment</title>
</head>
<body>
    <h1>Edit</h1>
    <form method="POST" action="/comments/<%= comment.id %>?_method=PATCH">
        <textarea name="comment" id="" cols="30" rows="10"><%= comment.comment %></textarea>
        <button>Save</button>
    </form>
</body>
</html>
```

### Adding an Edit Link to `views/comments/show.ejs`
```html
<body>
    <h1>Comment id: <%= comment.id %></h1>
    <h2><%= comment.comment %> - <%= comment.username %></h2>
    <a href="/comments">Back to Index</a>
    <a href="/comments/<%= comment.id %>/edit">Edit Comment</a>
</body>
```

---

## Key Takeaways
1. **Browser Limitation:** HTML `<form>` tags only support `GET` and `POST`.
2. **`method-override` Setup:** Requires `method="POST"` on the `<form>` paired with `?_method=PATCH` (or `?_method=DELETE`) in the `action` URL.
3. **Pre-filling `<textarea>`:** Put the EJS output tag `<%= comment.comment %>` directly inside `<textarea>...</textarea>` with no extra whitespace around it.
