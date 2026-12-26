# 1. OpenRouter Introduction aur Architecture

## OpenRouter kya hai?

OpenRouter ek unified AI API gateway platform hai. Simple words mein, ye aapke software aur alag-alag AI model providers ke beech bridge ka kaam karta hai.

Example: Aapko ek chat app mein GPT, Claude, Gemini ya DeepSeek jaise supported models use karne hain. Har provider ka alag integration banane ke bajay OpenRouter ka common API format use kar sakte hain.

> OpenRouter khud in sab models ka creator nahi hai. Ye third-party providers ke supported models tak access deta hai.

## AI Gateway kya hota hai?

Gateway ek central entry point hota hai. Application request gateway ko bhejti hai aur gateway us request ko sahi AI model/provider tak pahunchane mein help karta hai.

## Request ka flow

1. User React app mein prompt likhta hai.
2. React app prompt ko apne backend ko bhejti hai.
3. Backend OpenRouter API ko request bhejta hai.
4. OpenRouter selected model/provider tak request route karta hai.
5. Model response generate karta hai.
6. Backend response ko React app tak bhejta hai.
7. React app user ko answer dikhati hai.

```text
User
 |
React Frontend
 |
Your Node.js Backend
 |
OpenRouter API
 |
Selected Model / Provider
 |
Response
 |
Backend -> React -> User
```

## OpenRouter aur direct API mein difference

| Direct provider API | OpenRouter |
|---|---|
| Har provider ka alag API integration | Common API interface |
| Provider-specific key/config | OpenRouter API key |
| Provider badalne par integration update ho sakta hai | Aksar model ID/config change karna hota hai |
| Usage alag dashboards par ho sakta hai | OpenRouter activity mein usage dekh sakte hain |

## Kya OpenRouter complete backend hai?

Nahi. OpenRouter AI model requests route karta hai. Aapko apne application mein ye cheezein khud banani hoti hain:

- User login/authentication
- Database aur chat history
- User permissions
- Business logic
- Rate limiting
- Agent tools aur workflow
- Monitoring aur audit logs

## Kab use karein?

- Ek application mein multiple AI models chahiye hon.
- Model compare ya switch karna ho.
- Ek common API interface se AI integration manage karna ho.
- Provider routing aur fallback options ka use karna ho.

Official docs: https://openrouter.ai/docs
