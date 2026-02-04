# Node.js Knowledge Base Application

A simple, full-stack **Node.js web application** that allows users to create, manage, and organize notes/articles through a clean web interface.

This project demonstrates core **backend development skills** including routing, authentication, CRUD operations, and server-side rendering.

---

## 🚀 Tech Stack

- **Backend:** Node.js, Express.js  
- **Frontend:** EJS (Server-Side Rendering), HTML, CSS  
- **Database:** MongoDB (Mongoose ODM)  
- **Authentication:** Session-based authentication  
- **Tools:** Git, npm

---

## 📌 Features

- User registration and login (authentication)
- Create, read, update, and delete notes/articles
- Secure routes accessible only to authenticated users
- Server-side rendered pages using EJS templates
- MongoDB integration for persistent data storage
- Clean MVC-style project structure

---

## 🗂️ Project Structure

nodekb/
│── config/ # Database and authentication configuration
│── models/ # Mongoose schemas
│── routes/ # Express routes
│── views/ # EJS templates (frontend)
│── public/ # Static assets (CSS)
│── app.js # Main application entry point

---

## ⚙️ How It Works (Backend Flow)

1. **Client Request:** User interacts with the website via browser.
2. **Routing:** Express routes handle incoming HTTP requests.
3. **Middleware:** Authentication and validation middleware process requests.
4. **Database:** MongoDB stores and retrieves user and note data.
5. **Response:** Server renders EJS templates and sends HTML to the client.

This ensures a clean **request–response lifecycle**.

---

## 🧪 CRUD Operations

- **Create:** Add new notes/articles
- **Read:** View existing notes
- **Update:** Edit notes
- **Delete:** Remove notes

Each operation is handled via Express routes connected to MongoDB models.

---

## 🔐 Authentication

- Session-based login and registration
- Passwords stored securely
- Protected routes to prevent unauthorized access

---

## ▶️ Running the Project Locally

### Prerequisites
- Node.js
- MongoDB (local or cloud)

### Steps
```bash
git clone https://github.com/bradtraversy/nodekb.git
cd nodekb
npm install
npm start
