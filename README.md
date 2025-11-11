# CRUD API

Simple REST API with CRUD operations for user management.

## Endpoints

- `POST /users` - Create user (body: {name, email})
- `GET /users` - Get all users
- `GET /users/:id` - Get user by ID
- `PUT /users/:id` - Update user (body: {name, email})
- `DELETE /users/:id` - Delete user

## Deploy to Render

1. Push to GitHub
2. Connect to Render
3. Build command: `npm install`
4. Start command: `npm start`

## Deploy to Railway

1. Push to GitHub
2. Connect to Railway
3. Auto-deploys with package.json

## Test with Postman

Import the collection or test manually:
- Base URL: `http://localhost:3000` (local) or your deployed URL