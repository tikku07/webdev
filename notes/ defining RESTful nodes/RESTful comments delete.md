# Express RESTful Routes: The `Destroy` Route (`DELETE /comments/:id`) & Complete CRUD Summary

The **Destroy route** (also called the **Delete route**) implements the **D** in CRUD by removing a specific resource using its `:id` parameter and redirecting back to the index page.

Because browser HTML `<form>` elements cannot natively send `DELETE` requests, we use **`method-override`** (`?_method=DELETE`) with a simple button inside a `<form>`—or send a `DELETE` request directly from client-side JavaScript using `fetch` or `axios`.

---

## 1. Implementing the `Destroy` Route (`index.js`)

When working with an in-memory JavaScript array, use **`.filter()`** to create a new array excluding the comment with the matching `id` (make sure `comments` is declared with `let`, not `const`, so it can be reassigned).

```javascript
// DESTROY ROUTE: DELETE /comments/:id -> Removes a specific comment and redirects
app.delete('/comments/:id', (req, res) => {
    const { id } = req.params;
    // Keep every comment whose ID does NOT match the requested ID
    comments = comments.filter(c => c.id !== id);
    res.redirect('/comments');
});
```

> **Why redirect to `/comments` instead of `/comments/:id`?**
> Because the resource with `:id` has just been deleted, redirecting to its `Show` page would fail. Always redirect back to a safe `GET` route like the index (`/comments`).

---

## 2. Adding a Delete Button Form (`views/comments/show.ejs`)

Unlike `New` and `Edit`, deleting does not require a separate page or text inputs—just a `<form>` containing a single submit `<button>` that sends a `POST` request overridden as `DELETE`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Show Comment</title>
</head>
<body>
    <h1>Comment id: <%= comment.id %></h1>
    <h2><%= comment.comment %> - <%= comment.username %></h2>
    <a href="/comments">Back to Index</a>
    <a href="/comments/<%= comment.id %>/edit">Edit Comment</a>

    <form method="POST" action="/comments/<%= comment.id %>?_method=DELETE">
        <button>Delete</button>
    </form>
</body>
</html>
```

---

## 3. Complete 7 RESTful Routes Cheat Sheet (`/comments`)

This table summarizes the full RESTful CRUD architecture built across this section:

| # | Route Name | HTTP Verb | URL Path | Express Method | Purpose / Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Index** | `GET` | `/comments` | `app.get('/comments', ...)` | Display a list of all comments |
| **2** | **New** | `GET` | `/comments/new` | `app.get('/comments/new', ...)` | Render form to create a new comment *(HTML apps only)* |
| **3** | **Create** | `POST` | `/comments` | `app.post('/comments', ...)` | Create new comment from `req.body` & redirect |
| **4** | **Show** | `GET` | `/comments/:id` | `app.get('/comments/:id', ...)` | Display details for one specific comment |
| **5** | **Edit** | `GET` | `/comments/:id/edit` | `app.get('/comments/:id/edit', ...)` | Render pre-filled form to edit one comment *(HTML apps only)* |
| **6** | **Update** | `PATCH` *(or `PUT`)* | `/comments/:id` | `app.patch('/comments/:id', ...)` | Update one comment from `req.body` & redirect |
| **7** | **Destroy** | `DELETE` | `/comments/:id` | `app.delete('/comments/:id', ...)` | Delete one specific comment & redirect |

> **API vs. Server-Rendered Web Apps:**
> * **Server-Rendered Web Apps (EJS + HTML Forms):** Use all **7 routes** (including `New` and `Edit` to serve HTML forms, plus `method-override` for `PATCH` and `DELETE`).
> * **JSON APIs (e.g., GitHub API, React/Mobile backends):** Only need the **5 core CRUD routes** (`Index`, `Create`, `Show`, `Update`, `Destroy`) because clients send JSON directly via `fetch`/`axios` and render their own UI forms.

---

## Key Takeaways
1. **Mutating Routes Always Redirect:** `Create` (`POST`), `Update` (`PATCH`/`PUT`), and `Destroy` (`DELETE`) should never render templates directly—always call `res.redirect()` when serving browser views.
2. **Route Path Consistency:** Notice that `Show` (`GET`), `Update` (`PATCH`), and `Destroy` (`DELETE`) all share the exact same URL path (`/comments/:id`), differentiated solely by their HTTP verb.
3. **Database Transition:** Replacing the in-memory `comments` array with Mongoose turns each route handler into an `async` function calling `Comment.find()`, `Comment.create()`, `Comment.findById()`, `Comment.findByIdAndUpdate()`, and `Comment.findByIdAndDelete()`.
