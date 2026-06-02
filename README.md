# Notes API - Search Assignment

A production-grade REST API built with **Node.js**, **Express 5**, and **MongoDB (Mongoose 9)**. Implements complete CRUD operations, MongoDB `$regex` search, filtering, sorting, pagination, and a master query endpoint combining all concepts in a single API call.

## Live Deployment

**Base URL:** [https://search-assignment-pfi4.onrender.com](https://search-assignment-pfi4.onrender.com)

## Postman Documentation

[https://documenter.getpostman.com/view/50839472/2sBXwpNr4p](https://documenter.getpostman.com/view/50839472/2sBXwpNr4p)

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express 5
- **Database:** MongoDB (Mongoose 9)
- **Architecture:** MVC

## Folder Structure

```
notes-app/
├── src/
│   ├── config/
│   │   └── db.js
│   ├── models/
│   │   └── note.model.js
│   ├── controllers/
│   │   └── note.controller.js
│   ├── routes/
│   │   └── note.routes.js
│   ├── middlewares/
│   ├── app.js
│   └── index.js
├── .env
├── .env.example
└── package.json
```

## Mongoose Schema

| Field      | Type    | Default       | Description            |
|------------|---------|---------------|------------------------|
| title      | String  | — (required)  | Note title             |
| content    | String  | — (required)  | Note content           |
| category   | String  | `personal`    | `work`, `personal`, or `study` |
| isPinned   | Boolean | `false`       | Pin status             |
| timestamps | —       | `true`        | createdAt, updatedAt   |

## Endpoints

### CRUD

| Method | Endpoint             | Status | Description            |
|--------|----------------------|--------|------------------------|
| POST   | `/api/notes`         | 201    | Create a note          |
| POST   | `/api/notes/bulk`    | 201    | Create multiple notes  |
| GET    | `/api/notes`         | 200    | Get all notes          |
| GET    | `/api/notes/:id`     | 200    | Get note by ID         |
| PUT    | `/api/notes/:id`     | 200    | Full replace           |
| PATCH  | `/api/notes/:id`     | 200    | Partial update         |
| DELETE | `/api/notes/:id`     | 200    | Delete a note          |
| DELETE | `/api/notes/bulk`    | 200    | Delete multiple notes  |

### Search

| Method | Endpoint                         | Description                  |
|--------|----------------------------------|------------------------------|
| GET    | `/api/notes/search?q=`           | Search by title              |
| GET    | `/api/notes/search/content?q=`   | Search by content            |
| GET    | `/api/notes/search/all?q=`       | Search title + content       |

### Two Concepts Combined

| Method | Endpoint                                | Concepts                      |
|--------|-----------------------------------------|-------------------------------|
| GET    | `/api/notes/filter-sort`                | Filter + Sort                 |
| GET    | `/api/notes/filter-paginate`            | Filter + Paginate             |
| GET    | `/api/notes/sort-paginate`              | Sort + Paginate               |
| GET    | `/api/notes/search-filter`              | Search + Filter               |

### Three Concepts Combined

| Method | Endpoint                                | Concepts                      |
|--------|-----------------------------------------|-------------------------------|
| GET    | `/api/notes/search-sort-paginate`       | Search + Sort + Paginate      |
| GET    | `/api/notes/filter-sort-paginate`       | Filter + Sort + Paginate      |

### Master Endpoint

| Method | Endpoint                  | Concepts                                    |
|--------|---------------------------|---------------------------------------------|
| GET    | `/api/notes/query`        | Search + Filter + Sort + Paginate           |

## Response Format

```json
{
  "success": true,
  "message": "Notes fetched successfully",
  "data": [],
  "count": 15,
  "pagination": {
    "total": 15,
    "page": 1,
    "limit": 10,
    "totalPages": 2,
    "hasNextPage": true,
    "hasPrevPage": false
  }
}
```

## HTTP Status Codes

| Code | When                        |
|------|-----------------------------|
| 200  | Successful GET, PUT, PATCH, DELETE |
| 201  | Successful POST              |
| 400  | Missing fields, invalid param, empty body |
| 404  | Note not found               |
| 500  | Server or database error     |

## Setup

```bash
git clone <repo-url>
cd search-assignment
npm install

# Add your MongoDB URI to .env
MONGO_URI=mongodb+srv://<user>:<pass>@cluster.mongodb.net/notes-db
PORT=5000

npm run dev
```
