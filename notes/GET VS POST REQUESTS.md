# GET vs. POST HTTP Requests

GET and POST are the two most common HTTP request verbs used when interacting with servers and submitting HTML forms. While using them as intended is a convention rather than a strict technical rule, following these patterns keeps web applications predictable, secure, and scalable.

---

## 1. GET Requests
* **Primary Purpose:** Retrieve or request information/resources from a server (e.g., loading a homepage, viewing a form, searching, filtering, or sorting).
* **Backend Impact:** Should have **no side effects** on the server—no data should be created, updated, or deleted.
* **How Data is Sent:** Appended directly to the URL as a **query string** (e.g., `/tacos?meat=carnitas&qty=3`).
* **Key Characteristics:**
  * **Visible:** Data is exposed in the browser's address bar.
  * **Bookmarkable:** Because parameters live in the URL, the exact request/state can be saved or shared.
  * **Size Limit:** Constrained by browser URL length limits (~2,048 characters).
  * **Data Format:** Limited to text/strings in the query string; does not carry a request body.

### HTML Form Example (GET)
*(Note: `method="GET"` is the default if no method attribute is specified.)*
```html
<h2>GET Request</h2>
<form action="/tacos" method="GET">
  <input type="text" name="meat" placeholder="Meat type">
  <input type="number" name="qty" placeholder="Quantity">
  <button>Submit</button>
</form>
```
*Submitting "carnitas" and `3` navigates to:* `/tacos?meat=carnitas&qty=3`

---

## 2. POST Requests
* **Primary Purpose:** Send or submit data to a server, conventionally to **create** something new (e.g., user registration, submitting a comment, creating a blog post, uploading a photo).
* **How Data is Sent:** Included inside the **request body** (payload) rather than the URL. *(Note: A POST request can still include a query string if needed, though form data goes into the body).*
* **Key Characteristics:**
  * **Hidden from URL:** Data does not appear in the browser's address bar.
  * **Not Bookmarkable:** URL does not contain the submitted state/payload.
  * **No URL Size Limit:** Can send large amounts of data because it is not restricted by URL length.
  * **Flexible Data Formats:** Supports plain text, form data, HTML, files, and structured data like **JSON**.

### HTML Form Example (POST)
```html
<h2>POST Request</h2>
<form action="/tacos" method="POST">
  <input type="text" name="meat" placeholder="Meat type">
  <input type="number" name="qty" placeholder="Quantity">
  <button>Submit</button>
</form>
```
*Submitting "chicken" and `4` sends a request to `/tacos` with the data tucked inside the request body.*

---

## 3. Quick Comparison

| Feature | GET Request | POST Request |
| :--- | :--- | :--- |
| **Main Intent** | Retrieve / read data | Send / create data |
| **Backend Side Effects** | None (safe/read-only) | Modifies state (creates resources) |
| **Where Data Lives** | URL Query String | Request Body (Payload) |
| **Visible in URL?** | Yes | No |
| **Bookmarkable?** | Yes | No |
| **Data Size Limit** | ~2,048 characters (URL limit) | Large payloads allowed |
| **Supported Formats** | Text only (URL-encoded) | Text, JSON, HTML, binary/files, etc. |
