# FlowMind AI - Intelligent AI Workflow Assistant

FlowMind AI is a full-stack AI workflow assistant designed to simplify everyday productivity through intelligent conversations and automation. Built using React, Node.js, Socket.IO, and Google's Gemini API, it provides real-time AI assistance through a modern chat interface while maintaining a scalable architecture for future voice interaction and autonomous AI agents.

---

# User Interaction Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as React Frontend
    participant S as Socket.IO
    participant B as Node Backend
    participant G as Gemini API

    U->>F: Opens Application
    F->>B: Establish Socket Connection

    U->>F: Types Message
    F->>S: Send Message
    S->>B: Forward Request

    alt Built-in Commands
        B->>B: Process Locally
    else AI Query
        B->>G: Send Prompt
        G->>B: Generate Response
    end

    B->>F: Return AI Response
    F->>U: Display Conversation
```

---

# Technology Stack

```mermaid
graph LR

subgraph Frontend
A[React 18]
B[Material UI]
C[Socket.IO Client]
D[Firebase Authentication]
end

subgraph Backend
E[Node.js]
F[Express.js]
G[Socket.IO]
H[Gemini API]
I[Rate Limiter]
end

subgraph Utilities
J[CPU Monitoring]
K[Date & Time]
L[Joke Generator]
end

A --> B
A --> C
A --> D

E --> F
E --> G
E --> H
E --> I

E --> J
E --> K
E --> L
```

---

# Key Features

## AI Features

- Intelligent conversational assistant powered by Gemini
- Real-time chat using Socket.IO
- Fast contextual responses
- Lightweight and scalable backend

---

## Productivity Features

- Current Time
- Current Date
- CPU Usage Monitoring
- Joke Generator

---

## Security Features

- Session Management
- Rate Limiting
- Secure API Handling
- Automatic Cleanup

---

# Quick Start

## Prerequisites

- Node.js 18+
- Gemini API Key
- Firebase Project

---

## Environment Variables

Create a `.env` file inside the backend.

```env
GEMINI_API_KEY=YOUR_API_KEY
```

---

## Backend

```bash
cd flowmind-backend
npm install
node index.js
```

---

## Frontend

```bash
cd flowmind-frontend
npm install
npm start
```

---

# Current Version

✅ AI Chat Assistant

✅ Gemini Integration

✅ Real-time Messaging

✅ Socket.IO Communication

✅ Session Management

✅ Authentication

---

# Roadmap

## Version 2

- Voice Input
- Voice Output
- PDF Chat
- Chat History
- File Upload

## Version 3

- AI Workflow Automation
- Email Assistant
- Calendar Assistant
- Multi-Agent Collaboration
- Knowledge Base
- Memory
- Task Management

---

# Future Vision

FlowMind AI is designed to evolve beyond a chatbot into a complete AI workflow platform capable of assisting users with communication, document analysis, task automation, scheduling, and enterprise productivity.

The modular architecture allows seamless integration of voice interaction, multi-agent orchestration, Retrieval-Augmented Generation (RAG), and business workflow automation.

---

**Built with ❤️ by Vishal Jadoun using React, Node.js, Socket.IO, Firebase, and Google Gemini**