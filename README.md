<div align="center">

# 💬 Multi-Client TCP Message Logger

**An asynchronous TCP server that collects messages from many clients into one shared log file, warning everyone as it fills up and stopping them all at the limit.**

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET%2010-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![TCP](https://img.shields.io/badge/Protocol-TCP%2FIP-orange?style=for-the-badge)
![Async](https://img.shields.io/badge/async%20%2F%20await-Tasks-blue?style=for-the-badge)

</div>

---

## 📖 Overview

This is a client/server console application built with `TcpListener` and `TcpClient`. Several clients can connect at the same time. Each one sends a username and then any number of messages, and the server writes every message, with username and timestamp, into a single `message.txt` file.

The server watches the file size. At **90% of 1 KB** it warns every client that the file is nearly full. At **100%** it tells every client to stop and prints performance metrics.

> Built for the **Windows Network Programming** course (Assignment A01).

## ✨ Features

### 🖥️ Server
- Accepts **multiple clients at once**, each handled by its own async task (`HandleClientAsync`)
- Clears `message.txt` every time it starts
- Stores each client's username in a thread-safe `ConcurrentDictionary`
- Writes each message in a readable, timestamped format
- Monitors the file with `FileInfo.Length` and broadcasts:
  - `WARNING` at 90% of the size limit
  - `STOP` at 100%
- Prints a **performance report**: messages received, time taken, messages per second

### 💻 Client
- Prompts for a username (defaults to `Anonymous`)
- A **background listener task** shows server warnings as they arrive
- An interactive loop sends whatever the user types
- Press **Enter on an empty line** to quit, or exit automatically when the server sends `STOP`

## 🔄 How It Works

```mermaid
sequenceDiagram
    participant C1 as Client A
    participant C2 as Client B
    participant S as Server
    participant F as message.txt
    C1->>S: username
    C2->>S: username
    C1->>S: message
    S->>F: append (username, time, message)
    C2->>S: message
    S->>F: append
    Note over S,F: file ≥ 90% of 1 KB
    S-->>C1: WARNING
    S-->>C2: WARNING
    Note over S,F: file ≥ 1 KB
    S-->>C1: STOP
    S-->>C2: STOP
    Note over S: print performance report
```

### Log format

```text
Username: alice, Date and Time: 2/3/2026 10:15:42 AM
Message: Hello from Alice;

Username: bob, Date and Time: 2/3/2026 10:15:47 AM
Message: Hi everyone;
```

## 🚀 Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- Visual Studio 2022+ (optional)

### Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Happytyagi1/Windows-Network-Programming.git
   cd Windows-Network-Programming
   ```
2. Start the server. It listens on port **5000**:
   ```bash
   dotnet run --project Server
   ```
3. In one or more new terminals, start clients:
   ```bash
   dotnet run --project Client
   ```
4. Enter a username, then type messages. Leave a line empty to quit.

> You can also open `A01.slnx` in Visual Studio and set both **Server** and **Client** as startup projects.

## 📁 Project Structure

```
.
├── A01.slnx            # Visual Studio solution
├── Server/
│   └── Program.cs      # TcpListener, per-client tasks, file monitoring, broadcast
└── Client/
    └── Program.cs      # TcpClient, background listener, interactive input loop
```

## 🛣️ Planned Improvements

- [ ] Read the output file name from a config file instead of hard-coding it (and rename it to `text.txt`)
- [ ] Have clients generate messages automatically instead of asking the user to type them

<div align="center">

Made with ❤️ by **Happy Tyagi**

</div>
