# 🔐 Auth – Full Stack Authentication Web App

A full-stack authentication web application built using modern web technologies.
It allows users to **register, login, and access protected routes** securely.

The project demonstrates how authentication systems work in real-world web apps using a **Node.js backend and React frontend**.

---

# 🚀 Features

* 🔑 User Registration
* 🔐 User Login Authentication
* 🔒 Protected Routes
* 🧾 Secure password storage
* 🌐 REST API based authentication
* ⚡ Fast frontend powered by Vite
* 🗄️ MongoDB database integration

---

# 🛠️ Tech Stack

### Frontend

* React
* Vite
* JavaScript
* Axios
* CSS

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose

### Authentication

* JWT (JSON Web Tokens)
* Password hashing (bcrypt)

---

# 📂 Project Structure

```
Auth/
│
├── client/          # React frontend
│
├── server/          # Node.js backend
│
├── server.js        # Backend entry point
│
├── package.json
│
└── README.md
```

---

# ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/ManishAnand05/Auth.git
cd Auth
```

---

# 📦 Install Dependencies

### Backend

```bash
npm install
```

### Frontend

```bash
cd client
npm install
```

---

# ▶️ Running the Application

### Start Backend Server

```bash
npm run server
```

Output:

```
Server started on PORT:4000
Database Connected
```

---

### Start Frontend

```bash
cd client
npm run dev
```

Output:

```
VITE v7.x ready
Local: http://localhost:5173/
```

---

# 🌐 Application URLs

Frontend

```
http://localhost:5173
```

Backend

```
http://localhost:4000
```

---

# 🔑 Environment Variables

Create a `.env` file in the server directory:

```
PORT=4000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

---

# 📌 API Endpoints

### Register

```
POST /api/auth/register
```

Body:

```json
{
  "name": "Manish",
  "email": "manish@example.com",
  "password": "password123"
}
```

---

### Login

```
POST /api/auth/login
```

Body:

```json
{
  "email": "manish@example.com",
  "password": "password123"
}
```

---

# 📸 Screenshots

You can add screenshots of:

* Login page
* Signup page
* Dashboard

Example:

```
/screenshots/login.png
/screenshots/signup.png
```

---

# 🧑‍💻 Author

**Manish Anand**

* GitHub:
  [https://github.com/ManishAnand05](https://github.com/ManishAnand05)

---

# ⭐ Contributing

Pull requests are welcome.
For major changes, please open an issue first to discuss what you would like to change.

---

# 📜 License

This project is licensed under the MIT License.

