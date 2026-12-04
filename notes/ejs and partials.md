# EJS Partials (Includes)

## What are Partials?
**Partials** (officially called **includes** in EJS) are reusable sub-templates that can be embedded inside full page templates. 

* **Purpose:** Reduces code duplication and keeps templates **DRY** (*Don't Repeat Yourself*).
* **Common Use Cases:** `<head>` tags (CSS/JS imports), navigation bars, and footers.
* **Benefit:** Updating a shared asset (e.g., changing a Bootstrap file path or adding a nav link) only requires editing **one** partial file instead of every individual template.

---

## Project Structure
While not strictly required, it is best practice to separate partial sub-templates from full page views by placing them in a `partials/` subdirectory inside `views/`:

```text
views/
├── partials/
│   ├── head.ejs
│   ├── navbar.ejs
│   └── footer.ejs
├── home.ejs
├── random.ejs
├── subreddit.ejs
└── notfound.ejs
```

---

## Syntax: Including a Partial
To insert a partial into a template, use the unescaped output tag `<%- %>` along with the `include()` function.

```ejs
<%- include('partials/head') %>
```

> **Note:** Paths passed to `include()` are relative to the template calling it, and the `.ejs` extension can be omitted.

---

## Practical Implementation

### 1. `views/partials/head.ejs`
Contains the document setup, stylesheets, scripts, and the opening `<body>` tag.
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Site</title>
    <link rel="stylesheet" href="/css/bootstrap.min.css">
    <script src="/js/jquery.js"></script>
    <script src="/js/bootstrap.min.js"></script>
</head>
<body>
```

### 2. `views/partials/navbar.ejs`
Contains the reusable navigation bar markup (kept separate from `head.ejs` so it remains optional per page).
```html
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
    <!-- Navbar content -->
</nav>
```

### 3. `views/partials/footer.ejs`
Contains the page footer and closes out the `<body>` and `<html>` tags opened in `head.ejs`.
```html
    <footer>
        <p>This is the footer.</p>
    </footer>
</body>
</html>
```

### 4. Using Partials in a Full Template (`views/home.ejs`)
With the boilerplate abstracted away, individual views only need to include the partials and focus on page-specific content.
```ejs
<%- include('partials/head') %>
<%- include('partials/navbar') %>

<h1>Home Page</h1>
<p>Welcome to the site!</p>

<%- include('partials/footer') %>
```

---

## Important Caveat: Variables in Partials
If a partial references a dynamic EJS variable (e.g., `<title><%= title %></title>` inside `head.ejs`), **every route** that renders a template using that partial must pass that variable in `res.render()`, or EJS will throw a `ReferenceError`.
