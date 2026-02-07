# ShopEase Support – AI Customer Assistant

A simple frontend-only React application that simulates an AI-powered customer support chatbot for an e-commerce platform.

## Features

- **Chat Interface**: Clean, modern chat-style UI
- **User Login**: Simple name-based login (no authentication)
- **Support Categories**: Quick access to common support topics
  - Order Status
  - Returns & Refunds
  - Delivery Information
  - Product Questions
- **AI Chatbot**: Simulated responses using static data
- **Human Escalation**: Option to escalate complex issues to a human agent
- **Feedback System**: "Was this helpful?" feedback option after responses

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm start
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser

## Project Structure

```
shopease-support-assistant/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Login.js
│   │   ├── ChatInterface.js
│   │   ├── Message.js
│   │   ├── CategoryButtons.js
│   │   └── FeedbackButton.js
│   ├── utils/
│   │   └── chatbot.js
│   ├── App.js
│   ├── App.css
│   └── index.js
├── package.json
└── README.md
```

## Usage

1. Enter your name on the login screen
2. Select a support category or type your question
3. Chat with the AI assistant
4. Request human assistance if needed
5. Provide feedback on the responses

## Note

This is a student project demonstrating frontend React development. It uses simulated responses and does not connect to any backend services or real AI models.
