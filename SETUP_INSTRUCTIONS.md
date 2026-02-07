# Setup Instructions

## Quick Start Guide

Follow these simple steps to run the ShopEase Support Assistant locally:

### Step 1: Install Dependencies

Open your terminal in the project directory and run:

```bash
npm install
```

This will install all required React dependencies (may take 2-3 minutes).

### Step 2: Start the Application

Once installation is complete, start the development server:

```bash
npm start
```

The application will automatically open in your default browser at `http://localhost:3000`

If it doesn't open automatically, manually navigate to: **http://localhost:3000**

### Step 3: Use the Application

1. **Login**: Enter your name to start chatting
2. **Select a Category**: Click on quick help buttons (Order Status, Returns, Delivery, Products)
3. **Chat**: Type your questions in the input box
4. **Try Sample Queries**:
   - "What's the status of order ORD-12345?"
   - "I want to return an item"
   - "What are your shipping options?"
   - "I need help with my order"
5. **Escalate**: Click "Talk to Human Agent" button if needed
6. **Provide Feedback**: Click thumbs up/down after bot responses

### Sample Order Numbers to Try

- **ORD-12345** - In Transit, arriving Jan 26
- **ORD-67890** - Already Delivered on Jan 20
- **ORD-11111** - Still Processing, arriving Jan 28

## Troubleshooting

### Port Already in Use

If port 3000 is already in use, you can:
- Close the other application using port 3000, OR
- The app will prompt you to run on a different port (like 3001)

### Installation Issues

If `npm install` fails:
1. Make sure you have Node.js installed (version 14 or higher)
2. Try deleting `node_modules` folder and `package-lock.json`
3. Run `npm install` again

### Browser Doesn't Open

- Manually open your browser
- Navigate to `http://localhost:3000`

## Stopping the Application

- Press `Ctrl + C` in the terminal where the app is running
- Confirm with `Y` if prompted

## Project Features Demonstration

This project demonstrates:
- ✅ React component architecture
- ✅ State management with hooks (useState, useEffect)
- ✅ Props and component communication
- ✅ Conditional rendering
- ✅ Event handling
- ✅ CSS styling and animations
- ✅ Simulated API responses
- ✅ User authentication (simulated)
- ✅ Chat interface design patterns
- ✅ Responsive design

## Technologies Used

- **React 18** - Frontend framework
- **JavaScript (ES6+)** - Programming language
- **CSS3** - Styling and animations
- **Create React App** - Project scaffolding

---

**Note**: This is a frontend-only demonstration project. All responses are simulated using static data. No actual backend server or AI model is required.
