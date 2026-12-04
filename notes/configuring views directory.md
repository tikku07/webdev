# Configuring the Express `views` Directory

## The Problem: Running from Different Directories
By default, Express looks for a `views` folder inside your **current working directory** (`process.cwd()`), which is wherever you ran the `node` or `nodemon` command from—not necessarily where your main application file (`index.js`) lives.

* **Works:** Running `nodemon index.js` from inside the project folder (`Templating_Demo/`). Express looks in `Templating_Demo/views`.
* **Fails:** Running `nodemon Templating_Demo/index.js` from one folder up (`Express_Templating/`). Express looks in `Express_Templating/views` and throws an error:
  > `Error: Failed to lookup view "home.ejs" in the views directory`

---

## The Solution: Using `path` and `__dirname`
To ensure your app finds the `views` folder regardless of where you start the server from, explicitly set the `views` path relative to `index.js`.

### Code Setup
```javascript
const express = require('express');
const path = require('path'); // Built-in Node.js module
const app = express();

// Set the view engine to EJS (allows omitting '.ejs' in res.render)
app.set('view engine', 'ejs');

// Set the views directory relative to the location of index.js
app.set('views', path.join(__dirname, '/views'));
```

---

## Key Concepts

* **`process.cwd()`**: Returns the current working directory where the Node process was launched. (Default behavior for Express views).
* **`__dirname` (dunder dirname)**: A global variable in Node.js that always resolves to the absolute directory path where the currently executing script (`index.js`) is located, regardless of where it was run from.
* **`path` module**: A built-in Node.js utility module for handling and transforming file and directory paths across different operating systems.
* **`path.join()`**: Takes multiple path segments and safely joins/normalizes them into a single valid path string (e.g., combining `__dirname` and `'/views'`).
* **Custom Folder Names**: While `/views` is standard, `app.set('views', ...)` allows you to point Express to a differently named folder (like `/templates`) if desired.
