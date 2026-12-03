# Express & EJS: Serving and Rendering Dynamic JSON Data

Comprehensive study notes covering project architecture, server-side JavaScript mechanics, and EJS templating patterns for rendering complex mock data.

---

## 1. Project Architecture & Separation of Concerns

When building Express applications, mixing raw data with server routing logic makes files bloated and hard to maintain.

* **Mocking a Database:** Storing data in a separate `data.json` file simulates fetching records from a real database (like MongoDB or PostgreSQL). Later, when you swap `data.json` for real database queries, your EJS templates won't need much changing because the data structure remains identical.
* **Directory Structure:**
  ```text
  project-folder/
  ├── index.js          # Express server & route logic
  ├── data.json         # Mock database containing subreddit objects
  └── views/
      ├── subreddit.ejs # Template for valid subreddits
      └── notfound.ejs  # Fallback template for invalid routes
  ```

---

## 2. Understanding the Data Structure (`data.json`)

The JSON file is structured as a single root object where each **key** matches a lowercase URL parameter (`soccer`, `chickens`, `mightyharvest`), and each **value** is an object containing details and an array of posts.

```json
{
  "chickens": {
    "name": "Chickens",
    "subscribers": 23956,
    "description": "A place to post your photos, video and questions about chickens",
    "posts": [
      {
        "title": "Silkie hen and her chicks",
        "author": "chickenlover99",
        "img": "https://example.com/chickens.jpg"
      },
      {
        "title": "Best feed for winter?",
        "author": "backyardfarmer"
      }
    ]
  }
}
```

* **Optional Properties:** Not every post object has an `"img"` key. Your template must account for this so it does not render broken image tags.

---

## 3. Server-Side Logic (`index.js`)

### A. Importing JSON in Node.js
```javascript
const redditData = require('./data.json');
```
* **How it works:** Unlike front-end JavaScript where you have to `fetch()` and call `.json()`, Node's `require()` function natively reads `.json` files and automatically parses them into a standard JavaScript object in memory.
* **Pathing:** The `./` tells Node to look in the exact same directory as `index.js` rather than inside `node_modules`.

### B. Dynamic Bracket Notation Lookup
```javascript
app.get('/r/:subreddit', (req, res) => {
    const { subreddit } = req.params;
    const data = redditData[subreddit];
    // ...
});
```
* **Why brackets (`[]`) instead of dot notation (`.`):**
  * `redditData.subreddit` literally looks for a key named `"subreddit"`, which doesn't exist and returns `undefined`.
  * `redditData[subreddit]` evaluates the *variable* stored inside `subreddit` (e.g., `"chickens"`) and looks up `redditData["chickens"]`.

### C. Spreading Data into `res.render()`
```javascript
if (data) {
    res.render('subreddit', { ...data });
} else {
    res.render('notfound', { subreddit });
}
```
* **Without Spread (`{ data }`):** You pass a single wrapper object. Inside EJS, you are forced to prefix everything: `<%= data.name %>`, `<%= data.subscribers %>`, `<%= data.posts %>`.
* **With Spread (`{ ...data }`):** The JavaScript spread operator unpacks all key-value pairs of `data` directly into the template's local scope. Inside EJS, you can directly call `<%= name %>`, `<%= subscribers %>`, and `<%= posts %>`.

### D. Defensive Routing (Preventing Crashes)
* If a user navigates to `/r/dogs`, `redditData['dogs']` evaluates to `undefined`.
* Trying to spread `undefined` or access properties on it throws a server crash (`TypeError: Cannot read properties of undefined`).
* Wrapping `res.render()` in an `if (data)` check safely intercepts bad URLs and renders `notfound.ejs` instead.

---

## 4. EJS Templating Mechanics (`subreddit.ejs`)

EJS uses two distinct tag types to separate **logic** from **HTML output**:

| Tag Syntax | Name | Behavior |
| :--- | :--- | :--- |
| `<%= ... %>` | **Output / Escaped Tag** | Evaluates the JavaScript expression and injects the resulting string directly into the HTML. |
| `<% ... %>` | **Scriptlet Tag** | Executes pure JavaScript control flow (loops, `if/else` statements) without outputting anything to the HTML page. |

### Step-by-Step Breakdown of `subreddit.ejs`

```html
<!-- 1. Direct Property Interpolation -->
<h1>Browsing The <%= name %> subreddit</h1>
<h2><%= description %></h2>
<p><%= subscribers %> Total Subscribers</p>
<hr>

<!-- 2. Iterating Over the Posts Array -->
<% for (let post of posts) { %>
    <article>
        <!-- Combining text, variables, and HTML tags -->
        <p><%= post.title %> - <b><%= post.author %></b></p>
        
        <!-- 3. Conditional Rendering for Optional Data -->
        <% if (post.img) { %>
            <img src="<%= post.img %>" alt="">
        <% } %>
    </article>
<% } %>
```

### Key Implementation Details
1. **Closing Scriptlet Tags:** Every opening `<%` for a `for` loop or `if` statement must have a matching closing `<% } %>` tag. Forgetting the closing bracket tag causes a syntax compilation error in EJS.
2. **Attribute Injection:** You can place `<%= post.img %>` directly inside HTML attributes like `src="..."` as long as you wrap it in quotes.
3. **Accessibility (`alt=""`):** When an image is purely supplementary or lacks a dedicated caption in your database, setting `alt=""` (an empty string) instructs screen readers to skip the element rather than reading out a raw URL string to visually impaired users. *(Omitting the `alt` attribute completely is bad practice, as screen readers will read the raw `src` filename).*

---

## 5. Error Fallback Template (`notfound.ejs`)

When `data` is not found in `index.js`, the route passes `{ subreddit }` (the string captured from `req.params.subreddit`) to `notfound.ejs`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Not Found</title>
</head>
<body>
    <h1>I'm sorry, we couldn't find the <%= subreddit %> subreddit!</h1>
</body>
</html>
```

* **Status Code Limitation:** While this displays a friendly message, it still sends an HTTP `200 OK` status code under the hood. Later in Express, you will chain `.status(404)` (e.g., `res.status(404).render('notfound', { subreddit })`) so browsers and search engines properly recognize it as a missing page.

---

## 6. Common Pitfalls & Debugging Checklist

* **Case Sensitivity in URLs:** `data.json` keys are lowercase (`"mightyharvest"`). Visiting `/r/MightyHarvest` will fail unless you normalize the input on the server using `req.params.subreddit.toLowerCase()`.
* **Using `<%=` instead of `<%` for loops:** Writing `<%= for (let post of posts) { %>` will throw an EJS syntax error because `for` loops do not return a printable value.
* **Misspelling property names:** In `data.json`, the image property is `img` (`post.img`), not `image`. If images fail to load, `console.log(data)` in `index.js` to verify exact key names.
