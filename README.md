# 🚀 User Management Dashboard (Full Stack)

![Node.js](https://img.shields.io/badge/Node.js-18+-green)
![Express](https://img.shields.io/badge/Express.js-Backend-blue)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

A clean and simple **Full Stack Web Application** to manage users with **Add, Search, View, and Delete** functionality.

---

## ✨ Features

* ➕ Add new users
* 🔍 Search users (case-insensitive)
* 📋 View all users
* ❌ Delete users
* ⚡ Fast & responsive UI
* 🔗 MongoDB Atlas integration

---

## 🛠️ Tech Stack

**Frontend**

* HTML5
* CSS3
* JavaScript

**Backend**

* Node.js
* Express.js

**Database**

* MongoDB Atlas
* Mongoose

---

## 📁 Project Structure

```
project-folder/
│
├── server.js
├── dashboard.html
├── .env
├── package.json
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone Repo

```
git clone https://github.com/your-username/user-dashboard.git
cd user-dashboard
```

### 2️⃣ Install Dependencies

```
npm install
```

### 3️⃣ Setup Environment Variables

Create `.env` file:

```
MONGO_URI=your_mongodb_connection_string
```

### 4️⃣ Run Server

```
node server.js
```

Server runs on:

```
http://localhost:3000
```

### 5️⃣ Open Frontend

Open:

```
dashboard.html
```

---

## 🔗 API Endpoints

| Method | Endpoint          | Description   |
| ------ | ----------------- | ------------- |
| POST   | /users            | Create user   |
| GET    | /users            | Get all users |
| GET    | /users?name=vinay | Search users  |
| DELETE | /users/:id        | Delete user   |

---

## 🚀 Deployment (Render)

1. Push project to GitHub
2. Go to Render → New Web Service
3. Connect your repo
4. Add Environment Variable:

```
MONGO_URI=your_connection_string
```

5. Deploy 🎉

---

## 💼 Resume Description

Built a Full Stack User Management Dashboard using Node.js, Express, and MongoDB with REST APIs, CRUD operations, and real-time search functionality.

---

## 💡 Future Improvements

* ✏️ Update/Edit user
* 🔐 Authentication (JWT)
* ⚛️ React frontend
* 🌐 Live hosting with custom domain

---

## 🙌 Author

**Vinay**
B.Tech CSE Student 💻

---

## ⭐ Support

If you like this project:

* ⭐ Star the repo
* 🍴 Fork it
* 🚀 Improve it

---

## 📌 Note

This project is created for **learning full stack development** and demonstrates real-world CRUD operations using modern technologies.

---
