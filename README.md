# WebSocket Demo

A simple Node.js WebSocket server built with `express` and `ws`, paired with a lightweight browser test client.

## Project Structure

```text
web-socket/
├── client/
│   └── index.html      # Browser-based WebSocket test UI
├── server/
│   ├── index.js        # Express + WebSocket (ws) server
│   └── package.json    # Server dependencies (ESM)
└── README.md
```

## Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended, with ES Modules support)

## Getting Started

### 1. Install server dependencies

```bash
cd server
npm install
```

### 2. Start the WebSocket server

From the `server/` directory:

```bash
node index.js
```

Or from the project root:

```bash
node server/index.js
```

The server listens on port `8080` (`ws://localhost:8080`).

## Testing the Server

### Option 1: Browser Test Client

1. Open `client/index.html` in your browser (directly or via a local static server such as VS Code Live Server).
2. Keep the URL as `ws://localhost:8080` and click **Connect**.
3. Type a message and click **Send**.
4. The server logs the message to the terminal and replies with:
   ```text
   Thank you for your message!
   ```

### Option 2: CLI (`wscat`)

```bash
npx wscat -c ws://localhost:8080
```

Type any message and press `Enter` to see the server's response.

## How It Works

- **Server (`server/index.js`):** Creates an HTTP server with `express` on port `8080` and attaches a `WebSocketServer` (`ws`). On each incoming message, it logs the payload and sends back `"Thank you for your message!"`.
- **Client (`client/index.html`):** Uses the browser's native `WebSocket` API to connect, send messages, display connection status, and log sent/received/system events with timestamps.
