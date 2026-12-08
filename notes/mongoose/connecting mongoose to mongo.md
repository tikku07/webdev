# Installing & Connecting Mongoose

**Topic:** Node.js, MongoDB, Mongoose Setup  
**Tags:** #mongodb #nodejs #mongoose #setup #backend

> [!NOTE]
> **Summary:** To connect a Node.js script to MongoDB, install `mongoose` via npm, ensure the `mongod` server is running in the background, and call `mongoose.connect()` using Promises (`.then()` and `.catch()`) to handle the connection status.

---

## 1. Project Setup & Installation

Before using Mongoose in an Express app, you can test it in isolation inside a standalone JavaScript file:

1. **Initialize the project:**
   ```bash
   npm init -y
   ```
2. **Install Mongoose:**
   ```bash
   npm install mongoose
   ```
3. **Create an entry file:**
   ```bash
   touch index.js
   ```

> [!IMPORTANT]
> Make sure your local MongoDB daemon (`mongod`) is actively running in the background before executing your script.

---

## 2. Connecting to MongoDB

In `index.js`, require Mongoose and pass a connection URI to `mongoose.connect()`.

### Connection URI Breakdown
```text
mongodb://127.0.0.1:27017/movieApp
```
* **`mongodb://`** — The connection protocol.
* **`127.0.0.1`** (or `localhost`) — Your local machine address.
* **`27017`** — The default port for `mongod`.
* **`/movieApp`** — The target database name. *If it doesn't exist yet, MongoDB will create it automatically once data is added.*

---

## 3. Handling Connection Status (Promises vs. Callbacks)

`mongoose.connect()` returns a **Promise**, which is cleaner and preferred over older event-listener callbacks (`db.on('error', ...)`).

### Recommended Connection Template (`index.js`)

```javascript
const mongoose = require('mongoose');

mongoose.connect('mongodb://127.0.0.1:27017/movieApp')
    .then(() => {
        console.log("CONNECTION OPEN!!!");
    })
    .catch(err => {
        console.log("OH NO ERROR!!!!");
        console.log(err);
    });
```

> [!TIP]
> **Modern Mongoose (v6–v9+):** Legacy options like `useNewUrlParser` and `useUnifiedTopology` (seen in older tutorials) have been removed. Passing them in modern versions will throw a `MongoParseError`, so leave the options object out.

---

## 4. Running & Troubleshooting

Run the script from your terminal:
```bash
node index.js
```

* **Expected Behavior:** The terminal prints `CONNECTION OPEN!!!` and the cursor stays active (hanging), indicating an open connection to the database. Press **`Ctrl + C`** to exit.
* **Common Errors:**
  * *Connection Refused:* `mongod` is not running or the port number is incorrect.
  * *ParseError (Invalid port):* Port number exceeds the maximum limit (`65535`).
  * *MongoParseError (option not supported):* Legacy connection options were passed into `mongoose.connect()`.

---

## Next Steps
- [ ] Define a Mongoose **Schema** for movies (`title`, `rating`, `review`)
- [ ] Compile the schema into a **Model**
- [ ] Create and save a new document instance to MongoDB
