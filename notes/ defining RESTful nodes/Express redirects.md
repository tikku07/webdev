# Express: `res.redirect()` & Avoiding Duplicate Form Submissions

When handling a `POST` request (such as creating a new comment), you should **never** render a view or call `res.send()` directly as the final response. Instead, use **`res.redirect()`** to send the user to a `GET` route (such as `/comments`).

---

## 1. The Problem: Duplicate `POST` Submissions on Refresh

If your `app.post('/comments', ...)` route responds directly with `res.send()` or `res.render()`:
1. The browser stays on the response of that `POST` request.
2. If the user hits **Refresh** (`Cmd+R` / `F5`), the browser displays a **"Confirm Form Resubmission"** warning and **re-sends the exact same `POST` request**, creating duplicate records in your database.

---

## 2. The Solution: `res.redirect()` (Post/Redirect/Get Pattern)

Using **`res.redirect('/comments')`** solves duplicate submissions and creates a seamless user flow:

### How It Works Under the Hood (HTTP 302)
1. **Browser sends `POST /comments`:** Submits the form payload (`username` and `comment`).
2. **Server processes data & responds with `302 Found`:** Calling `res.redirect('/comments')` sends back an HTTP **`302`** redirect status code along with a **`Location: /comments`** response header.
3. **Browser automatically makes a second request (`GET /comments`):** Seeing the `302` status and `Location` header, the browser immediately sends a fresh `GET` request to `/comments` and displays the updated list.
4. **Safe to Refresh:** Because the final request in the browser's history is now a `GET` request, refreshing the page simply reloads `/comments` without resubmitting the form.

---

## 3. Updated Server & Template Code

### `index.js` (`Create` Route with Redirect)
```javascript
// CREATE ROUTE: Process form submission, save comment, and redirect
app.post('/comments', (req, res) => {
    const { username, comment } = req.body;
    comments.push({ username, comment });
    
    // Sends a 302 redirect to GET /comments
    res.redirect('/comments');
});
```

### Adding Navigation Links Between Views

#### `views/comments/index.ejs` (Link to New Comment Form)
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
    <a href="/comments/new">New Comment</a>
</body>
</html>
```

#### `views/comments/new.ejs` (Link Back to Index)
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
    <a href="/comments">Back to Index</a>
</body>
</html>
```

---

## Key Takeaways
1. **`res.redirect(path)`** defaults to an HTTP **`302`** status code and triggers an automatic follow-up **`GET`** request to `path`.
2. Always redirect after a successful `POST`, `PATCH`/`PUT`, or `DELETE` request so refreshing the page does not accidentally repeat the mutation.
