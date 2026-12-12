# Express: RESTful Routing Blueprint (CRUD Pattern)

To implement RESTful principles in an Express application, we pick a **pluralized resource name** (such as `/comments`) as our base URL and combine it with different **HTTP verbs** (`GET`, `POST`, `PATCH`, `DELETE`) and `:id` parameters to expose full **CRUD** functionality.

> **Important Note:** While REST itself is an architectural style rather than one strict set of URL rules, this pattern (popularized by frameworks like Ruby on Rails) is an industry-standard, REST-compliant convention used across modern web apps and APIs.

---

## The RESTful CRUD Blueprint (`/comments`)

| Route Name | HTTP Verb | URL Path | CRUD Operation | Purpose / Description |
| :--- | :--- | :--- | :--- | :--- |
| **Index** | `GET` | `/comments` | **R**ead (All) | Display/list all comments |
| **Create** | `POST` | `/comments` | **C**reate | Create a new comment on the server |
| **Show** | `GET` | `/comments/:id` | **R**ead (One) | Display details for one specific comment using its unique ID |
| **Update** | `PATCH` *(or `PUT`)* | `/comments/:id` | **U**pdate | Update/modify one specific comment using its unique ID |
| **Destroy** | `DELETE` | `/comments/:id` | **D**elete | Remove/delete one specific comment using its unique ID |

*(Note: When building browser-based web apps with HTML forms, we also add two helper `GET` routes—**New** at `GET /comments/new` and **Edit** at `GET /comments/:id/edit`—to render the HTML forms used to submit data to the `Create` and `Update` routes.)*

---

## Why This Pattern Works So Well

1. **Predictable, Pluralized Base URL (`/comments`):**
   * Everything related to the `comment` resource starts with `/comments`.
   * Instead of messy, inconsistent URLs like `/getAllComments`, `/makeNewComment`, or `/deleteCommentById`, the URL stays clean and uniform.
2. **Same Path, Different Verbs = Different Actions:**
   * `GET /comments` vs. `POST /comments` share the exact same path, distinguished strictly by the HTTP method.
   * `GET /comments/:id`, `PATCH /comments/:id`, and `DELETE /comments/:id` all target a single specific resource by its unique identifier (`:id`), performing different actions based on the verb.
3. **Unique Identifiers (`:id`):**
   * Every individual item needs a unique ID (e.g., a numeric ID, a UUID, or a MongoDB `_id`) so `Show`, `Update`, and `Destroy` routes know which exact record to target.

---

## Pseudocode Outline (`index.js`)

Before connecting a real database like MongoDB, we can prototype this entire RESTful pattern in Express using a simple in-memory JavaScript array of comment objects (`{ id, username, text }`):

```javascript
// GET    /comments          - List all comments        (Index)
// POST   /comments          - Create a new comment     (Create)
// GET    /comments/:id      - Get one comment by ID    (Show)
// PATCH  /comments/:id      - Update one comment       (Update)
// DELETE /comments/:id      - Delete one comment       (Destroy)
```
