# 🏙️ CivicFix

**A civic complaint platform to report local issues and track them in real time.**

## 📖 Overview

Reporting civic problems such as potholes, garbage or broken streetlights is often slow, with little visibility into what happens next. CivicFix gives citizens one place to report an issue with a photo and location, and lets administrators manage it while the reporter follows its status.

## ✨ Features

- 📸 **Photo uploads:** attach visual evidence to a complaint
- 📍 **Location tagging:** mark where the issue is
- 🔄 **Status tracking:** follow a complaint's progress
- 🛠️ **Admin dashboard:** view and manage complaints
- ⚡ **Real-time updates:** live communication through Socket.io

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Real-time | Socket.io |

## 🏗️ Architecture

```mermaid
flowchart LR
    C[Citizen] --> UI[React App]
    A[Admin] --> UI
    UI -- REST API --> S[Node.js + Express]
    S --> DB[(MongoDB)]
    S -- Socket.io --> UI
```

## 🔁 How It Works

1. A citizen submits a complaint with details, a photo and a location.
2. The server saves it to MongoDB.
3. An administrator reviews it on the dashboard and updates its status.
4. The citizen sees the update in real time.

## 🚀 Getting Started

### Prerequisites

- Node.js and npm
- MongoDB (local or Atlas)

### Installation

```bash
git clone https://github.com/your-username/civicfix.git
cd civicfix

# Backend
cd server
npm install

# Frontend
cd ../client
npm install
```

### Environment variables

Create a `.env` file in `server/`:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
CLIENT_URL=http://localhost:3000
```

### Run

```bash
# Terminal 1
cd server
npm start

# Terminal 2
cd client
npm start
```

## 🖼️ Screenshots

_Add screenshots of the complaint form, status tracking and admin dashboard._

## 🔮 Future Enhancements

- AI-based classification of complaints from uploaded photos
- Automatic priority scoring and duplicate detection
- Email or SMS notifications

## 👤 Author

**Tushar** · [GitHub](https://github.com/your-username)
