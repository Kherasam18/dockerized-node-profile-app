# 🐳 Dockerized Node.js Profile App

A simple **Node.js + Express + MongoDB** web application containerized using **Docker**.  
It serves a user profile page where you can **view** and **update** profile details in real time through REST APIs.

---

## 🧠 Features

- View user profile (name, email, interests)
- Update user details via a form
- Persistent data storage in MongoDB
- Serves profile image from local file system
- Fully containerized using Docker

---

## 🗂️ Project Structure

.

├── Dockerfile

├── server.js

├── index.html

├── package.json

├── images/

│ └── profile-1.jpg

└── README.md


---

## ⚙️ Setup Instructions

### 🪶 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

### 🧱 2. Build the Docker Image

```bash
docker build -t node-profile-app .
```

### 🚀 3. Run the Container

Make sure MongoDB is running locally or via Docker.
You can either use your local MongoDB or spin one up in Docker.

Option A — Use Local MongoDB

```bash
docker run -p 3000:3000 \
  -e MONGO_URL="mongodb://admin:Samkhera18@localhost:27017" \
  node-profile-app
```

Option B — Use Dockerized MongoDB (Recommended)

Start a MongoDB container:

```bash
docker run -d \
  --name mongo \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=Samkhera18 \
  mongo
```

Then start the Node.js container and link it to MongoDB:

```bash
docker run -d \
  -p 3000:3000 \
  --name node-profile-app \
  --link mongo \
  -e MONGO_URL="mongodb://admin:Samkhera18@mongo:27017" \
  node-profile-app
```

---

## 🌐 Access the Application

Once the container is running, open your browser and go to:

👉 http://localhost:3000

You’ll see the User Profile Page, which loads data from MongoDB and allows updates.

---

## 🧩 API Endpoints

| Method | Endpoint           | Description                                   |
| ------ | ------------------ | --------------------------------------------- |
| `GET`  | `/`                | Serves the static profile page (`index.html`) |
| `GET`  | `/get-profile`     | Fetches the user profile from MongoDB         |
| `POST` | `/update-profile`  | Updates user profile data                     |
| `GET`  | `/profile-picture` | Serves user profile image                     |

---

## 🧾 Dockerfile Overview

```bash
FROM node:18

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install
RUN npm install -g nodemon

COPY . .

EXPOSE 3000

CMD ["nodemon", "server.js"]
```

Uses Node.js 18 as base image

Installs dependencies and nodemon globally

Exposes port 3000

Runs the app using nodemon for live reload

---

## 🛠️ Tech Stack

Node.js – Backend runtime

Express.js – Server framework

MongoDB – NoSQL database

Docker – Containerization

---

## 👨‍💻 Author

Sam Khera
