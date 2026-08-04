<img width="1898" height="912" alt="image" src="https://github.com/user-attachments/assets/55291763-4c75-4a87-a2fa-51bda5ab1a24" />

# Task API

A simple RESTful CRUD API built using **Node.js** and **Express.js**. This project allows users to create, read, update, and delete tasks using HTTP requests. The API uses in-memory storage, so all data is lost when the server restarts.

---

## Features

- Create a task
- Get all tasks
- Get a task by ID
- Update a task
- Delete a task
- Input validation
- Swagger UI documentation

---

## Technologies Used

- Node.js
- Express.js
- Swagger UI Express

---

## Installation

Clone the repository:

```bash
git clone https://github.com/HardikArora0843/Assessment-Backend-W2.git
```

Go to the project folder:

```bash
cd Assessment-Backend-W2
```

Install dependencies:

```bash
npm install
```

---

## Run the Project

Development mode:

```bash
npm run dev
```

Production mode:

```bash
npm start
```

The server runs at:

```
http://localhost:3000
```

Swagger UI:

```
http://localhost:3000/docs
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | / | API information |
| GET | /health | Server health |
| GET | /tasks | Get all tasks |
| GET | /tasks/:id | Get task by ID |
| POST | /tasks | Create task |
| PUT | /tasks/:id | Update task |
| DELETE | /tasks/:id | Delete task |

---

## Sample cURL Request

Create a task:

```bash
curl -i -X POST http://localhost:3000/tasks ^
-H "Content-Type: application/json" ^
-d "{\"title\":\"Buy milk\"}"
```

Example Response:

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
    "id":4,
    "title":"Buy milk",
    "done":false
}
```

---

## Swagger Documentation

Open:

```
http://localhost:3000/docs
```

Use the **Try it out** button to test every endpoint.

---

## Project Structure

```
Assessment-Backend-W2
│
├── node_modules
├── index.js
├── openapi.json
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

---

## Notes

- This API stores data in memory.
- Restarting the server resets all tasks.
- No database is used in this version.

---

## Author

Hardik Arora
