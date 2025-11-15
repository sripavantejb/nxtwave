# SmartQuiz - Adaptive Quiz Application

A full-stack MERN application that provides adaptive quizzes based on user self-rating. Built with React, TypeScript, Node.js, Express, and MongoDB.

## 🎯 Features

### ✅ Step 1 - Show Concepts
- Displays at least **two topics** with clear descriptions
- **LaTeX math formulas** rendered beautifully using KaTeX
- Topics include:
  - Simple Interest
  - Compound Interest
  - Profit and Loss
- Each topic includes:
  - Name and description with proper LaTeX rendering
  - **Hint** section to help users understand the concept
  - Proper alignment and formatting

### ✅ Step 2 - Self Rating
- User rates their knowledge from **1 to 5**
  - **1** = I don't know this topic
  - **5** = I know it very well
- Clean, intuitive UI with clickable rating buttons
- Automatically proceeds to quiz after rating selection

### ✅ Step 3 - Start Quiz
- Quiz starts **automatically** after rating
- **6 questions** per quiz
- **1-minute timer** per question
- Timer countdown displayed prominently
- Auto-submit when timer expires
- Manual submit and skip options available

### ✅ Step 4 - Adaptive Question Difficulty

Questions are selected based on user rating:

| User Rating | Question Mix (6 total) | Order of Questions |
|-------------|------------------------|-------------------|
| 1-2 (Low)   | 4 easy, 1 medium, 1 hard | Easy → Medium → Hard |
| 3 (Medium)  | 2 easy, 2 medium, 2 hard | Medium → Hard → Easy |
| 4-5 (High)  | 1 easy, 2 medium, 3 hard | Hard → Medium → Easy |

### ✅ Step 5 - Final Score
After completing all 6 questions, the results page shows:
- **Score** (out of 6)
- **Number of correct answers**
- Detailed breakdown for each question:
  - Question text with LaTeX rendering
  - All options with correct answer highlighted
  - User's selected answer (if incorrect)
  - **Explanation** for each question
  - Difficulty level indicator
  - Visual indication of correct/incorrect answers

## 🚀 Tech Stack

### Frontend
- **React 19** with TypeScript
- **Vite** for fast development
- **React Router v7** for navigation
- **Framer Motion** for smooth animations
- **KaTeX** for LaTeX math formula rendering
- Custom CSS with modern design

### Backend
- **Node.js** with Express
- **MongoDB** with native driver
- **MVC architecture**
- RESTful API design
- Adaptive quiz algorithm

## 📦 Installation

### Prerequisites
- Node.js (v18 or higher)
- MongoDB Atlas account (or local MongoDB)
- npm or yarn

### Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Create .env file with MongoDB credentials
# (Copy from env.sample and update with your MongoDB URI)
MONGO_URI=your_mongodb_connection_string
DB_NAME=smartquiz

# Seed the database
npm run seed:json

# Start the backend server
npm start
# Server runs on http://localhost:4000
```

### Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Start the development server
npm run dev
# App runs on http://localhost:5173
```

## 🎮 How to Use

1. **Open the App**: Navigate to `http://localhost:5173`

2. **Choose a Topic**: 
   - View available topics with descriptions and hints
   - LaTeX formulas are rendered beautifully
   - Click "Rate Yourself" on any topic

3. **Rate Your Knowledge**:
   - Select a rating from 1 (don't know) to 5 (expert)
   - Quiz automatically starts after selection

4. **Take the Quiz**:
   - Answer 6 questions adapted to your rating level
   - Watch the 60-second timer countdown
   - Submit answers or skip questions
   - Questions auto-submit when timer expires

5. **View Results**:
   - See your score out of 6
   - Review all questions with correct answers
   - Read explanations for each question
   - Try again or return to home

## 🎨 Features Showcase

### LaTeX Math Rendering
The app beautifully renders mathematical formulas like:
- Simple Interest: $SI=\dfrac{P\times T\times R}{100}$
- Compound Interest: $A=P\left(1+\dfrac{R}{100}\right)^T$
- All formulas in questions, options, and explanations

### Adaptive Difficulty
- **Beginners (Rating 1-2)**: Mostly easy questions with gradual difficulty increase
- **Intermediate (Rating 3)**: Balanced mix starting with medium difficulty
- **Advanced (Rating 4-5)**: Challenging questions starting with hard difficulty

### Timer System
- **60-second countdown** for each question
- Visual timer display updates every second
- Auto-submission when time expires
- Smooth transition to next question

### Beautiful UI/UX
- Modern, clean design with smooth animations
- Responsive layout for all screen sizes
- Color-coded feedback (green for correct, red for incorrect)
- Intuitive navigation and user flow

## 📊 Database Structure

### Topics Collection
```json
{
  "id": "si",
  "name": "Simple Interest",
  "description": "Interest calculated on the principal only...",
  "hint": "Convert time to years and rate to percent..."
}
```

### Questions Collection
```json
{
  "id": "si-e-1",
  "topicId": "si",
  "difficulty": "easy",
  "question": "Do you remember the formula...?",
  "options": ["Option A", "Option B", "Option C", "Option D"],
  "answerIndex": 0,
  "explanation": "The correct formula is..."
}
```

## 🧪 Testing the Application

### Test Adaptive Difficulty

**Rating 1 (Beginner):**
```bash
curl "http://localhost:4000/api/quiz?topicId=si&rating=1" | jq '.questions[] | {difficulty}'
# Expected: 4 easy, 1 medium, 1 hard in order: easy → medium → hard
```

**Rating 3 (Intermediate):**
```bash
curl "http://localhost:4000/api/quiz?topicId=si&rating=3" | jq '.questions[] | {difficulty}'
# Expected: 2 easy, 2 medium, 2 hard in order: medium → hard → easy
```

**Rating 5 (Advanced):**
```bash
curl "http://localhost:4000/api/quiz?topicId=si&rating=5" | jq '.questions[] | {difficulty}'
# Expected: 1 easy, 2 medium, 3 hard in order: hard → medium → easy
```

### Test API Endpoints

```bash
# Health check
curl http://localhost:4000/api/health

# Get all topics
curl http://localhost:4000/api/topics

# Get quiz for specific topic and rating
curl "http://localhost:4000/api/quiz?topicId=si&rating=3"
```

## 📝 API Documentation

### GET `/api/health`
Health check endpoint
- **Response**: `{"status": "ok"}`

### GET `/api/topics`
Get all available topics
- **Response**: Array of topic objects

### GET `/api/quiz`
Get adaptive quiz questions
- **Query Parameters**:
  - `topicId` (required): Topic identifier
  - `rating` (required): User rating (1-5)
- **Response**: Quiz object with 6 questions

## 🎯 Key Implementation Details

### Adaptive Quiz Algorithm
The quiz service (`backend/services/quizService.js`) implements:
1. **Mix Determination**: Based on rating, determine how many easy/medium/hard questions
2. **Random Sampling**: Randomly select questions from each difficulty pool
3. **Ordering**: Arrange questions according to the rating-based order
4. **Fallback**: If insufficient questions, intelligently fill with available questions

### Timer Implementation
- Uses `setInterval` to update countdown every second
- Automatically submits when reaching 0
- Clears timer on component unmount to prevent memory leaks
- Resets timer when moving to next question

### LaTeX Rendering
- Splits text by `$...$` delimiters
- Renders math formulas inline using KaTeX
- Falls back to plain text if rendering fails
- Works in topics, questions, options, and explanations

## 🐛 Troubleshooting

### Backend won't start
- Check if MongoDB URI is correct in `.env`
- Ensure MongoDB Atlas IP whitelist includes your IP
- Run `npm run seed:json` to seed the database

### Frontend can't connect to backend
- Verify backend is running on port 4000
- Check `VITE_API_URL` environment variable
- Clear browser cache and reload

### Math formulas not rendering
- Ensure KaTeX CSS is imported in `App.tsx`
- Check browser console for errors
- Verify formulas use correct LaTeX syntax

## 📸 Demo Instructions

To create a demo video or screenshots:

1. **Home Page**: Show topic cards with LaTeX formulas and hints
2. **Rating Page**: Demonstrate selecting ratings 1, 3, and 5
3. **Quiz Page**: Show timer countdown, question with LaTeX, selecting answer
4. **Results Page**: Display final score with explanations and correct answers

## 👨‍💻 Developer

**Built by Sri Pavan Tej Balam**

## 📄 License

This project is created for NxtWave assessment.

---

## ✨ What Makes This App Special

1. **Truly Adaptive**: Questions adapt not just in content but in presentation order
2. **Beautiful Math**: Professional LaTeX rendering throughout the app
3. **Smooth UX**: Page transitions, animations, and responsive design
4. **Robust Backend**: MVC architecture with proper error handling
5. **Type-Safe Frontend**: Full TypeScript implementation
6. **Production-Ready**: Clean code, proper state management, memory leak prevention

## 🔮 Future Enhancements

- User authentication and progress tracking
- More topics and questions
- Detailed analytics and performance insights
- Leaderboard and achievements
- Export quiz results as PDF
- Mobile app version

