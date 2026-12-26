# 7. Visual Learning Guide - Diagrams aur Practical Examples

Is guide mein OpenRouter ke concepts ko simple theory, flow diagrams aur example images ke saath samjhaya gaya hai.

## 1. Overall architecture

**Theory:** React user interface hai. Node.js backend secret API key ko safe rakhta hai aur request validate karta hai. OpenRouter gateway selected model/provider ko request forward karta hai.

![OpenRouter architecture](../assets/openrouter-architecture.svg)

### Mermaid flow diagram

```mermaid
flowchart LR
    U[User] --> R[React Frontend]
    R --> B[Node.js Backend]
    B --> V[Validate user and input]
    V --> O[OpenRouter API]
    O --> M[Selected AI Model]
    M --> O
    O --> B
    B --> R
    R --> U
```

**Example:** User poochta hai "React useState explain karo". React message backend ko bhejta hai. Backend key ke saath OpenRouter ko request karta hai. Model answer generate karta hai aur answer UI mein show hota hai.

## 2. Ek request ka lifecycle

![Request lifecycle example](../assets/request-lifecycle.svg)

| Step | Kya hota hai? | Example |
|---|---|---|
| 1 | User prompt likhta hai | "Explain API" |
| 2 | React backend ko request bhejta hai | POST /api/chat |
| 3 | Backend input validate karta hai | Empty prompt reject |
| 4 | Backend OpenRouter call karta hai | Model ID + messages |
| 5 | Response user ko milta hai | Chat bubble mein answer |

### Sample request body

```json
{
  "message": "Explain JavaScript closures in easy Hinglish"
}
```

Backend is message ko model request ke messages array mein convert karta hai. API key browser se nahi bhejni chahiye.

## 3. Model aur provider selection

**Model** AI system hai jo answer generate karta hai. **Provider** woh service/infrastructure hai jo model ko serve karti hai. Model choose karte waqt capability, price, speed, context length aur availability compare karein.

![Model selection concept](../assets/model-selection.svg)

```mermaid
flowchart TD
    A[Application request] --> B[OpenRouter]
    B --> C{Configured model / routing}
    C --> D[Model option A]
    C --> E[Model option B]
    C --> F[Model option C]
    D --> G[Generated response]
    E --> G
    F --> G
```

**Example:** Short FAQ ke liye low-cost fast model kaafi ho sakta hai. Complex code review ke liye stronger coding/reasoning model chahiye ho sakta hai. Actual model ID aur pricing Models Directory par verify karein.

## 4. Secure API-key architecture

```mermaid
flowchart LR
    A[Browser / React] -->|Prompt only| B[Your backend]
    C[Environment variable] -->|Secret API key| B
    B -->|Authenticated API request| D[OpenRouter]
    D --> B
    B --> A
```

**Sahi approach:** `.env` backend par rakhein aur `.env` ko `.gitignore` mein add karein.

**Galat approach:** React ke `App.jsx` mein API key likhna. Browser bundle inspect karke key nikali ja sakti hai.

## 5. Streaming ka simple example

Normal response mein UI ko final answer ek saath milta hai. Streaming mein answer chunks mein aata hai aur UI unhe aate hi display kar sakti hai.

```text
Chunk 1: Hello
Chunk 2: Hello, welcome
Chunk 3: Hello, welcome to
Chunk 4: Hello, welcome to AI chat!
```

Streaming implement karte waqt backend aur frontend dono ko stream format handle karna hota hai. Sirf button par loading text dikhana real streaming nahi hoti.

## 6. React + Node.js practical example

React se backend ko request:

```js
const response = await fetch("http://localhost:5000/api/chat", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    message: "OpenRouter ko simple Hinglish mein samjhao"
  })
});

const data = await response.json();
console.log(data.reply);
```

Backend mein OpenRouter SDK call ka simplified idea:

```js
const completion = await openrouter.chat.completions.create({
  model: "YOUR_MODEL_ID",
  messages: [
    { role: "user", content: message }
  ]
});
```

`YOUR_MODEL_ID` ko current Models Directory se copied actual model ID se replace karein. Full runnable code ke liye [React + Node.js Integration](04-react-nodejs-integration.md) dekhein.

## 7. Diagrams ko kaise read karein?

1. Arrow request ya data ki direction batata hai.
2. React frontend browser mein run hota hai.
3. Backend server par run hota hai aur secrets protect karta hai.
4. OpenRouter gateway model/provider selection aur API access ke beech layer hai.
5. Response aam taur par reverse direction mein application tak aata hai.

## 8. Practice task

Ek simple chat application banayein:
1. React mein textarea aur Send button banayein.
2. Node.js mein POST /api/chat endpoint banayein.
3. Backend mein input validation karein.
4. OpenRouter API se selected model ko call karein.
5. Response ko React mein show karein.
6. Loading, error aur empty-input states add karein.
7. API key ko frontend ya GitHub par expose na karein.

**Note:** Ye diagrams concept samjhane ke liye hain. OpenRouter ke exact routing behavior, model availability, request parameters aur pricing ke liye official docs check karein: https://openrouter.ai/docs
