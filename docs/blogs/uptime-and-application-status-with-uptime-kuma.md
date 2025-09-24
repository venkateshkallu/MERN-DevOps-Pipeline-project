---
title: 🚀 Build and Run a MERN Stack Backend with MongoDB and Nodemon
slug: /blogs/mern-backend-setup
date: 2025-07-29
authors: [venkatesh]
tags: [mern, mongodb, nodejs, express, backend, nodemon, docker]
description: A step-by-step guide to configure and run a MERN stack backend server using Express.js, MongoDB, and Nodemon.
---

# 🚀 Build and Run a MERN Stack Backend with MongoDB and Nodemon

In this guide, we’ll walk through setting up and running the backend of a MERN (MongoDB, Express, React, Node) stack project with `nodemon`, `dotenv`, and `mongoose`. We’ll also configure `module-alias` for clean imports and log connections to MongoDB.

---

## 📁 Project Structure

Your project should follow a structure like this:

MERN-Stack/
├── backend/
│ ├── src/
│ │ ├── config/
│ │ │ └── db.js
│ │ ├── routes/
│ │ ├── models/
│ │ ├── utils/
│ │ └── server.js
│ ├── .env
│ ├── package.json
│ └── module-alias.config.js

yaml
Copy
Edit

---

## 🔧 Step 1: Initialize the Node Project

```bash
mkdir -p MERN-Stack/backend
cd MERN-Stack/backend
npm init -y
📦 Step 2: Install Required Dependencies
bash
Copy
Edit
npm install express mongoose dotenv module-alias
npm install --save-dev nodemon
🔗 Step 3: Setup module-alias
In package.json, add the _moduleAliases field:

json
Copy
Edit
"_moduleAliases": {
  "@config": "src/config",
  "@utils": "src/utils",
  "@models": "src/models",
  "@routes": "src/routes"
}
Then create a module-alias.config.js (optional but good for clarity):

js
Copy
Edit
require("module-alias/register");
🌍 Step 4: Create .env File
Create a .env file in the backend root:

env
Copy
Edit
# Server Configuration
PORT=8888

# MongoDB (use local or cloud)
DATABASE=mongodb+srv://mernuser:mernuser@cluster0.mongodb.net/your-db-name?retryWrites=true&w=majority

# JWT Secret
JWT_SECRET=myjwtsecret123

# Logstash (if used)
LOGSTASH_URL=localhost
LOGSTASH_PORT=5044
🛑 Make sure you use the correct database URI.

⚙️ Step 5: Setup MongoDB Connection (src/config/db.js)
js
Copy
Edit
const mongoose = require('mongoose');
const logger = require('console');

const connectDB = async () => {
  try {
    const conn = await mongoose.connect(process.env.DATABASE);
    logger.info("✅ MongoDB connected successfully");
  } catch (err) {
    logger.error("❌ MongoDB connection error. Check your .env DATABASE URL");
    logger.error(`🚫 ${err}`);
    process.exit(1);
  }
};

module.exports = connectDB;
🧠 Step 6: Create src/server.js
js
Copy
Edit
require("dotenv").config();
require("module-alias/register");

const express = require("express");
const connectDB = require("@config/db");
const app = express();

// Middlewares
app.use(express.json());

// Connect to DB
connectDB();

// Routes
app.get("/", (req, res) => {
  res.send("🚀 MERN Backend is Live!");
});

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
  console.log(`🚀 Server running on http://localhost:${PORT}`);
});
🔁 Step 7: Add Nodemon Script
In package.json:

json
Copy
Edit
"scripts": {
  "start": "node -r module-alias/register src/server.js",
  "dev": "nodemon -r module-alias/register src/server.js"
}
Now you can run the backend using:

bash
Copy
Edit
npm run dev
✅ Step 8: Run the Server
bash
Copy
Edit
npx nodemon -r module-alias/register src/server.js
If everything is configured correctly, you’ll see:

bash
Copy
Edit
🚀 Server running on http://localhost:8888
✅ MongoDB connected successfully
🧪 Step 9: Test It
Open http://localhost:8888 in your browser

You should see: "🚀 MERN Backend is Live!"

🐞 Common Errors and Fixes
Error	Fix
DATABASE is undefined	Check your .env and ensure DATABASE is properly set
MongoDB connection error	Validate your MongoDB URI (local or Atlas)
Cannot find module '@config/db'	Ensure module-alias and _moduleAliases are correctly set

🧱 What's Next?
Now that your backend is working:

✅ Add Models and Routes

✅ Connect the React frontend

✅ Add Authentication (JWT)

✅ Dockerize it for deployment

✅ Push to GitHub

🗂 Final Notes
This setup is production-ready with environment separation.

You can easily extend this by adding:

Logging with Winston

Request validation with Joi

API docs with Swagger

Let me know if you'd like the frontend setup blog, Dockerization steps, or deployment guide next!