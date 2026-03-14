# Let's-Chat

<p align="left">
  <img src="https://img.shields.io/badge/Node.js-18%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-API-black?style=flat-square&logo=express" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Socket.IO-Realtime-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/Auth-JWT%20%2B%20bcrypt-blue?style=flat-square" alt="Auth" />
</p>

Let's-Chat is a real-time chat platform with authentication, direct messaging, and group conversations. The backend is built with Node.js + Express, persists data in MongoDB, and uses Socket.IO for low-latency message delivery.

The repository currently includes:
- Full backend source code
- Prebuilt frontend assets in `frontend_build`

## Why This Project

This project focuses on practical real-time application patterns:
- Token-based authentication and protected routes
- Stateful chat modeling for one-to-one and group use cases
- Event-driven updates (new messages, typing, group changes)
- Unseen message counters and chat list freshness

## Feature Highlights

- Account creation and login with JWT auth
- User discovery via search (name/email)
- One-to-one chat access
- Group chat creation and member management
- Realtime messaging and chat list updates
- Typing indicators
- Profile/group name and image updates
- Common groups lookup between users

## Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| API Framework | Express |
| Database | MongoDB |
| ODM | Mongoose |
| Realtime | Socket.IO |
| Auth/Security | JWT, bcryptjs |
| Frontend Delivery | Static build served from `frontend_build` |

## Development Timeline

**Build window:** August 2025 to September 2025

| Period | Milestone |
|---|---|
| Aug 2025 (W1-W2) | Project scaffolding, DB connectivity, auth flow (`createUser`, `login`, `getUser`) |
| Aug 2025 (W3-W4) | Chat/message models, direct/group chat APIs, user search |
| Sep 2025 (W1-W2) | Socket.IO event pipeline, unseen message logic, typing indicators |
| Sep 2025 (W3-W4) | Deployment-ready static serving, endpoint cleanup, documentation pass |

## Architecture Snapshot

```text
Client (frontend_build)
	|
	| HTTP (REST)
	v
Express API (index.js)
	|-- /api/auth
	|-- /api/chat
	|
	| MongoDB (Mongoose Models)
	v
Data: user, chat, message

Socket.IO Server (port 4000)
	|-- setup
	|-- new_message
	|-- update_Chatlist
	|-- toggleTyping
	|-- group update events
```

## Project Structure

```text
.
|-- index.js
|-- config/
|   |-- chatSocket.js
|   |-- fetchUser.js
|   `-- mongoos.js
|-- controller/
|   |-- chatController.js
|   `-- userController.js
|-- models/
|   |-- chat-box.js
|   |-- message.js
|   `-- user.js
|-- routes/
|   |-- auth.js
|   `-- chat.js
`-- frontend_build/
```

## API Surface

### Auth (`/api/auth`)

- `POST /createUser`
- `POST /login`
- `GET /getUser`

### Chat (`/api/chat`)

- `GET /searchUser`
- `GET /accessChat`
- `GET /fetchMessages`
- `POST /message`
- `POST /createGroup`
- `GET /accessGroupChat`
- `GET /fetchChats`
- `POST /changeName`
- `GET /removeUser`
- `GET /changePic`
- `POST /addUser`
- `GET /countMssg`
- `GET /getCommonGroups`

## Realtime Events

Socket server listens on **port 4000**.

Implemented events:
- `setup`
- `new_message`
- `update_Chatlist`
- `group_created`
- `member_status`
- `changed_groupImage`
- `changed_groupName`
- `change_users`
- `toggleTyping`

## Quick Start

### Prerequisites

- Node.js 16+ (18+ recommended)
- npm
- MongoDB (local or cloud)

### 1) Install dependencies

```bash
npm install
```

### 2) Configure environment

Create a `.env` file in the root:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

### 3) Run in development

```bash
npm run dev
```

### 4) Run in production

```bash
npm start
```

## Runtime Notes

- Main API server uses `PORT` from `.env`.
- Socket.IO server is configured on `4000`.
- For deployment, update Socket.IO CORS origin in `config/chatSocket.js`.

## Roadmap

- Refresh token support and session invalidation
- Message pagination and search filters
- Read receipts and delivery status
- Automated API test coverage
- Docker and CI pipeline setup

## Maintainer

- Name: Adarsh Gupta
- Email: adarshgupta04022005@gmail.com
- LinkedIn: https://www.linkedin.com/in/idealgupta/
- GitHub: https://github.com/adarsh-gupta-01

## License

ISC
