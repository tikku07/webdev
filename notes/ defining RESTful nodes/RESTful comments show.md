# Express RESTful Routes: The `Show` Route (`GET /comments/:id`)

The **Show route** (also called a **details route**) retrieves and displays an expanded view of **one specific resource** using a unique identifier in the URL (such as `/comments/:id`).

---

## 1. Real-World Examples of Show Routes

Across the web, nearly every resource has a unique identifier (a numeric ID, an alphanumeric string, or a URL slug) that consistently maps to that specific record:

* **IMDb:** `/title/tt0086879` $\rightarrow$ Shows details for the movie *Amadeus*.
* **PokéAPI:** `/api/v2/pokemon/1` $\rightarrow$ Returns data for Bulbasaur (`/4` for Charmander).
* **Reddit:** `/r/chickens/comments/<postId>/<optional-slug>/` $\rightarrow$ Shows a single post and its comments.
* **GitHub Gists API:** `GET /gists/:id` $\rightarrow$ Retrieves one specific gist.

---

## 2. Route Specification

| Route Name | HTTP Verb | URL Path | Purpose / Action |
| :--- | :--- | :--- | :--- |
| **Show** | `GET` | `/comments/:id` | Extract `:id` from `req.params`, find the matching comment, and render `views/comments/show.ejs` |

> **Route Ordering Tip:** Make sure `GET /comments/new` is defined **above** `GET /comments/:id` in `index.js`. Otherwise, Express will treat `"new"` as an `:id` parameter and try to look up a comment with an `id` of `"new"`.

---

## 3. Server Implementation (`index.js`)

### Adding Unique IDs to the Data
Before connecting a real database (which automatically generates unique IDs like MongoDB's `_id`), we temporarily add hardcoded numeric `id` properties to our comments array:

```javascript
let comments = [
    { id: 1, username: 'Todd', comment: 'lol that is so funny!' },
    { id: 2, username: 'Skyler', comment: 'I like to go birdwatching with my dog' },
    { id: 3, username: 'Sk8erBoi', comment: 'Plz delete your account, Todd' },
    { id: 4, username: 'onlysayswoof', comment: 'woof woof woof' }
];
```

### Defining the `Show` Route
Because URL parameters extracted from `req.params` are **always strings**, convert `id` to a number using `parseInt(id)` before comparing it with `===` against numeric IDs:

```javascript
// NEW ROUTE (must come BEFORE /comments/:id)
app.get('/comments/new', (req, res) => {
    res.render('comments/new');
});

// SHOW ROUTE: GET /comments/:id -> Render details for one specific comment
app.get('/comments/:id', (req, res) => {
    const { id } = req.params;
    const comment = comments.find(c => c.id === parseInt(id));
    res.render('comments/show', { comment });
});
```

---

## 4. Creating the Show Template (`views/comments/show.ejs`)

Create `views/comments/show.ejs` to display the single `comment` object passed from `res.render()`, along with a link back to the index page:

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
</body>
</html>
```

### Linking to `Show` from `views/comments/index.ejs`
Update your index template so each comment has a **"details"** link pointing to `/comments/<%= c.id %>`:

```html
<ul>
    <% for (let c of comments) { %>
        <li>
            <%= c.comment %> - <b><%= c.username %></b>
            <a href="/comments/<%= c.id %>">details</a>
        </li>
    <% } %>
</ul>
```

---

## Key Takeaways
1. **`req.params` values are always strings:** Convert numeric route parameters with `parseInt(id)` when matching against number IDs using strict equality (`===`).
2. **Order matters:** Static routes like `/comments/new` must be registered **before** dynamic parameterized routes like `/comments/:id`.
3. **Foundation for Update & Delete:** Every individual resource needs a unique identifier so future `Edit`, `Update`, and `Destroy` routes know which exact item to modify or remove.
