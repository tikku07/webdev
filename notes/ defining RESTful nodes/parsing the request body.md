# Express: Parsing the Request Body (`req.body`)

Unlike URL query strings (which Express automatically parses into `req.query`), incoming data sent inside an HTTP `POST` (or `PUT`/`PATCH`) request body is **`undefined` by default**.

Because clients can send data in different formats (HTML form data, JSON payloads, plain text, binary, etc.), you must explicitly tell Express which **built-in body-parsing middleware** to run on incoming requests using `app.use()`.

---

## 1. Built-In Body-Parsing Middleware

Express includes two essential built-in middleware functions for parsing request payloads (no extra npm packages required):

| Middleware | Payload Format | Primary Use Case |
| :--- | :--- | :--- |
| **`express.urlencoded({ extended: true })`** | `application/x-www-form-urlencoded` | Standard HTML `<form>` submissions and Postman `x-www-form-urlencoded` bodies |
| **`express.json()`** | `application/json` | JSON API requests (e.g., from React/Vue frontends, `fetch`/`axios`, or Postman `raw` JSON) |

> **Why `{ extended: true }`?**
> Passing `{ extended: true }` allows `express.urlencoded()` to parse rich, nested objects and arrays (using the `qs` library) rather than just flat key-value pairs. You should almost always include `{ extended: true }`.

---

## 2. Complete Server Example (`index.js`)

Place `app.use(...)` **before** your route handlers so that every incoming request passes through the parsers first and populates `req.body`.

```javascript
const express = require('express');
const app = express();

// 1. Parse URL-encoded form data (from HTML forms)
app.use(express.urlencoded({ extended: true }));

// 2. Parse JSON payloads (from JSON API requests)
app.use(express.json());

// GET route
app.get('/tacos', (req, res) => {
    res.send("GET /tacos response");
});

// POST route extracting data from req.body
app.post('/tacos', (req, res) => {
    const { meat, qty } = req.body;
    res.send(`OK, here are your ${qty} ${meat} tacos!`);
});

app.listen(3000, () => {
    console.log("ON PORT 3000!");
});
```

---

## 3. Testing Different Payload Formats

### A. HTML Form Submission (`urlencoded`)
When submitting an HTML form with `method="post"`:
```html
<form action="http://localhost:3000/tacos" method="post">
    <input type="text" name="meat">
    <input type="number" name="qty">
    <button>Submit</button>
</form>
```
* **Parsed `req.body`:** `{ meat: 'pork', qty: '1' }`
* **Response:** `OK, here are your 1 pork tacos!`

### B. JSON Request (via Postman or `fetch`)
Sending a `POST` request to `http://localhost:3000/tacos` with `Content-Type: application/json`:
```json
{
    "meat": "carne asada",
    "qty": 4
}
```
* **Without `express.json()`:** `req.body` is `undefined` (or empty), causing destructuring errors or `undefined` values.
* **With `express.json()`:** `req.body` is `{ meat: 'carne asada', qty: 4 }`, and the server responds: `OK, here are your 4 carne asada tacos!`

---

## Key Takeaways
1. `req.body` is **`undefined`** out of the box in Express.
2. Add **`app.use(express.urlencoded({ extended: true }))`** to read standard HTML form submissions.
3. Add **`app.use(express.json())`** to read incoming JSON data.
4. Once parsed, access or destructure form/JSON fields directly from **`req.body`** inside your `app.post()` route handlers.
