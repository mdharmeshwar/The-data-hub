# The Data Hub

The Data Hub is a simple RESTful API built with Node.js and Express for Sprint 09. It demonstrates basic Express routing, middleware, JSON request handling, and in-memory CRUD operations for blog posts.

## Technologies

- Node.js
- Express
- JavaScript

## Installation

```bash
npm install
```

## Running locally

```bash
npm start
```

The server runs on port 5000.

## API Endpoints

### Posts

- GET /posts
- GET /posts/:id
- POST /posts
- PUT /posts/:id
- DELETE /posts/:id

### Authentication

- POST /login

## Example Requests

### Create a post

```bash
curl -X POST http://localhost:5000/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"Hello","content":"This is a test post"}'
```

### Login

```bash
curl -X POST http://localhost:5000/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password123"}'
```

## Example Responses

### Create post response

```json
{
  "id": 1,
  "title": "Hello",
  "content": "This is a test post"
}
```

### Login response

```json
{
  "token": "mock-jwt-token-123456789",
  "user": {
    "email": "user@example.com"
  }
}
```

## Project Structure

```text
data-hub/
  middleware/
    logger.js
  routes/
    posts.js
    auth.js
  package.json
  server.js
  README.md
  Prompts.md
```

## API testing

Use Thunder Client, curl, or any HTTP client to test the API.

### Base URL

```text
http://localhost:5000
```

### Example requests

- GET http://localhost:5000/posts
- POST http://localhost:5000/posts
- GET http://localhost:5000/posts/1
- PUT http://localhost:5000/posts/1
- DELETE http://localhost:5000/posts/1
- POST http://localhost:5000/login

## Future improvements

- Add request validation
- Add more descriptive error messages
- Support persistence with a file-based database
