# 🚀 Real-Time Concurrent Chat System in Go

A *lightweight, multi-client chat system* implemented in Go.
Supports real-time messaging, client join/leave notifications, and concurrency using goroutines.

---

## 🌟 Features

* *Real-Time Messaging* – Broadcast messages instantly to all connected clients.
* *Join & Leave Notifications* – Notify all users when someone connects or disconnects.
* *Concurrent Handling* – Each client runs in its own goroutine with mutex-protected shared state.
* *Minimal & Simple* – Pure Go standard library, no external dependencies.

---

## 📁 Project Structure


.
├── server.go   # Server & broadcast logic
└── client.go   # Client program


---

## ⚡ How to Run

### 1️⃣ Start Server

bash
go run server.go


> Output: Chat server running on port 1234...

### 2️⃣ Start Client

bash
go run client.go


> Each client receives a unique ID automatically (Client1, Client2, …).

### 3️⃣ Add More Clients

Open more terminals and run:

bash
go run client.go


---

## 💬 Example Interaction


Client1 joins:  User [Client1] joined.
Client2 joins:  User [Client2] joined.
Client1 sends:  hello
Client2 sees:   [Client1]: hello
Client1 does NOT see own message.


---

## 🛠 Technical Overview

* *Server*

  * Manages a map of connected clients
  * Broadcasts messages to all except sender
  * Uses goroutines and mutex for concurrency

* *Client*

  * Goroutine listens for messages
  * Main thread handles input until exit

---

## ✅ Requirements Covered

* Multi-client real-time communication
* Broadcasting without self-echo
* Concurrency using goroutines
* Shared memory protection with mutex
* Join & leave notifications
* TCP-based (no RPC)
* Dedicated GitHub repo for the assignment

---
