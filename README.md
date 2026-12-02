# MERN Task Management App

A learning project implementing a React task interface and an Express/Mongoose API for task persistence.

## Stack and architecture

React 18, Axios, Material UI, Express 4, Mongoose 7 and MongoDB.

```text
React client → Express /api/tasks → Mongoose → MongoDB
```

- `client/`: React interface and API service.
- `server/`: Express entry point, database connection, task model and router.

## API routes

The router defines the following operations, intended to be mounted at `/api/tasks`:

| Method | Path | Operation |
| --- | --- | --- |
| GET | /api/tasks | List tasks |
| POST | /api/tasks | Create task |
| PUT | /api/tasks/:id | Update task |
| DELETE | /api/tasks/:id | Delete task |

## Local setup

Prerequisites: Node.js/npm and local MongoDB. The database connection currently targets `mongodb://localhost/todo-app`.

Before starting the server, resolve the known startup issues below.

```bash
cd server
npm ci
node index.js
```

In another terminal:

```bash
cd client
npm ci
npm start
```

The server defaults to port 8080; the React development server normally uses port 3000.

## Known issues

- `server/index.js` imports `./routes/tasks`, but the tracked router is `server/routes/task.js`.
- The database connection passes legacy Mongoose options, including `useCreateIndex`, that need review for Mongoose 7 compatibility.
- The server test script is a placeholder; automated backend tests remain to be implemented.

The application has not been executed during this documentation update. These issues are documented rather than silently changing runtime code.

See [LICENSE](LICENSE).
