# Realtime Chat App

A chat application with rooms. Pick a name and a room, and messages appear instantly for everyone in it.

Based on the [JavaScript Mastery realtime chat tutorial](https://www.youtube.com/watch?v=ZwFA3YMfkoc).

## Features

- Join a room by name
- Messages delivered in real time with Socket.IO
- List of the people online in the room
- Notices when someone joins or leaves
- Duplicate names in the same room are rejected

Messages and users are kept in memory, so they are cleared when the server restarts.

## Run it

Server, in the first terminal:

```bash
cd server
npm install
npm start
```

Client, in a second terminal:

```bash
cd client
npm install --legacy-peer-deps
npm start
```

The client opens at http://localhost:3000 and connects to http://localhost:5000. To use another server, set `REACT_APP_SERVER_URL` before starting the client.

This project uses react-scripts 3. On Node.js 17 or newer, set `NODE_OPTIONS=--openssl-legacy-provider` before `npm start` in the client.

## Built with

React, Node.js, Express, Socket.IO
