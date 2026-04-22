# WebSockets

WebSockets provide full-duplex, persistent connections between client and server. Unlike HTTP request-response, both sides can send messages at any time. This chapter covers **Socket.io** and the native **WebSocket API** for real-time communication with TypeScript.

## Overview

**WebSockets** upgrade an HTTP connection to a bidirectional channel. The server can push updates without client polling. Use cases: chat, live dashboards, notifications, collaborative editing. **Socket.io** adds reconnection, rooms, and fallbacks; the native **WebSocket API** is simpler and standard.

## What You Will Learn

- **WebSocket API** — Native browser/Node.js WebSockets
- **Socket.io** — Rooms, namespaces, and reconnection
- **Real-time patterns** — Broadcasting, acknowledgments
- A complete chat application example

## Prerequisites

You should understand HTTP, Express, and async events. Familiarity with event emitters helps. Basic frontend (browser) knowledge is useful for testing.

---

## Native WebSocket API

### Concept (The "What")

The **WebSocket** API provides a `WebSocket` class. The client connects to `ws://` or `wss://`; the server accepts the upgrade. Both sides use `send()` and `onmessage`. The connection stays open until closed.

### Context (The "Why")

The native API is standard and lightweight. No extra dependencies. Use it when you need minimal overhead and don't need Socket.io's features (rooms, reconnection, fallbacks).

| Event | Purpose |
|-------|---------|
| `open` | Connection established |
| `message` | Data received |
| `close` | Connection closed |
| `error` | Error occurred |

=== "The Code (Server)"

    ```typescript
    // src/ws-server.ts
    import { WebSocketServer } from 'ws';

    const wss = new WebSocketServer({ port: 8080 });

    wss.on('connection', (ws) => {
      console.log('Client connected');

      ws.on('message', (data) => {
        console.log('Received:', data.toString());
        ws.send(`Echo: ${data}`);
      });

      ws.on('close', () => console.log('Client disconnected'));
    });
    ```

=== "The Code (Client)"

    ```typescript
    const ws = new WebSocket('ws://localhost:8080');
    ws.onopen = () => ws.send('Hello');
    ws.onmessage = (e) => console.log(e.data);
    ```

=== "The Explanation"

    - **`ws` package** — WebSocket implementation for Node.js.
    - **`WebSocketServer`** — Listens for connections.
    - **`ws.on('message')** — Receives data; `ws.send()` replies.
    - **Binary** — `send(Buffer)` for binary; `onmessage` receives `Blob` or `ArrayBuffer`.

=== "The Terminal Output"

    ```bash
    npx tsx src/ws-server.ts
    # Client connected
    # Received: Hello
    # (Client receives: Echo: Hello)
    ```

---

## Socket.io

### Concept (The "What")

**Socket.io** wraps WebSockets with reconnection, rooms, namespaces, and fallbacks (long-polling). The server uses `io.on('connection')`; clients use `socket.emit()` and `socket.on()`. Events are named (e.g. `chat:message`).

### Context (The "Why")

Socket.io handles reconnection and partial failures. Rooms let you broadcast to subsets of clients. It's widely used for real-time apps. The API is event-based and easy to reason about.

| Concept | Purpose |
|---------|---------|
| **Socket** | Per-connection object |
| **Room** | Named group; broadcast to room |
| **Namespace** | Separate channel (e.g. `/admin`) |
| **Emit** | Send event to client(s) |
| **On** | Listen for event |

=== "The Code"

    ```typescript
    // src/index.ts
    import express from 'express';
    import { createServer } from 'node:http';
    import { Server } from 'socket.io';

    const app = express();
    const httpServer = createServer(app);
    const io = new Server(httpServer, { cors: { origin: '*' } });

    io.on('connection', (socket) => {
      console.log('Client connected:', socket.id);

      socket.on('chat:message', (msg: string) => {
        io.emit('chat:message', { id: socket.id, text: msg });
      });

      socket.on('join', (room: string) => {
        socket.join(room);
      });

      socket.on('disconnect', () => {
        console.log('Client disconnected:', socket.id);
      });
    });

    httpServer.listen(3000, () => console.log('Server at http://localhost:3000'));
    ```

=== "The Explanation"

    - **`Server` from socket.io** — Attaches to HTTP server.
    - **`io.on('connection')** — New client; `socket` is the connection.
    - **`socket.emit`** — Send to this client; `io.emit` broadcasts to all.
    - **`socket.join(room)`** — Add to room; `io.to(room).emit()` broadcasts to room.
    - **`socket.id`** — Unique connection ID.

=== "The Terminal Output"

    ```bash
    npx tsx src/index.ts
    # Server at http://localhost:3000
    # Client connected: abc123
    # (Messages broadcast to all connected clients)
    ```

---

## Rooms and Broadcasting

### Concept (The "What")

**Rooms** are server-side groups. Clients join with `socket.join(room)`. The server broadcasts with `io.to(room).emit()` or `socket.to(room).emit()` (excludes sender). Use rooms for chat channels, game lobbies, or user-specific channels.

### Context (The "Why")

Broadcasting to all clients is rarely correct. Rooms scope messages: only users in a channel receive channel messages. User IDs as room names enable direct messaging.

=== "The Code"

    ```typescript
    io.on('connection', (socket) => {
      socket.on('join:channel', (channelId: string) => {
        socket.leaveAll();
        socket.join(`channel:${channelId}`);
      });

      socket.on('chat:message', (msg: string) => {
        const rooms = Array.from(socket.rooms).filter((r) => r.startsWith('channel:'));
        rooms.forEach((room) => {
          socket.to(room).emit('chat:message', { userId: socket.id, text: msg });
        });
      });
    });
    ```

=== "The Explanation"

    - **`socket.leaveAll()`** — Leave all rooms (except default).
    - **`socket.rooms`** — Set of room names (includes socket's default room).
    - **`socket.to(room).emit`** — Send to room, excluding sender.
    - **`io.to(room).emit`** — Send to room, including sender.

=== "The Terminal Output"

    ```bash
    # Client joins channel:1; messages broadcast only to that channel
    # socket.to('channel:1').emit sends to others in channel
    ```

---

## Acknowledgments

### Concept (The "What")

**Acknowledgments** let the sender wait for a response. The client emits with a callback; the server calls the callback with data. Useful for request-response over WebSockets.

### Context (The "Why")

Sometimes you need a reply (e.g. "did the message save?"). Callbacks provide that. Socket.io supports them natively.

=== "The Code"

    ```typescript
    // Server
    socket.on('get:user', (id: number, callback) => {
      const user = users.find((u) => u.id === id);
      callback(user ?? { error: 'Not found' });
    });

    // Client
    socket.emit('get:user', 1, (response) => {
      console.log(response);
    });
    ```

=== "The Explanation"

    - **Callback as last argument** — Socket.io sends it; server invokes with response.
    - **Error handling** — Call `callback({ error: '...' })` for errors.

=== "The Terminal Output"

    ```bash
    # Client emits get:user with id 1; server callback returns user or { error: 'Not found' }
    # Client receives: { id: 1, name: 'Alice', ... }
    ```

---

!!! note "Use wss:// in Production"
    WebSocket over TLS (`wss://`) encrypts traffic. Use it for production deployments.

## Complete Runnable Example

=== "The Code"

    ```typescript
    // src/index.ts
    import express from 'express';
    import { createServer } from 'node:http';
    import { Server } from 'socket.io';

    const app = express();
    const httpServer = createServer(app);
    const io = new Server(httpServer, { cors: { origin: '*' } });

    const messages: { id: number; user: string; text: string; at: Date }[] = [];
    let nextId = 1;

    io.on('connection', (socket) => {
      socket.emit('messages:history', messages);

      socket.on('chat:message', (msg: string) => {
        const user = (socket.handshake.query['user'] as string) || 'Anonymous';
        const entry = { id: nextId++, user, text: msg, at: new Date() };
        messages.push(entry);
        if (messages.length > 100) messages.shift();
        io.emit('chat:message', entry);
      });

      socket.on('disconnect', () => {
        console.log('Disconnected:', socket.id);
      });
    });

    app.get('/', (_req, res) => {
      res.send(`
        <html>
          <body>
            <ul id="messages"></ul>
            <input id="input" /><button id="send">Send</button>
            <script src="/socket.io/socket.io.js"></script>
            <script>
              const socket = io();
              const ul = document.getElementById('messages');
              const input = document.getElementById('input');
              document.getElementById('send').onclick = () => {
                socket.emit('chat:message', input.value);
                input.value = '';
              };
              socket.on('chat:message', (m) => {
                const li = document.createElement('li');
                li.textContent = m.user + ': ' + m.text;
                ul.appendChild(li);
              });
              socket.on('messages:history', (msgs) => {
                msgs.forEach(m => {
                  const li = document.createElement('li');
                  li.textContent = m.user + ': ' + m.text;
                  ul.appendChild(li);
                });
              });
            </script>
          </body>
        </html>
      `);
    });

    httpServer.listen(3000, () => console.log('Chat at http://localhost:3000'));
    ```

=== "The Terminal Output"

    ```bash
    npx tsx src/index.ts
    # Chat at http://localhost:3000

    # Open http://localhost:3000 in two browser tabs; messages appear in both.
    ```

=== "The Explanation"

    - **`socket.emit('messages:history', messages)`** — Send history on connect.
    - **`io.emit('chat:message', entry)`** — Broadcast new message to all.
    - **`/socket.io/socket.io.js`** — Socket.io serves client script.
    - **`io()`** — Client connects to same origin by default.

---

## Summary

| Topic | Key Takeaway |
|-------|--------------|
| WebSocket API | `ws` package; `on('message')`, `send()` |
| Socket.io | `io.on('connection')`, `socket.emit`, `socket.on` |
| Rooms | `socket.join(room)`, `io.to(room).emit()` |
| Broadcasting | `io.emit` (all), `socket.to(room).emit` (room) |

!!! tip "Best Practices"
    - Use `wss://` (TLS) in production.
    - Validate and sanitize messages from clients.
    - Use rooms to scope broadcasts.
    - Consider rate limiting per socket.
    - Handle reconnection and backpressure.
