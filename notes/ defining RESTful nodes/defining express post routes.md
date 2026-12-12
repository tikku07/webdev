# Express: Handling GET vs. POST Requests

In Express, routes are matched by **both** the **HTTP method** (`GET`, `POST`, etc.) and the **URL path** (`/tacos`). Sending a `GET` request and a `POST` request to the exact same path triggers completely separate route handlers.

---

## 1. Project Setup

Initialize a new project folder and install Express:

```bash
npm init -y
npm i express
```

Start the server with `nodemon` so it automatically restarts when you save changes:
```bash
nodemon index.js
```

---

## 2. Defining `app.get()` and `app.post()` Routes (`index.js`)

* **`app.get('/path', callback)`**: Listens specifically for HTTP `GET` requests at `/path`.
* **`app.post('/path', callback)`**: Listens specifically for HTTP `POST` requests at `/path`.

> **What happens if a route method doesn't exist?**
> If you define `app.get('/tacos', ...)` but send a `POST` request to `/tacos` without defining `app.post('/tacos', ...)`, Express responds with a default **`Cannot POST /tacos`** (404) error.

```javascript
const express = require('express');
const app = express();

// Handles GET requests to /tacos
app.get('/tacos', (req, res) => {
    res.send("GET /tacos response");
});

// Handles POST requests to /tacos
app.post('/tacos', (req, res) => {
    res.send("POST /tacos response");
});

app.listen(3000, () => {
    console.log("ON PORT 3000!");
});
```

---

## 3. Sending GET & POST Requests via HTML Forms

You can test both routes using either an API client like **Postman** or standard HTML `<form>` elements by changing the form's `method` attribute:

```html
<h2>GET Request Form</h2>
<form action="http://localhost:3000/tacos" method="get">
    <input type="text" name="meat" placeholder="Taco filling">
    <input type="number" name="qty" placeholder="Quantity">
    <button>Submit</button>
</form>

<h2>POST Request Form</h2>
<form action="http://localhost:3000/tacos" method="post">
    <input type="text" name="meat" placeholder="Taco filling">
    <input type="number" name="qty" placeholder="Quantity">
    <button>Submit</button>
</form>
```

### Important Form URL Note (`file://` vs. `http://`)
* If you open a standalone `.html` file directly in your browser (using the `file://` protocol), you **must** include the full URL with `http://` in the `action` attribute (`action="http://localhost:3000/tacos"`).
* When your HTML/EJS templates are served directly from your Express server over HTTP, you can use a relative path (`action="/tacos"`).

---

## Key Differences at a Glance

| Feature | `GET` Request (`app.get`) | `POST` Request (`app.post`) |
| :--- | :--- | :--- |
| **Typical Purpose** | Fetching/retrieving data or rendering pages | Submitting data to create or process a resource |
| **Where Form Data Goes** | Appended to the URL as a query string (`?meat=veggie&qty=2`) | Sent inside the HTTP **request body** (not visible in the URL) |
| **Express Access** | `req.query` | `req.body` *(requires body-parsing middleware)* |
