# 🔐 MERN Auth Starter

> A learning project for **user registration and login** with the MERN stack (MongoDB, Express, React, Node.js).

**Status:** Learning project (2023)

## ✨ Features

- User model with hashed passwords (`bcrypt`)
- Register / login API with **JWT** authentication
- MongoDB connection with Mongoose
- React + Vite + Tailwind CSS frontend

## 🛠️ Tech stack

MongoDB · Express · React · Node.js · Mongoose · JWT · Tailwind CSS

## ▶️ Run locally

```bash
git clone https://github.com/satyendraprajapati/mearn_project.git
cd mearn_project/Api

# create a .env file with your OWN values (never commit it):
#   PORT=3000
#   DB_URI=<your MongoDB connection string>
#   JWT_SECRET=<a long random string>
npm install
npm run dev

# frontend (new terminal)
cd FrontEnd
npm install
npm run dev
```

## 📁 Structure

```text
Api/
├── DB/            # database connection
├── controllers/   # register / login logic
├── models/        # User model
├── routes/        # user routes
├── utils/
├── index.js       # server entry
└── FrontEnd/      # React + Vite app
```

---

**Author:** [Satyendra Prajapati](https://github.com/satyendraprajapati)
