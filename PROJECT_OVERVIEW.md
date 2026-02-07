# ShopEase Support – AI Customer Assistant

## 📁 Project Structure

```
ShopEaseAI_Vishal/
│
├── public/
│   └── index.html                 # HTML template
│
├── src/
│   ├── components/
│   │   ├── Login.js              # User login component
│   │   ├── ChatInterface.js      # Main chat interface
│   │   ├── Message.js            # Individual message component
│   │   └── CategoryButtons.js    # Support category buttons
│   │
│   ├── utils/
│   │   └── chatbot.js            # Simulated AI logic & responses
│   │
│   ├── App.js                    # Main app component
│   ├── App.css                   # All styling
│   └── index.js                  # React entry point
│
├── package.json                   # Dependencies
├── README.md                      # Project documentation
├── SETUP_INSTRUCTIONS.md          # How to run the app
└── .gitignore                    # Git ignore rules
```

## 🎯 Features Implemented

### 1. User Authentication (Simulated)
- Simple name-based login
- No backend required
- Clean, modern login screen

### 2. Chat Interface
- Real-time message display
- User messages on the right (purple gradient)
- Bot messages on the left (white with border)
- Smooth animations and transitions
- Auto-scroll to latest message
- Typing indicator while bot is "thinking"

### 3. Support Categories
- 📦 Order Status
- ↩️ Returns & Refunds
- 🚚 Delivery Information
- 🛍️ Product Questions

### 4. Simulated AI Chatbot
- Pattern matching for user queries
- Static knowledge base with realistic responses
- Understands context (greetings, thanks, order numbers)
- Sample order tracking (ORD-12345, ORD-67890, ORD-11111)
- FAQs about returns, shipping, payments, etc.

### 5. Human Escalation
- "Talk to Human Agent" button always visible
- Automatic escalation on keywords (complaint, frustrated, etc.)
- Visual banner when escalated
- Simulated agent connection message

### 6. Feedback System
- "Was this helpful?" appears after each bot response
- 👍 Yes / 👎 No buttons
- Thank you message after feedback
- Tracks feedback per message

## 🎨 Design Features

- **Modern UI**: Clean, professional design suitable for e-commerce
- **Gradient Theme**: Purple gradient (#667eea to #764ba2)
- **Responsive**: Works on desktop, tablet, and mobile
- **Animations**: Smooth fade-ins, slide-ins, and hover effects
- **Accessibility**: Clear labels, good contrast, keyboard support

## 💡 How It Works

### Login Flow
1. User enters name
2. Validation (minimum 2 characters)
3. Name stored in state
4. Redirects to chat interface

### Chat Flow
1. Welcome message displays with user's name
2. Category buttons shown for quick access
3. User types message or clicks category
4. Message appears on right side
5. Bot "thinks" (1-2 second delay with typing indicator)
6. Bot response appears on left side
7. Feedback buttons appear below bot message

### Response Logic (chatbot.js)
- **Greetings**: Detects "hi", "hello", "hey"
- **Order Tracking**: Extracts order number (ORD-XXXXX format)
- **Returns**: Keywords like "return", "refund", "exchange"
- **Shipping**: Keywords like "delivery", "shipping", "track"
- **Products**: Keywords like "product", "item", "availability"
- **Escalation**: Keywords like "human", "agent", "complaint"

### Static Data
- 3 sample orders with different statuses
- 10+ predefined FAQ responses
- Realistic e-commerce policies and information

## 🚀 Running the Application

```bash
# Install dependencies
npm install

# Start development server
npm start

# Opens at http://localhost:3000
```

## 📝 Testing Scenarios

### Scenario 1: Order Tracking
- **User**: "What's the status of order ORD-12345?"
- **Bot**: Shows order status, delivery date, tracking info

### Scenario 2: Return Request
- **User**: "I want to return an item"
- **Bot**: Explains 30-day return policy, asks to start return

### Scenario 3: Shipping Question
- **User**: "How fast can you ship?"
- **Bot**: Explains standard and express shipping options

### Scenario 4: Escalation
- **User**: "I need to speak with a manager"
- **Bot**: Acknowledges and connects to human agent

### Scenario 5: General Question
- **User**: "Do you accept PayPal?"
- **Bot**: Lists all accepted payment methods

## 🎓 Educational Value

This project demonstrates:
- ✅ React component architecture
- ✅ State management (useState, useEffect)
- ✅ Props and component communication
- ✅ Conditional rendering
- ✅ Event handling
- ✅ Form validation
- ✅ CSS animations
- ✅ Responsive design
- ✅ Pattern matching/string manipulation
- ✅ User experience design

## 🔧 Customization Tips

### Change Colors
Edit `App.css`:
```css
/* Line 9: Background gradient */
background: linear-gradient(135deg, #YOUR-COLOR 0%, #YOUR-COLOR 100%);

/* Line 99: Button gradient */
background: linear-gradient(135deg, #YOUR-COLOR 0%, #YOUR-COLOR 100%);
```

### Add More Responses
Edit `src/utils/chatbot.js`:
```javascript
faqs: {
  "your-keyword": "Your response here",
}
```

### Add More Categories
Edit `src/utils/chatbot.js`:
```javascript
export const categories = [
  { id: "newcat", label: "🔧 Your Category", prompt: "Your prompt" }
];
```

## 📊 Statistics

- **Total Files**: 12
- **Components**: 4
- **Lines of Code**: ~700+
- **Simulated Orders**: 3
- **FAQ Topics**: 10+
- **Features**: 6 major features

## 🎉 Success Criteria

- ✅ Clean, professional UI
- ✅ Simulated login system
- ✅ Working chat interface
- ✅ Category buttons functional
- ✅ Chatbot provides relevant responses
- ✅ Human escalation works
- ✅ Feedback system operational
- ✅ Responsive design
- ✅ No backend required
- ✅ Ready for demonstration

---

**Created for**: AIML 515 - Student Project  
**Type**: Frontend-Only React Application  
**Level**: Intermediate React
