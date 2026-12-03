# Express.js Study Notes: Serving Static Files (`express.static`)

## 1. What Are Static Files?
When an Express server responds to a browser, it doesn't just send HTML—modern web applications also need to send supporting assets that run or render on the client side:
* **Stylesheets:** `.css` files
* **Client-Side Scripts:** `.js` files meant to execute in the browser (DOM manipulation, events)
* **Media & Fonts:** Images, logos, icons, custom fonts, and audio/video files

Because Express does not expose your server's local folders to the public by default (for security reasons), you must explicitly tell Express which directory of static assets it is allowed to serve.

---

## 2. Setting Up `express.static` Middleware

Express includes a built-in middleware function called `express.static()` that intercepts incoming requests and serves matching static files from a specified directory.

### What is Middleware?
* Registered using `app.use(...)`.
* Runs on **every single incoming request** regardless of the HTTP method (`GET`, `POST`, etc.) or the URL route.
* Acts as a middle layer between receiving a request and sending a final response.

### Basic Configuration (`index.js`)
```javascript
const express = require('express');
const app = express();

// Serve everything inside the "public" directory
app.use(express.static('public'));
```

### Recommended Folder Organization
While you can call `app.use(express.static(...))` multiple times for separate folders (`css/`, `js/`), the standard convention is to group everything inside a single `public/` folder in your project root:

```text
project-folder/
├── index.js
├── public/
│   ├── css/
│   │   └── app.css
│   ├── js/
│   │   └── script.js
│   └── images/
│       └── logo.png
└── views/
    └── subreddit.ejs
```

---

## 3. Referencing Static Assets in EJS Templates

A common beginner mistake is including `/public` in the HTML `href` or `src` path. **Do not include `/public`.**

* `express.static` serves the **contents** of the `public` directory directly at the root URL (`/`), not the folder itself.
* You can verify this by navigating directly to `http://localhost:3000/app.css` in your browser—Express will display the raw CSS file.

### Correct Linking Examples (`subreddit.ejs`)

**If `app.css` is directly inside `public/` (`public/app.css`):**
```html
<head>
    <meta charset="UTF-8">
    <title><%= name %></title>
    <!-- Notice there is NO /public prefix -->
    <link rel="stylesheet" href="/app.css">
</head>
```

**If `app.css` is inside a subfolder (`public/css/app.css`):**
```html
<link rel="stylesheet" href="/css/app.css">
```

---

## 4. Fixing Relative Path Issues with `path.join()`

Just like with the `views` directory, passing a relative string like `'public'` to `express.static('public')` breaks if you start your server from a different working directory.

### The Problem
If your project is inside `Templating_Demo/` and you run the server from one folder above:
```bash
nodemon Templating_Demo/index.js
```
Node looks for a `public/` folder in your *current terminal directory* instead of inside `Templating_Demo/`, causing your CSS and JS files to fail to load (404 Not Found).

### The Solution (`path.join` + `__dirname`)
Use Node's built-in `path` module and the global `__dirname` variable (which always resolves to the absolute directory path where `index.js` lives):

```javascript
const express = require('express');
const path = require('path');
const app = express();

// Always resolves to the exact path of /your-project/public
app.use(express.static(path.join(__dirname, 'public')));
```

---

## 5. Summary Checklist
* [x] Create a `public/` folder in your project root for CSS, client-side JS, and images.
* [x] Require Node's `path` module in `index.js`.
* [x] Register `app.use(express.static(path.join(__dirname, 'public')))` near the top of `index.js`.
* [x] Link assets in EJS templates starting with a forward slash (`/app.css` or `/css/app.css`), omitting `/public`.
