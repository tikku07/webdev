# Express.js Study Notes: Serving Bootstrap & Multiple Static Assets

## 1. Organizing Multiple Static Assets (`public/`)
When integrating third-party libraries (like Bootstrap and jQuery) alongside your own files, organize your `public/` directory into logical subfolders (`css/`, `js/`, `images/`).

### Directory Structure
```text
Bootstrap_Demo/
├── index.js
├── data.json
├── public/
│   ├── css/
│   │   └── bootstrap.min.css
│   └── js/
│       ├── jquery.js
│       └── bootstrap.min.js
└── views/
    └── subreddit.ejs
```

### Server Configuration (`index.js`)
Express serves the entire contents—including all subdirectories—of whatever folder you pass to `express.static()`:
```javascript
const express = require('express');
const path = require('path');
const app = express();

app.use(express.static(path.join(__dirname, 'public')));
```

---

## 2. Linking Subdirectory Assets in EJS

Because `public/` is mapped to the root URL (`/`), any subfolders inside `public/` become part of the URL path, while `public` itself is omitted:

| Local File Path | URL Path in HTML (`href` / `src`) |
| :--- | :--- |
| `public/css/bootstrap.min.css` | `/css/bootstrap.min.css` |
| `public/js/jquery.js` | `/js/jquery.js` |
| `public/js/bootstrap.min.js` | `/js/bootstrap.min.js` |

### Script Loading Order Matters (Bootstrap 4 + jQuery)
If you use Bootstrap 4's compiled JavaScript (`bootstrap.min.js`), it depends on **jQuery** for interactive components like collapsing navbars, modals, and dropdowns.
* **Rule:** Always load `jquery.js` **before** `bootstrap.min.js`. Loading Bootstrap first throws a console error (`Bootstrap's JavaScript requires jQuery`).
* *(Note: Bootstrap 5 removed the jQuery dependency and uses `bootstrap.bundle.min.js` instead, though the same `express.static` serving principles apply.)*

### Complete HTML Head & Scripts (`views/subreddit.ejs`)
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><%= name %></title>
    <!-- Load Bootstrap CSS -->
    <link rel="stylesheet" href="/css/bootstrap.min.css">
    <!-- Load jQuery FIRST, then Bootstrap JS -->
    <script src="/js/jquery.js"></script>
    <script src="/js/bootstrap.min.js"></script>
</head>
<body>
    <!-- Page content here -->
</body>
</html>
```

---

## 3. Building & Wiring a Bootstrap Navbar

When copying a Bootstrap component (such as a responsive `<nav class="navbar">`) into an EJS template, update the placeholder `href="#"` attributes so they point to your Express routes.

### Example Navbar (`views/subreddit.ejs`)
```html
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
  <a class="navbar-brand" href="/">Express Demo</a>
  <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav">
    <span class="navbar-toggler-icon"></span>
  </button>
  <div class="collapse navbar-collapse" id="navbarNav">
    <ul class="navbar-nav">
      <li class="nav-item">
        <a class="nav-link" href="/">Home</a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="/rand">Random</a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="/r/chickens">Chickens</a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="/r/soccer">Soccer</a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="/r/mightyharvest">Mighty Harvest</a>
      </li>
    </ul>
  </div>
</nav>

<!-- Wrap main content in a Bootstrap container for cleaner margins -->
<div class="container">
    <h1>Browsing The <%= name %> subreddit</h1>
    <h2><%= description %></h2>
    <p><%= subscribers %> Total Subscribers</p>
    <hr>
    <!-- Post loop goes here -->
</div>
```

---

## 4. Key Takeaways & Next Steps
* **Verifying JS Functionality:** Resize the browser window to mobile width and click the hamburger toggle button. If the drawer opens and closes smoothly, your static JS files are served and ordered properly.
* **Local vs. CDN:** Serving downloaded `.min.css` and `.min.js` files from `public/` works offline and demonstrates how Express serves local assets, though using a CDN is also valid in production.
* **The Repetition Problem (Preview of Partials):** Right now, the `<head>` and `<nav>` only exist inside `subreddit.ejs`. Rather than copy-pasting the same HTML boilerplate across every template (`home.ejs`, `random.ejs`, `notfound.ejs`), **EJS Partials** allow you to extract shared code into reusable snippets.
