# 4. Practical: React + Node.js + OpenRouter

Is example mein React frontend user ka message lega. Node.js backend OpenRouter ko request bhejega aur answer React ko return karega.

## Technology

| Technology | Kaam |
|---|---|
| React | Frontend interface |
| Node.js | Backend runtime |
| Express | API route banana |
| OpenAI SDK | OpenRouter-compatible chat request bhejna |
| dotenv | Secret key load karna |
| MongoDB | Optional chat history |

## Step 1: Project structure

```text
openrouter-app/
  frontend/
    src/
      App.jsx
  backend/
    server.js
    .env
    .gitignore
    package.json
```

## Step 2: Backend install

Terminal mein:

```bash
mkdir openrouter-app
cd openrouter-app
mkdir backend
cd backend
npm init -y
npm install express cors dotenv openai
```

## Step 3: .env file

Backend folder mein .env banayein:

```env
OPENROUTER_API_KEY=your_api_key_here
PORT=5000
```

## Step 4: .gitignore

```gitignore
node_modules/
.env
```

## Step 5: Backend code – server.js

```js
require("dotenv").config();

const express = require("express");
const cors = require("cors");
const OpenAI = require("openai");

const app = express();

app.use(cors({
  origin: "http://localhost:5173"
}));
app.use(express.json({ limit: "20kb" }));

if (!process.env.OPENROUTER_API_KEY) {
  throw new Error("OPENROUTER_API_KEY is missing");
}

const openrouter = new OpenAI({
  baseURL: "https://openrouter.ai/api/v1",
  apiKey: process.env.OPENROUTER_API_KEY
});

app.post("/api/chat", async (req, res) => {
  try {
    const message = req.body?.message;

    if (typeof message !== "string" || !message.trim()) {
      return res.status(400).json({
        error: "Valid message is required"
      });
    }

    const completion = await openrouter.chat.completions.create({
      model: "YOUR_MODEL_ID",
      messages: [
        { role: "user", content: message.trim() }
      ]
    });

    const reply =
      completion.choices?.[0]?.message?.content ?? "";

    return res.json({ reply });
  } catch (error) {
    console.error("OpenRouter request failed:", error.message);
    return res.status(500).json({
      error: "AI request failed. Please try again."
    });
  }
});

const port = process.env.PORT || 5000;

app.listen(port, () => {
  console.log(`Backend running on port ${port}`);
});
```

**Important:** YOUR_MODEL_ID ko Models Directory se ek actual available model ID se replace karein. SDK aur API parameters ke latest details official docs se verify karein.

## Step 6: React code – App.jsx

```jsx
import { useState } from "react";

export default function App() {
  const [message, setMessage] = useState("");
  const [reply, setReply] = useState("");
  const [loading, setLoading] = useState(false);

  async function sendMessage() {
    if (!message.trim() || loading) return;

    setLoading(true);
    setReply("");

    try {
      const response = await fetch(
        "http://localhost:5000/api/chat",
        {
          method: "POST",
          headers: {
            "Content-Type": "application/json"
          },
          body: JSON.stringify({ message })
        }
      );

      const data = await response.json();

      if (!response.ok) {
        throw new Error(data.error || "Request failed");
      }

      setReply(data.reply);
    } catch (error) {
      setReply(error.message);
    } finally {
      setLoading(false);
    }
  }

  return (
    <main>
      <h1>OpenRouter AI Chat</h1>

      <textarea
        value={message}
        onChange={(event) => setMessage(event.target.value)}
        placeholder="Apna question likhein..."
      />

      <button onClick={sendMessage} disabled={loading}>
        {loading ? "Soch raha hai..." : "Send"}
      </button>

      <h2>AI Response</h2>
      <p>{reply}</p>
    </main>
  );
}
```

## Step 7: Run

Backend terminal:

```bash
node server.js
```

Frontend terminal:

```bash
npm run dev
```

Ab React se message bhejne par backend OpenRouter ko request karega.

## Step 8: Common errors

| Problem | Kya check karein |
|---|---|
| 401 Unauthorized | API key sahi hai ya nahi |
| 402 / payment error | Credits aur model billing check karein |
| 404 / model error | Model ID aur availability check karein |
| 429 Too many requests | Rate limits aur request frequency check karein |
| CORS error | Backend CORS origin aur frontend URL check karein |
| Network error | Backend server aur port check karein |

## Production se pehle

Ye demo learning ke liye hai. Production mein login, authentication, rate limiting, input validation, request timeout, safe error handling, usage limits aur monitoring add karein.

Official docs: https://openrouter.ai/docs
