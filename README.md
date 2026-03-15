# Web Push Notification

A minimal Node.js demo of the [Web Push API](https://developer.mozilla.org/en-US/docs/Web/API/Push_API) using **VAPID authentication**. The browser subscribes via a Service Worker, and the Express server sends a push notification immediately upon subscription.

## How It Works

```
Browser                          Server (Express)
  |                                    |
  |-- registers Service Worker         |
  |-- subscribes via PushManager       |
  |-- POST /subscribe ----------------->|
  |                                    |-- webpush.sendNotification()
  |<---- push event (Service Worker) --|
  |-- shows notification               |
```

1. The browser registers `serviceWorker.js` and subscribes to push notifications using the server's VAPID public key.
2. The subscription object (endpoint + keys) is sent to `POST /subscribe`.
3. The server immediately sends a push notification back using the `web-push` library.
4. The Service Worker receives the `push` event and calls `showNotification()`.

## Project Structure

```
├── server.js              # Express server — serves client files & handles /subscribe
├── index.js               # Standalone script to test sending a push (not the main app)
├── client/
│   ├── index.html         # Frontend UI with Subscribe button
│   ├── client.js          # Registers SW, subscribes, and POSTs to /subscribe
│   └── serviceWorker.js   # Service Worker — listens for push & shows notification
├── .env                   # VAPID keys (not committed)
├── .env.example           # Template for required environment variables
└── package.json
```

## Prerequisites

- [Node.js](https://nodejs.org/) v14+
- A browser that supports the [Push API](https://caniuse.com/push-api) (Chrome, Firefox, Edge)
- HTTPS or `localhost` (Push API requires a secure context)

## Setup

### 1. Install dependencies

```bash
npm install
```

### 2. Generate VAPID keys

VAPID keys identify your server to push services. Generate a pair once and store them:

```bash
node -e "const wp = require('web-push'); const k = wp.generateVAPIDKeys(); console.log(k);"
```

### 3. Configure environment variables

Copy the example file and fill in your generated keys:

```bash
cp .env.example .env
```

Edit `.env`:

```env
publicKey=YOUR_VAPID_PUBLIC_KEY
privateKey=YOUR_VAPID_PRIVATE_KEY
```

### 4. Update the public key in the client

Open `client/client.js` and replace the `publicVapidKey` value with your generated public key:

```js
const publicVapidKey = 'YOUR_VAPID_PUBLIC_KEY';
```

### 5. Start the server

```bash
# Production
npm start

# Development (auto-restarts on changes)
npm run dev
```

The app is served at **http://localhost:5000**.

## Usage

1. Open http://localhost:5000 in your browser.
2. Click **Subscribe**.
3. Accept the notification permission prompt.
4. A push notification titled "Push Test" will appear immediately.

## Dependencies

| Package | Purpose |
|---|---|
| `express` | HTTP server |
| `web-push` | Send Web Push notifications via VAPID |
| `body-parser` | Parse JSON request bodies |
| `dotenv` | Load environment variables from `.env` |
| `nodemon` *(dev)* | Auto-restart server on file changes |

## Notes

- The `index.js` file at the root is a standalone test script with hardcoded values. It is **not** the main server — use `server.js` / `npm start` instead.
- Push subscriptions expire. In a production app you would store subscriptions in a database and handle expired endpoint errors (HTTP 410).
- The VAPID `mailto:` contact in `server.js` (`test@test.com`) should be updated to a real address in production.
