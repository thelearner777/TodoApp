
# ToDoApp - REST API

## Project Description

ToDoApp is a RESTful API developed using Node.js, Express.js,
MongoDB, and Mongoose. It allows users to create, retrieve,
update, and delete tasks.

## Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- Postman

## Installation

1. Clone the repository.
2. Open the server directory.
3. Install dependencies:

   npm install

4. Create a .env file inside the server directory.

5. Add the following configuration:

   PORT=5000
   MONGO_URI=mongodb://127.0.0.1:27017/taskdb

6. Start the development server:

   npm run dev

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/tasks | Create a task |
| GET | /api/tasks | Get all tasks |
| GET | /api/tasks/:id | Get one task |
| PATCH | /api/tasks/:id | Update a task |
| DELETE | /api/tasks/:id | Delete a task |

## Filtering

To retrieve completed tasks:

GET /api/tasks?completed=true

To retrieve incomplete tasks:

GET /api/tasks?completed=false

## Server Address

http://localhost:5000

## Database

Database Name: taskdb

Collection Name: tasks

## Postman Collection

The Postman collection is included in the `postman` folder.

Import `ToDoApp API.postman_collection.json` into Postman
to access and test all API endpoints.

## Requirements

- Node.js
- MongoDB
- Postman

Make sure MongoDB is running before starting the API.

## GitHub Repository

Public Repository: https://github.com/thelearner777/TodoApp