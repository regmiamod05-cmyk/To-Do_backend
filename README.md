# To-Do Server

A REST API for managing to-do tasks, built with Node.js, Express, and MongoDB.

## Features

- Create, read, update, and delete tasks
- Filter tasks by completion status
- MongoDB persistence with Mongoose
- JSON request and response bodies
- Centralized API error handling

## Requirements

- Node.js
- MongoDB
- npm

## Installation

```bash
npm install
```

Create a `.env` file in the project root and set your MongoDB connection string:

```env
MONGO_URI=mongodb://localhost:27017/todo
```

## Running the Server

Start the server normally:

```bash
npm start
```

Start the server with automatic restarts during development:

```bash
npm run dev
```

The default server URL is `http://localhost:5003`.

## API Endpoints

Base URL: `/api/tasks`

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Get all tasks |
| `GET` | `/?completed=true` | Get completed tasks |
| `GET` | `/?completed=false` | Get incomplete tasks |
| `GET` | `/:id` | Get a task by ID |
| `POST` | `/` | Create a task |
| `PUT` | `/:id` | Update a task |
| `DELETE` | `/:id` | Delete a task |

The base API route is available at `http://localhost:5003/api/tasks`.

## Task Format

```json
{
  "title": "Finish project",
  "description": "Complete the final implementation",
  "isCompleted": false,
  "dueDate": "2026-12-31"
}
```

### Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | String | Yes | Task title, maximum 100 characters |
| `description` | String | No | Additional task details |
| `isCompleted` | Boolean | No | Defaults to `false` |
| `dueDate` | Date | No | Optional task due date |

## Example Requests

Create a task:

```bash
curl -X POST http://localhost:5003/api/tasks ^
  -H "Content-Type: application/json" ^
  -d "{\"title\":\"Finish project\",\"description\":\"Complete the implementation\",\"isCompleted\":false}"
```

Get all tasks:

```bash
curl http://localhost:5003/api/tasks
```

Update a task:

```bash
curl -X PUT http://localhost:5003/api/tasks/TASK_ID ^
  -H "Content-Type: application/json" ^
  -d "{\"isCompleted\":true}"
```

Delete a task:

```bash
curl -X DELETE http://localhost:5003/api/tasks/TASK_ID
```

## Responses

- `201` is returned after creating a task or successfully retrieving the task list.
- `200` is returned for successful reads, updates, and deletes.
- `404` is returned when a requested task does not exist.
- `500` is returned for unexpected server errors.