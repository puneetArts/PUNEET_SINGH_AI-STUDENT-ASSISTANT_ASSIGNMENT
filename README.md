# AI-Powered Student Assistant (MERN + OpenAI Integration)

## Project Overview
AI-Powered Student Assistant is a MERN-based web application that allows users to interact with an AI model to perform multiple academic tasks such as explaining concepts, generating multiple-choice questions, summarizing text, and improving writing quality.  
The project demonstrates AI integration using structured prompt engineering while maintaining clean frontend-backend separation.

---

## Tech Stack
- **Frontend:** React (Vite), CSS
- **Backend:** Node.js, Express
- **AI Service:** OpenAI GPT API
- **Deployment:** Vercel (Frontend)

---

## Features 
- Explain a concept using beginner-friendly AI responses
- Generate multiple-choice questions with structured JSON output
- Summarize long text into concise explanations
- Improve writing quality (grammar, clarity, tone)
- Loading indicator while AI response is generated
- Error handling for failed or invalid requests
- Secure API key handling using environment variables

---

## AI Integration detail
The application integrates OpenAI’s GPT API through a backend service layer.  
The frontend sends user input and selected task mode to the backend, where structured prompts are generated and sent to the AI model.  
The AI response is then returned to the frontend for display.

- API calls are handled in a **separate service file**
- API keys are stored securely using environment variables
- The frontend never directly communicates with the AI service

---

## Prompt Engineering Approach 

### Prompt Structure
Raw user input is never sent directly to the AI model.  
Each prompt is dynamically constructed and includes:

1. **Role definition** (e.g., instructor, examiner, editor)
2. **Clear context** about the task
3. **Explicit constraints** (length, tone, format)
4. **Output formatting instructions**
5. **Guardrails to reduce hallucination**

---

### Explain Concept Mode
- AI is instructed to act as an experienced university instructor
- Explanation is beginner-friendly and concise
- Response is limited to a specific word count
- AI is instructed to admit uncertainty if reliable information is unavailable

---

### Generate MCQs Mode
- AI generates multiple-choice questions in **strict JSON format**
- Output includes:
  - Question text
  - Multiple options
  - Correct answer
- No markdown or additional text is allowed
- Ensures predictable, machine-readable output

---

### Summarize Text Mode
- AI extracts only key ideas
- No new information is introduced
- Summary remains concise and neutral

---

### Improve Writing Quality Mode
- AI improves grammar, clarity, and flow
- Original meaning of the text is preserved
- No additional content is added

---

### Hallucination Guardrails
All prompts include instructions for the AI to respond with uncertainty when sufficient or reliable information is not available.  
This reduces hallucination and prevents fabricated or misleading responses.

---

## Setup and Run Instructions

### Backend
cd server
npm install

in .env file
OPENAI_API_KEY=api_key_here
PORT=5000

node server.js

### Frontend
cd client
npm install
npm run dev