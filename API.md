
---

# RESTful API & REST Architecture

> [!info] What is an API?
> An **API (Application Programming Interface)** is a way for one software to communicate with another. 
> In web applications, the [[Frontend]] uses APIs to request or send data to the [[Backend]], and the backend responds with the required data, usually in [[JSON]] format.

---

## What is REST?

**REST** stands for **Representational State Transfer**. 

It is an architectural style used to build web services that allow the frontend and backend to communicate using [[HTTP]] (Hypertext Transfer Protocol).

## What is a RESTful API?

A **RESTful API** is simply an API that strictly follows the principles of REST. It provides a standardized way for a client (like a [[React]] frontend) to communicate with a server (like a [[Node.js]] backend).

### Core HTTP Methods

In a RESTful architecture, communication is driven by standard HTTP methods. These methods map directly to **CRUD** (Create, Read, Update, Delete) operations:

| HTTP Method | Action | Description | CRUD Operation |
| :--- | :--- | :--- | :--- |
| **`GET`** | 📖 **Read** | Retrieve data from the server. | **R**ead |
| **`POST`** | ✍️ **Create** | Send new data to the server to create a resource. | **C**reate |
| **`PUT`** | 🔄 **Update** | Send data to update an existing resource on the server. | **U**pdate |
| **`DELETE`** | 🗑️ **Delete** | Remove a specific resource from the server. | **D**elete |

> [!tip] Pro Tip for REST
> While `PUT` is used to update data, it technically *replaces* the entire resource. If you only want to partially update a resource, the `PATCH` method is often used in modern RESTful APIs.

---

### 🔗 Related Notes
- [[JSON]] - The standard data format for API responses
- [[HTTP Status Codes]] - How the backend tells the frontend if a request succeeded
- [[React]] - Common frontend library used as the REST client
- [[Node.js]] - Common backend runtime used to build the REST server
- [[CRUD Operations]] - The fundamental concepts behind the HTTP methods
