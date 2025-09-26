# Node Express REST CRUD Demo

This is a simple **REST API + CRUD Project** built using **Node.js, Express, and EJS**.  
It is my **first step into backend development** and REST APIs, created while following along with Shraddha Ma’am's lectures in the **Delta Batch (FSD)**.  

The project is not a big production-level app, but a **beginner-friendly implementation** to understand how REST APIs and CRUD operations work.  
I have tried to implement everything step by step and learnt a lot during the process.  

---

## 🚀 Features
- **Create Post** – Add a new post with username and content  
- **Read Posts** – View all posts or a single post in detail  
- **Update Post** – Edit an existing post  
- **Delete Post** – Remove a post  
- **Templating** – Dynamic rendering using **EJS**  
- **Middleware** – Used `express.urlencoded` and `method-override`  
- **Unique IDs** – Generated using `uuid`  

---

## 📂 Project Structure
```plaintext
REST_CLASS/
│   index.js
│   package.json
│   package-lock.json
│
├───node_modules
├───public
│       style.css
└───views
        index.ejs
        new.ejs
        edit.ejs
        show.ejs
```
---

## ⚙️ Installation & Setup

### Clone the repository
git clone https://github.com/AkkySharma525/WebDevLearnings-node-express-rest-crud.git

### Navigate to the project folder
cd REST_CLASS

### Install dependencies
npm install

### Start the server with nodemon
nodemon index.js

### Open in browser
http://localhost:8080/posts

---

## 🛠️Tech Stack
- Node.js
- Express.js
- EJS (Embedded JavaScript Templates)
- Method-Override
- UUID

---

## 🙌 Learnings
- Basics of Express server setup
- Handling GET, POST, PATCH, DELETE routes
- Using EJS templates for dynamic pages
- Applying method-override to support PATCH & DELETE from HTML forms
- Understanding how REST APIs work in practice
  
---

## 👤 Author
**Akshit Sharma**
