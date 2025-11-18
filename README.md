# 📱 Real-Time Chat App (Socket.io)

A simple WhatsApp-style chat application built using Node.js, Express, and Socket.io.
It allows users to chat in real time, and a whistle notification sound plays when a new message arrives.

## 🚀 Features

- 🔥 Real-time messaging using Socket.io
- 👥 Multiple users can join and chat
- 📣 Whistle sound plays when a message is received
- 🟢 User join/leave notifications
- 🧼 Clean and simple UI
- 🛠 Easy to set up and run

## 🔧 Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/socketio-whatsapp-clone.git
cd socketio-whatsapp-clone
```

### 2️⃣ Install dependencies

```bash
npm install
```

### 3️⃣ Start the server

```bash
npm start
```

### 4️⃣ Open the app

Visit:

```bash
http://localhost:3000
```

Open in two browser tabs to test real-time chat.

## 🎧 Message Notification (Whistle Sound)

- The app plays whistle.mp3 whenever a new message arrives.
- Make sure the file is inside the public/ folder.

## 🧠 How It Works

### 📌 Server (server.js)

- Creates an HTTP + Socket.io server
- Listens for new users, messages, and disconnect events
- Broadcasts updates to all connected clients

### 📌 Client (client.js)

- Sends messages using socket.emit()
- Receives messages from the server
- Plays whistle sound on message reception

# 📜 License

This project is free to use for learning and experimentation.