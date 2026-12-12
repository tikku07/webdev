# Express RESTful Routes: The `Update` Route (`PATCH /comments/:id`)

To implement the **U** in CRUD (**U**pdate), RESTful APIs use **`PATCH`** or **`PUT`** requests sent to a specific resource URL (`/comments/:id`) along with a request body containing the updated data.

---

## 1. `PATCH` vs. `PUT` (Understanding HTTP Update Verbs)

Both `PATCH` and `PUT` are used to update existing resources, but they have distinct semantic meanings:

| HTTP Verb | Purpose | Behavior | Example |
| :--- | :--- | :--- | :--- |
| **`PATCH`** | **Partial modification** | Updates only the specific fields sent in the payload, leaving other properties (`id`, `username`) untouched | Editing only the `comment` text while keeping the same `username` and `id` |
| **`PUT`** | **Complete replacement** | Replaces the entire existing resource representation with the new payload | Overwriting an entire user profile or document with a brand-new object |

*(In Express, both `app.patch()` and `app.put()` are built-in route methods.)*

---

## 2. Route Specification

| Route Name | HTTP Verb | URL Path | Purpose / Action |
| :--- | :--- | :--- | :--- |
| **Update** | `PATCH` | `/comments/:id` | Extract `:id` from `req.params`, extract new text from `req.body`, update the matching comment, and redirect |

---

## 3. Implementing `PATCH /comments/:id` (`index.js`)

Just like `POST` requests, `PATCH` requests carry data inside **`req.body`** (parsed via `express.urlencoded()` or `express.json()`), and should end with **`res.redirect('/comments')`** to avoid duplicate form resubmissions on refresh.

```javascript
// UPDATE ROUTE: PATCH /comments/:id -> Partially updates a specific comment
app.patch('/comments/:id', (req, res) => {
    // 1. Extract the comment ID from the URL parameters
    const { id } = req.params;

    // 2. Extract the new comment text from the request body payload
    const newCommentText = req.body.comment;

    // 3. Find the matching comment in our array
    const foundComment = comments.find(c => c.id === id);

    // 4. Mutate/update only the comment text property
    foundComment.comment = newCommentText;

    // 5. Redirect back to the comments index (sends a 302 redirect -> GET /comments)
    res.redirect('/comments');
});
```

---

## 4. Testing with Postman (Before Building the HTML Edit Form)

Because standard browser HTML `<form>` elements natively only support `GET` and `POST` requests (which we will solve in the next step using `method-override`), you can test `PATCH` routes directly using **Postman**:

1. Set the HTTP method dropdown to **`PATCH`**.
2. Enter the URL with a valid comment UUID: `http://localhost:3000/comments/<comment-id>`.
3. Open the **Body** tab, select **`x-www-form-urlencoded`** (or `raw` JSON), and add:
   * Key: `comment`
   * Value: `meow meow meow meow`
4. Click **Send** $\rightarrow$ Express updates the comment in memory and redirects to `GET /comments`.

---

## Key Takeaways
1. Use **`PATCH`** when modifying part of an existing resource (like updating just the `comment` text) and **`PUT`** when replacing the whole resource.
2. **`app.patch('/comments/:id', ...)`** combines URL parameters (`req.params.id`) to *locate* the resource with request payload data (`req.body.comment`) to *modify* it.
3. Always call **`res.redirect()`** after a `PATCH` update rather than rendering a view directly.
