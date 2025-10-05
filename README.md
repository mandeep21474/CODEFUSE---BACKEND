# 🔧 CODEFUSE Backend

A powerful Node.js backend server for real-time collaborative code editing with AI assistance and multi-language code execution.

## ✨ Features

- **Real-time Communication** - Socket.io for instant collaboration
- **AI Code Assistant** - Google Gemini AI integration for code help, review, and documentation
- **Code Execution** - Multi-language code execution via Judge0 API (RapidAPI)
- **User Management** - MongoDB with Mongoose ODM
- **Trial System** - 7-day free trial management for premium features
- **RESTful API** - Clean API endpoints for user management and code execution
- **Environment Validation** - Automatic env variable checking
- **CORS Support** - Cross-origin resource sharing

## 🛠️ Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js 5.1
- **Database:** MongoDB with Mongoose 8.18
- **Real-time:** Socket.io 4.8
- **AI:** Google Generative AI (Gemini 2.5 Flash)
- **Code Execution:** Judge0 API via RapidAPI
- **Environment:** dotenv

## 📋 Prerequisites

- Node.js 18+
- MongoDB (local or Atlas)
- Google Gemini API key
- RapidAPI Judge0 subscription

## 📁 Project Structure

```
backend/
├── models/
│   └── User.js             # User schema and methods
├── database/
│   └── databse_setup.js    # MongoDB connection setup
├── Actions.js              # Socket.io action constants
├── server.js               # Main server file
├── package.json            # Dependencies and scripts
└── .env                    # Environment variables
```

## 🔌 API Endpoints

### Socket.io Events

| Event | Description | Payload |
|-------|-------------|---------|
| `join` | Join collaboration room | `{roomId, username, avatar}` |
| `joined` | User joined notification | `{clients, username, socket_id}` |
| `disconnected` | User left notification | `{socket_id, username}` |
| `code_change` | Sync code changes | `{code, language, htmlCode, cssCode, jsCode}` |
| `sync_code` | Sync existing code to new user | `{code, language}` |
| `execute_code` | Broadcast code execution results | `{output, status, executionTime, memory}` |
| `get_ai_response` | Get AI chat assistance | `{message, roomId}` |
| `review_code` | AI code review | `{code, language, roomId}` |
| `document_code` | Generate code documentation | `{code, language, roomId}` |

### REST API Endpoints
```
GET    /health              # Health check
POST   /api/start_trial     # Start/check user trial status
POST   /api/execute         # Execute code in specified language
```

## 🗄️ Database Schema

### User Model
```javascript
{
  email: String (required, unique),
  trialStarted: Date,
  trialEnds: Date,
  hasUsedTrial: Boolean (default: false),
  isProUser: Boolean (default: false),
  createdAt: Date,
  updatedAt: Date
}
```

### Methods
- `isTrialActive()` - Check if trial is active
- `canStartTrial()` - Check if user can start trial

## 🤖 AI Integration

### Google Gemini AI Features
- **Code Review** - Analyzes code quality and suggests improvements
- **Documentation** - Generates comprehensive code documentation  
- **Chat Assistant** - Provides coding help and explanations with conversation history
- **Context Awareness** - Maintains chat sessions per socket connection

### Supported Languages for Code Execution
```javascript
const lang_id = {
    "cpp": 54,        "python": 71,     "java": 62,
    "javascript": 63, "c": 105,        "csharp": 51,
    "go": 60,        "rust": 65,       "scala": 81,
    "kotlin": 78,    "php": 68,        "sql": 82
}
```

**Special Modes:**
- **Development Mode** - HTML/CSS/JavaScript live preview (no execution)
- **Regular Languages** - Full code execution via Judge0 API


## 🔧 Configuration

### CORS Setup
```javascript
// Automatic CORS headers for all origins
app.use((req, res, next) => {
    res.header('Access-Control-Allow-Origin', '*');
    res.header('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, OPTIONS');
    res.header('Access-Control-Allow-Headers', 'Origin, X-Requested-With, Content-Type, Accept, Authorization');
    // ... rest of CORS setup
});
```

### Socket.io Configuration
```javascript
const io = new Server(server, {
    maxHttpBufferSize: 1e7,    // 10MB max buffer
    pingTimeout: 60000,        // 60s timeout
    // CORS handled by Express middleware
});
```


### Logging
```javascript
// Add structured logging
console.log(`[${new Date().toISOString()}] Server started on port ${PORT}`);
console.log(`[${new Date().toISOString()}] MongoDB connected: ${process.env.MONGODB_URI ? 'Yes' : 'No'}`);
```


## 🤝 Support

For support and questions:
- Create an issue on GitHub
- Contact: [virdimandeep2001@gmail.com]

## 🔗 Links

- [Live Frontend Demo](https://codefuse-front-end.onrender.com/)
- [Google Gemini AI](https://ai.google.dev/)
- [RapidAPI Judge0](https://rapidapi.com/judge0-official/api/judge0-ce)

---

Built with ❤️ by Mandeep Singh Virdi
