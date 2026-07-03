# Prompts.md

## Purpose

A concise engineering log for The Data Hub REST API.

## Implementation Objectives

- Build a Node.js and Express REST API for Sprint 09.
- Implement modular routes for posts and login.
- Use in-memory data for CRUD operations.
- Apply middleware for request logging.

## Development Prompts

- Create endpoints: `GET /posts`, `GET /posts/:id`, `POST /posts`, `PUT /posts/:id`, `DELETE /posts/:id`, `POST /login`.
- Ensure JSON parsing and consistent HTTP status codes.
- Keep the implementation simple and maintainable.

## Debugging Prompts

- Confirm the server starts on port 5000.
- Verify valid JSON request handling.
- Check that CRUD operations work and return correct status codes.

## Refactoring Prompts

- Remove duplicate or unnecessary route wrappers.
- Simplify id generation for post creation.
- Improve error handling for invalid JSON.
