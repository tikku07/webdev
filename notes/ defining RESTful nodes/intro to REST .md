# REST & RESTful Principles (Introduction)

**REST** stands for **REpresentational State Transfer**. Introduced by Roy Fielding in his 2000 doctoral dissertation, REST is an **architectural style** (a set of principles and guidelines) for how clients and servers communicate over HTTP.

* **REST:** The overarching set of design principles and constraints.
* **RESTful:** Any web application, API, or routing structure that complies with the principles of REST.

---

## 1. Core Concepts of REST

### Resources
In REST, a **resource** is any entity or piece of data that your server exposes over HTTP (e.g., a `tweet`, `user`, `comment`, `photo`, `product`, or GitHub `gist`). RESTful APIs are designed to let clients perform full **CRUD** operations (**C**reate, **R**ead, **U**pdate, **D**elete) on these resources.

### Key Architectural Constraints
1. **Client-Server Separation:** The client (browser, mobile app, Postman) and the server are decoupled. The server doesn't care *what* kind of client makes the request as long as it follows the HTTP interface.
2. **Statelessness:** Every HTTP request happens in isolation ("in a vacuum"). The server does not remember previous requests; each incoming request must contain all the information needed to understand and process it.
3. **Uniform Interface (Most Important for Routing):** A consistent, predictable URL naming pattern paired with standard **HTTP verbs** (`GET`, `POST`, `PATCH`/`PUT`, `DELETE`) to perform CRUD operations on a resource.

---

## 2. How HTTP Verbs Pair with URLs (The Uniform Interface)

Instead of inventing random URLs for every action (like `/getAllTweets`, `/createNewTweet`, `/deleteTweetById`), RESTful systems reuse the **same resource URLs** and distinguish the action using different **HTTP verbs**.

### Real-World Example: GitHub Gists API
Notice how `/gists` and `/gists/:id` stay consistent while the **HTTP method** changes the operation:

| Action (CRUD) | HTTP Verb | URL Endpoint | Description |
| :--- | :--- | :--- | :--- |
| **Read (All)** | `GET` | `/gists` | Retrieve a list of all gists |
| **Create** | `POST` | `/gists` | Create a new gist |
| **Read (One)** | `GET` | `/gists/:id` | Retrieve details for one specific gist |
| **Update** | `PATCH` *(or `PUT`)* | `/gists/:id` | Update an existing gist |
| **Delete** | `DELETE` | `/gists/:id` | Delete a specific gist |

---

## 3. Common HTTP Verbs Overview

* **`GET`**: Retrieve/read data without modifying anything on the server.
* **`POST`**: Submit new data to create a new resource.
* **`PATCH`**: Partially update/modify an existing resource (like applying a "patch" to fix or edit part of it).
* **`PUT`**: Replace an entire existing resource with a new version.
* **`DELETE`**: Remove/destroy an existing resource.

---

## Key Takeaways
1. **REST** is not a library, package, or rigid standard—it is a widely adopted set of architectural guidelines for client-server communication.
2. **RESTful routing** maps **CRUD operations** to consistent resource URLs (`/resource` and `/resource/:id`) combined with standard **HTTP verbs** (`GET`, `POST`, `PATCH`, `DELETE`).
3. Using the same endpoint with different HTTP methods keeps APIs predictable across any client (web browser, mobile app, or Postman).
