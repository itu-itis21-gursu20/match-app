# MatchApp

![MatchApp — React client, Express API, Socket.IO, MongoDB and Firebase Storage](docs/images/project-overview.png)

A MERN-stack social application featuring user profiles, photo uploads, image duels, leaderboards, follow relationships, and real-time messaging. The application separates its React client, Express REST API, and Socket.IO server into independent components.

[Architecture](#architecture) · [Data model](#data-model) · [API reference](#api-reference) · [Getting started](#getting-started)

## Features

| Area | Functionality represented in the application |
| --- | --- |
| Accounts | Register, sign in, view profiles, and update user information. |
| Social graph | Follow/unfollow users and receive corresponding live events. |
| Photos | Upload images through Firebase Storage and retain metadata in MongoDB. |
| Photo duels | Retrieve image alternatives, award points, and show leaderboard views. |
| Conversations | Create and find chats, retrieve conversation lists, and store message history. |
| Live messaging | Maintain in-memory online presence and deliver message and notification events through Socket.IO. |

## Technology stack

| Component | Technology |
| --- | --- |
| Client | React 18, React Router 6, Redux Toolkit, Redux Persist |
| UI and styling | Tailwind CSS, component libraries, CSS |
| HTTP API | Node.js, Express 4.18, Axios client |
| Persistence | MongoDB, Mongoose 7.4 |
| Media storage | Firebase Storage |
| Real-time events | Socket.IO 4.7 client and server |
| Account authentication | JWT and CryptoJS in the current API implementation |

## Architecture

The React client uses HTTP calls for persistent data and a separate socket connection for live events. Uploaded photos are stored through Firebase Storage, while the API manages image metadata in MongoDB.

```mermaid
flowchart LR
    Browser[React client :3000] -->|REST /api| API[Express API :8000]
    API --> Controllers[Controllers and middleware]
    Controllers --> Models[Mongoose models]
    Models --> DB[(MongoDB)]
    Browser <-->|Socket.IO events| Socket[Socket server :8900]
    Socket --> Presence[In-memory online users]
    Browser -->|Photo upload| Firebase[Firebase Storage]
```

### Message delivery flow

```mermaid
sequenceDiagram
    participant Sender as Sender client
    participant API as Express API
    participant DB as MongoDB
    participant Socket as Socket.IO server
    participant Recipient as Recipient client
    Sender->>API: POST /api/messages
    API->>DB: Save message
    DB-->>API: Persisted message
    API-->>Sender: JSON message
    Sender->>Socket: sendMessage event
    Socket->>Recipient: getMessage event
    Socket->>Recipient: getNotification event
```

Message history is persisted by the API. The socket server distributes events for connected users and does not act as the message database.

## Project structure

```text
match-app/
├── api/
│   ├── controllers/          # Authentication and domain operations
│   ├── middleware/           # Token authorization checks
│   ├── models/               # Mongoose schemas
│   ├── routes/               # Express REST routes
│   └── index.js              # API startup and database connection
├── client/
│   ├── src/components/       # Reusable UI components
│   ├── src/pages/            # Profile, photo, duel, leaderboard and chat views
│   ├── src/context/          # Chat and socket state
│   ├── src/redux/            # User state management
│   └── src/firebase.js       # Firebase client configuration
└── socket/
    └── index.js              # Live presence and event handling
```

## Data model

MongoDB collections use string references and arrays in the current schema. The main documents are described below.

```mermaid
erDiagram
    USER ||--o{ IMAGE : owns
    USER }o--o{ CONVERSATION : participates
    CONVERSATION ||--o{ MESSAGE : contains
    USER ||--o{ MESSAGE : sends
    USER {
        string username
        string email
        string profileImg
        number totalPoint
    }
    IMAGE {
        string userId
        string title
        string imgUrl
        number point
    }
    CONVERSATION {
        array members
    }
    MESSAGE {
        string conversationId
        string sender
        string senderName
        string text
    }
```

The diagram describes logical associations; the schemas store many of these references as IDs or arrays rather than relational foreign keys.

## API reference

The REST API is mounted at `http://localhost:8000/api/`.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/auth/register`, `/auth/login` | Account registration and login. |
| `GET` | `/users/`, `/users/find/:id` | Retrieve user records. |
| `PUT`, `DELETE` | `/users/:id` | Update or delete a user. |
| `PUT` | `/users/follow/:id`, `/users/unfollow/:id` | Manage follow relationships. |
| `POST` | `/images/` | Create image metadata. |
| `GET` | `/images/find/:id`, `/images/find/berkay/:userId` | Retrieve an image or user-owned images. |
| `GET` | `/images/random/:id`, `/images/point/:id` | Retrieve random images or award a point. |
| `POST` | `/conversations/` | Create a conversation. |
| `GET` | `/conversations/:userId`, `/conversations/find/:firstUserId/:secondUserId` | Retrieve chats. |
| `POST` | `/messages/` | Store a message. |
| `GET` | `/messages/:conversationId` | Retrieve conversation history. |

Selected mutation routes use the current middleware's `token: Bearer <JWT>` request header. See [`api/routes`](api/routes/) for the exact route definitions.

### Real-time events

| Client event | Server response / broadcast | Purpose |
| --- | --- | --- |
| `addNewUser` | `getOnlineUsers` | Update presence information. |
| `sendMessage` | `getMessage`, `getNotification` | Deliver a message and notification to a connected recipient. |
| `follow` | `getFollowingInfo` | Notify users of following changes. |
| `unfollow` | `getUnfollowingInfo` | Notify users of unfollowing changes. |
| `selectedImageUpdate` | `update` | Broadcast image selection updates. |
| `disconnect` | Internal presence update | Remove the disconnected socket from the online-user list. |

## Getting started

### Prerequisites

- Node.js 18 or newer and npm
- A development MongoDB instance
- A Firebase project and Storage configuration for photo uploads

```bash
git clone https://github.com/itu-itis21-gursu20/match-app.git
cd match-app
```

### 1. Configure the API

Create a local `api/.env` file using your own development values.

```dotenv
PORT=8000
MONGODB_URI=mongodb://127.0.0.1:27017/match_app_local
JWT_SEC=replace-with-a-local-jwt-secret
PASS_SEC=replace-with-a-local-password-secret
```

For media uploads, supply your own Firebase project configuration in [`client/src/firebase.js`](client/src/firebase.js), enable Storage, and configure development access rules.

### 2. Start all three components

Run each set of commands from the repository root in a separate terminal.

| Terminal | Commands | URL |
| --- | --- | --- |
| REST API | `cd api`, `npm ci`, `npm start` | `http://localhost:8000/api/` |
| Socket server | `cd socket`, `npm ci`, `npm start` | `http://localhost:8900` |
| React client | `cd client`, `npm ci`, `npm start` | `http://localhost:3000` |

The client uses the API and socket URLs shown above in its configuration. Update [`requestMethods.js`](client/src/requestMethods.js) and the relevant socket configuration if you change ports.

### 3. Explore the application

| View | Local route |
| --- | --- |
| Login / registration | `/login`, `/register` |
| User profile | `/users/:id` |
| Photo submission | `/add-photo` |
| Photo duel | `/duel` |
| Leaderboard | `/leaderboard` |
| Messenger | `/messenger` |

## Validation and development status

The client exposes a production build command.

```bash
cd client
npm run build
```

To exercise the messaging flow locally, register two development users, open two sessions, create a conversation, send a message, and reload the conversation to confirm stored history.

The current repository represents a development application. Further work includes expanding API and socket authorization, revisiting password storage, tightening Firebase access rules, and adding automated tests across the REST and live-event flows.
